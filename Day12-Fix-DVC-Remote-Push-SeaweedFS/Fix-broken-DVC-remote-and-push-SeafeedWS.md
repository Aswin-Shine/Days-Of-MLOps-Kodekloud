# Day 12 - Fix DVC Remote and Push to SeaweedFS

## Problem Statement

The xFusionCorp Industries ML team uses **SeaweedFS** as the shared S3-compatible object store for DVC-tracked data. A `.dvc/config` already declares a remote called `s3` for the fraud-detection project, but `dvc push` currently fails. The task is to correct the configuration and push the tracked data into the SeaweedFS bucket.

### Environment Details

- **Project Path**: `/root/code/fraud-detection/`
- **DVC Status**: Initialized with `data/raw/transactions.csv` already tracked
- **Storage Backend**: SeaweedFS (S3-compatible object store)

#### SeaweedFS Configuration

| Component | Details |
|-----------|---------|
| **S3 Endpoint** | `http://localhost:8333` |
| **Filer UI** | Port 8888 (SeaweedFS Filer button) |
| **Credentials** | Username: `weedadmin` / Password: `weedadmin123` |
| **Bucket Name** | `dvc-storage` (already created) |
| **Bucket Location** | Visible in Filer UI under `/buckets/dvc-storage` |

### Requirements

The end state must satisfy the following criteria:

#### DVC Remote Configuration
- ✅ Remote called `s3` points at the `dvc-storage` bucket using `s3://` protocol
- ✅ Uses the correct SeaweedFS S3 endpoint URL (`http://localhost:8333`)
- ✅ Marked as the default remote

#### Data Push Verification
- ✅ After push, `dvc-storage` bucket contains at least one object
- ✅ Objects stored under `files/md5/...` prefix
- ✅ Visible in SeaweedFS Filer UI

---

## Solution

### Step 1: Identify Push Failure

Navigate to the project directory and attempt to push data to see the failure.

```bash
cd /root/code/fraud-detection/
dvc push
```

![Identify Failure](Screenshots/Screenshot-1.png)

**Common Failure Reasons**:
- Incorrect endpoint URL
- Wrong bucket name or URL format
- Missing default remote designation
- Authentication issues
- Network connectivity problems

**Expected Error**: Connection failure, bucket not found, or endpoint unreachable

---

### Step 2: Inspect Current Configuration

Examine the DVC configuration file to identify misconfigurations.

```bash
cat .dvc/config
dvc remote list
```

![Inspect Configuration](Screenshots/Screenshot-2.png)

**Configuration File Structure** (`.dvc/config`):
```ini
[core]
    remote = s3

['remote "s3"']
    url = s3://wrong-bucket
    endpointurl = http://wrong-endpoint:8333
    access_key_id = weedadmin
    secret_access_key = weedadmin123
```

**What to Check**:
- Remote name matches core.remote
- URL uses correct bucket name
- Endpoint URL matches SeaweedFS address
- Credentials are present (already correct)

---

### Step 3: Fix DVC Remote Configuration

Update the DVC remote configuration with the correct endpoint, bucket URL, and default setting.

```bash
dvc remote default s3
dvc remote modify s3 endpointurl http://localhost:8333
dvc remote modify s3 url s3://dvc-storage
```

![Fix Configuration](Screenshots/Screenshot-3.png)

**Command Breakdown**:

**`dvc remote default s3`**:
- Sets `s3` as the default remote
- Updates `[core]` section: `remote = s3`
- All `dvc push/pull` commands use this remote by default

**`dvc remote modify s3 endpointurl http://localhost:8333`**:
- Configures custom S3 endpoint (not AWS)
- Points to SeaweedFS S3-compatible API
- Required for non-AWS S3 implementations

**`dvc remote modify s3 url s3://dvc-storage`**:
- Sets the bucket location
- Uses S3 protocol format
- Points to the pre-created `dvc-storage` bucket

**Updated Configuration**:
```ini
[core]
    remote = s3

['remote "s3"']
    url = s3://dvc-storage
    endpointurl = http://localhost:8333
    access_key_id = weedadmin
    secret_access_key = weedadmin123
```

---

### Step 4: Commit Configuration Changes

Stage and commit the updated DVC configuration to Git.

```bash
git add .
git commit -m "DVC config update"
```

![Commit Changes](Screenshots/Screenshot-4.png)

**Why Commit Configuration?**:
- Team members get correct settings
- Configuration versioned with code
- Changes tracked in Git history
- Reproducible setup across environments

**Files Modified**:
- `.dvc/config` - DVC remote configuration

---

### Step 5: Push Data and Verify

Push tracked data to SeaweedFS and verify successful upload through CLI and UI.

```bash
dvc push

AWS_ACCESS_KEY_ID=weedadmin AWS_SECRET_ACCESS_KEY=weedadmin123 \
  aws --endpoint-url=http://localhost:8333 s3 ls s3://dvc-storage/ --recursive

dvc remote list
dvc remote default
```

![Push Data](Screenshots/Screenshot-5.png)
![Verify Upload](Screenshots/Screenshot-6.png)

**Verification Methods**:

**1. DVC Push Output**:
```
1 file pushed
```

**2. AWS CLI Verification**:
```
files/md5/a3/ef3c88a1ee7e12d4f8b9c01a234567
```

**3. DVC Remote Commands**:
```bash
# List configured remotes
dvc remote list
# Output: s3    s3://dvc-storage

# Show default remote
dvc remote default
# Output: s3
```

**4. SeaweedFS Filer UI**:
- Navigate to `/buckets/dvc-storage/`
- Verify `files/md5/` directory exists
- See uploaded data objects

---

## Understanding SeaweedFS

### What is SeaweedFS?

**SeaweedFS** is a fast, distributed storage system for blobs, objects, files, and data lakes with:
- S3-compatible API
- High performance and low latency
- Simple deployment
- Efficient storage with erasure coding
- Suitable for ML/AI workloads

### Why SeaweedFS for DVC?

| Benefit | Description |
|---------|-------------|
| **S3 Compatibility** | Works with existing S3 tools and DVC |
| **Self-Hosted** | No cloud vendor lock-in |
| **Cost-Effective** | No egress fees, control your costs |
| **Performance** | Optimized for large files (datasets, models) |
| **Simple Setup** | Easy to deploy in labs or on-premise |

### SeaweedFS Architecture

```
DVC Client
    ↓
DVC Push/Pull
    ↓
S3 API (port 8333)
    ↓
SeaweedFS Master
    ↓
SeaweedFS Volume Servers
    ↓
Physical Storage
```

**Components**:
- **Master Server**: Manages volume allocation and metadata
- **Volume Servers**: Store actual data blobs
- **Filer**: Provides file system interface (UI on port 8888)
- **S3 API**: S3-compatible endpoint for object storage

---

## DVC Remote Configuration Deep Dive

### Configuration File Structure

```ini
[core]
    remote = storage_name       # Default remote
    autostage = true            # Auto git-add .dvc files

['remote "storage_name"']
    url = s3://bucket-name      # Bucket location
    endpointurl = http://...    # Custom endpoint (non-AWS)
    access_key_id = ...         # S3 access key
    secret_access_key = ...     # S3 secret key
    region = us-west-2          # AWS region (if needed)
```

### Common DVC Remote Commands

```bash
# List all remotes
dvc remote list

# Show default remote
dvc remote default

# Add new remote
dvc remote add -d storage s3://my-bucket

# Modify remote setting
dvc remote modify storage endpointurl http://localhost:8333

# Remove remote
dvc remote remove storage

# Rename remote
dvc remote rename old-name new-name

# Set default remote
dvc remote default storage
```

### Remote Configuration Options

**S3-Compatible Storage**:
```bash
dvc remote add storage s3://bucket-name
dvc remote modify storage endpointurl http://endpoint:port
dvc remote modify storage access_key_id YOUR_KEY
dvc remote modify storage secret_access_key YOUR_SECRET
dvc remote modify storage region us-east-1
```

**AWS S3**:
```bash
dvc remote add storage s3://my-bucket
dvc remote modify storage region us-west-2
# Uses AWS credentials from ~/.aws/credentials
```

**Azure Blob Storage**:
```bash
dvc remote add storage azure://mycontainer/path
dvc remote modify storage account_name myaccount
```

**Google Cloud Storage**:
```bash
dvc remote add storage gs://my-bucket/path
dvc remote modify storage projectname my-project
```

**SSH/SFTP**:
```bash
dvc remote add storage ssh://user@server/path
dvc remote modify storage password mypass
```

**Local/NFS**:
```bash
dvc remote add storage /mnt/shared/dvc-cache
```

---

## S3-Compatible Storage Options

### Popular S3-Compatible Solutions

| Solution | Use Case | Key Features |
|----------|----------|--------------|
| **MinIO** | General-purpose object storage | High performance, Kubernetes-native |
| **SeaweedFS** | Fast distributed storage | Optimized for large files, simple |
| **Ceph** | Enterprise storage | Highly scalable, production-grade |
| **Garage** | Lightweight self-hosted | Easy setup, geo-distributed |
| **Wasabi** | Cloud alternative to S3 | No egress fees, S3 compatible |

### Setting Up MinIO (Alternative)

```bash
# Run MinIO in Docker
docker run -p 9000:9000 -p 9001:9001 \
  -e MINIO_ROOT_USER=minioadmin \
  -e MINIO_ROOT_PASSWORD=minioadmin \
  minio/minio server /data --console-address ":9001"

# Configure DVC for MinIO
dvc remote add -d minio s3://dvc-bucket
dvc remote modify minio endpointurl http://localhost:9000
dvc remote modify minio access_key_id minioadmin
dvc remote modify minio secret_access_key minioadmin
```

---

## Complete DVC Push/Pull Workflow

### Team Collaboration Flow

**Data Owner Workflow**:
```bash
# 1. Track data with DVC
dvc add data/raw/dataset.csv

# 2. Commit pointer to Git
git add data/raw/dataset.csv.dvc data/raw/.gitignore
git commit -m "Track dataset"

# 3. Push data to remote
dvc push

# 4. Push code to Git
git push
```

**Team Member Workflow**:
```bash
# 1. Clone repository
git clone <repo-url>
cd project

# 2. Verify DVC setup
dvc remote list
dvc remote default

# 3. Pull data from remote
dvc pull

# 4. Work with data
python train.py
```

### Version Control with Remote Storage

```bash
# Update dataset
cp new_data.csv data/raw/dataset.csv
dvc add data/raw/dataset.csv

# Commit new version
git add data/raw/dataset.csv.dvc
git commit -m "Update dataset v2"

# Push new version to remote
dvc push

# Push code to Git
git push

# Teammate gets new version
git pull
dvc pull
```

---

## Troubleshooting

### Common Issues

**Issue**: `dvc push` fails with connection error
```bash
# Verify endpoint is reachable
curl http://localhost:8333

# Check DVC config
cat .dvc/config
dvc remote list -v

# Test with AWS CLI
aws --endpoint-url=http://localhost:8333 s3 ls
```

**Issue**: Authentication failure
```bash
# Check credentials in config
grep -A5 "remote \"s3\"" .dvc/config

# Update credentials
dvc remote modify s3 access_key_id weedadmin
dvc remote modify s3 secret_access_key weedadmin123
```

**Issue**: Bucket not found
```bash
# Verify bucket exists
aws --endpoint-url=http://localhost:8333 s3 ls

# Check bucket name in config
dvc remote modify s3 url s3://dvc-storage
```

**Issue**: No default remote set
```bash
# Check default
dvc remote default

# Set default
dvc remote default s3
```

**Issue**: Data not visible in UI
```bash
# Check bucket path
aws --endpoint-url=http://localhost:8333 \
  s3 ls s3://dvc-storage/files/md5/ --recursive

# Refresh Filer UI
# Navigate to /buckets/dvc-storage/files/md5/
```

**Issue**: SSL/TLS errors
```bash
# For development, disable SSL verification
dvc remote modify s3 ssl_verify false

# Or use http:// instead of https://
dvc remote modify s3 endpointurl http://localhost:8333
```

---

## Security Best Practices

### Credentials Management

**Don't commit secrets**:
```bash
# Use local config for sensitive data
dvc remote modify --local s3 access_key_id YOUR_KEY
dvc remote modify --local s3 secret_access_key YOUR_SECRET

# .dvc/config.local is gitignored by default
```

**Use environment variables**:
```bash
export AWS_ACCESS_KEY_ID=weedadmin
export AWS_SECRET_ACCESS_KEY=weedadmin123
# DVC automatically picks up AWS_* env vars
```

**Use IAM roles** (AWS):
```bash
# No credentials in config
# DVC uses instance profile or ECS task role
```

### Access Control

```bash
# Read-only remote for CI/CD
dvc remote add ci-storage s3://bucket-name
dvc remote modify ci-storage access_key_id READ_ONLY_KEY

# Read-write for developers
dvc remote add dev-storage s3://bucket-name
dvc remote modify dev-storage access_key_id READ_WRITE_KEY
```

---

## Key Learnings

- Configuring DVC remotes for S3-compatible storage
- Understanding SeaweedFS as an object storage solution
- Using `dvc remote` commands to manage configuration
- Setting default remotes with `dvc remote default`
- Modifying remote endpoints and URLs
- Pushing tracked data to remote storage with `dvc push`
- Verifying data uploads through CLI and UI
- Troubleshooting DVC push failures
- Best practices for credentials management
- Complete team collaboration workflow with remote storage
- Difference between `.dvc/config` (shared) and `.dvc/config.local` (private)
- S3-compatible storage alternatives (MinIO, SeaweedFS, Ceph)