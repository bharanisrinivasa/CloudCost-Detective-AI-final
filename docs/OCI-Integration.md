# OCI SDK Integration & Synchronization Engine

This document details how **CloudCost Detective AI** securely connects to Oracle Cloud Infrastructure (OCI) APIs to ingest cost data, resource configurations, and monitoring telemetry.

---

## 1. Connection Configurations

The platform stores OCI integration details in the `OCIConnection` database model for each tenant's project:

- `tenancy_ocid`: The unique Oracle Cloud Identifier (OCID) for the tenancy.
- `user_ocid`: The OCID of the OCI IAM user created for the sync.
- `fingerprint`: The fingerprint of the uploaded RSA private key.
- `region`: The default regional home base (e.g. `us-ashburn-1`).
- `compartment_ocid`: The root compartment targeted for discovery.
- `private_key_encrypted`: The encrypted private key string.

---

## 2. Key Encryption & Cryptography

To prevent private key compromises, credentials are encrypted at rest using AES-256 in CBC mode with a Fernet cipher from the `cryptography` package.

### Key Retrieval and Cryptographic Pipeline:
1. **Encryption Key**: Loaded via the `OCI_ENCRYPTION_KEY` environment variable. In production, this key must be a valid 32-byte URL-safe base64 string.
2. **Fail-Closed Security**: 
   - If `OCI_ENCRYPTION_KEY` is missing or invalid in production (`DEBUG=False`), the server raises an `ImproperlyConfigured` exception and immediately shuts down (fails closed).
   - Fallback methods (such as settings.SECRET_KEY) are rejected.
3. **In-Memory Decryption**: The private key is decrypted only in-memory when establishing SDK clients and is never logged, serialized, or returned in plain text via the API.

---

## 3. The Synchronization Engine (`OCISyncService`)

The synchronization logic is managed by `OCISyncService` located in `oci_connector.services.sync_service`.

### Sync Categories

| Sync Scope | Method | Telemetry Ingested |
|---|---|---|
| **Inventory** | `sync_inventory_data` | Lists Compute instances, Block Volumes, Object Storage buckets, Load Balancers, and Public IPs. |
| **Metrics** | `sync_metrics_data` | Ingests monitoring telemetry (e.g. `CpuUtilization`, `VolumeWriteOps`, `VolumeReadOps`) via the OCI Monitoring Service. |
| **Cost** | `sync_cost_data` | Connects to the OCI Usage API to fetch daily summarized resource costs. |

---

## 4. Key Sync Patterns & Protocols

### Concurrency Protection
Active sync processes create an `OCISyncLog` record with a `PROCESSING` status. If another sync execution is triggered while a current one is in progress, the service raises a `ValidationError` and aborts to prevent overlapping queries and database locks.

### API Pagination Helper (`paginate_oci_call`)
OCI SDK results are consumed completely by paginating until `has_next_page` is false, preventing data truncation:
```python
def paginate_oci_call(client_method, *args, **kwargs):
    results = []
    response = client_method(*args, **kwargs)
    results.extend(response.data)
    while response.has_next_page:
        response = client_method(*args, page=response.next_page, **kwargs)
        results.extend(response.data)
    return results
```

### Authoritative Resource Absence Cleanup
If a resource exists in the database but is no longer returned by the OCI SDK (and the API call succeeded for that region/compartment scope), the synchronizer updates its `inventory_status` to `ABSENT` while retaining its structural metadata for historical reference. If pagination fails mid-call, the cleanup step is safely aborted to prevent false-positives.

### Cost Sync Idempotency
Each synced cost record generates a unique `source_fingerprint` representing the daily record. Subsequent syncs skip processing for identical fingerprints or update cost amounts in-place if discrepancies exist, ensuring no duplicate billing records are inserted. 
**Reconciliation Safety**: Reconciliation sync operations will never overwrite billing records imported via manual CSV uploads.
