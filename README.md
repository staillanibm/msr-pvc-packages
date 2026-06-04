# MSR PVC Packages

This project provides Kubernetes manifests to mount webMethods packages into an MSR container via a PVC (Persistent Volume Claim).

## Use Case

In certain environments (development, test), you need specific packages that should never be deployed to production for security reasons. For example:
- WmUnitTestManager
- Custom test packages
- Development tools

Instead of building custom images for each microservice, this solution allows injecting these packages via a PVC.

## Architecture

1. **PVC (Packages)**: Persistent storage for webMethods packages synchronized from Git
2. **ConfigMap**: Git identity configuration and list of Git repositories containing packages
3. **Secrets**: SSH keys and credentials for Git authentication
4. **Kubernetes Job**: Synchronizes the PVC with packages from Git
5. **NFS Storage (Optional)**: Shared storage for test data or alternative package storage
6. **MSR Deployment**: Mounts both package PVC and NFS storage

## Project Structure

```
.
├── README.md
├── .gitignore
└── manifests/
    ├── sync/                          # Package synchronization
    │   ├── 01-pvc.yaml                # Persistent Volume Claim
    │   ├── 02-configmap.yaml          # Git config and repositories list
    │   ├── 03-secrets.yaml.example    # Template for Git secrets
    │   └── 04-init-job.yaml           # Synchronization Job
    ├── msr/                           # MSR deployment
    │   ├── service-account.yaml       # Service account for MSR
    │   ├── 01-deployment.yaml         # MSR deployment with PVC and NFS mounts
    │   └── 02-service.yaml            # MSR service
    └── nfs/                           # NFS storage (optional)
        ├── 01-pv.yaml                 # NFS PersistentVolume
        └── 02-pvc.yaml                # NFS PersistentVolumeClaim
```

## Setup Instructions

### Step 1: Create the PVC

```bash
kubectl apply -f manifests/sync/01-pvc.yaml
```

This creates a `ReadWriteMany` PVC named `msr-packages-pvc` with 5Gi storage.

### Step 2: Configure Git Identity and Repositories

Edit `manifests/sync/02-configmap.yaml`:

1. **Update Git identity** in the `gitconfig` section:
   ```yaml
   gitconfig: |
     [user]
         name = Your Name
         email = your.email@example.com
   ```

2. **Configure repositories** in the `repositories.json` section:
   ```json
   {
     "repositories": [
       {
         "url": "git@github.com:your-org/package-repo1.git",
         "branch": "main"
       },
       {
         "url": "git@github.com:your-org/package-repo2.git",
         "branch": "develop"
       }
     ]
   }
   ```
   
   **Note**: Each repository represents one package. The repository name (without .git) will be used as the package name in `/packages/`.

Apply the ConfigMap:
```bash
kubectl apply -f manifests/sync/02-configmap.yaml
```

### Step 3: Configure Git Secrets


1. **Edit `manifests/sync/03-secrets.yaml`**:
   - Replace `REPLACE_WITH_YOUR_PRIVATE_KEY` with your private key content
   - Update `ssh-known-hosts` if using a Git provider other than GitHub
   - Optionally add HTTPS credentials in `git-credentials` field

2. **Apply the secrets**:
   ```bash
   kubectl apply -f manifests/sync/03-secrets.yaml
   ```

### Step 4: Initialize the PVC

Run the Job to fetch packages from Git:

```bash
kubectl apply -f manifests/sync/04-init-job.yaml
```

Monitor the Job:
```bash
# Check Job status
kubectl get jobs -l app=msr-packages

# View logs
kubectl logs -l app=msr-packages-init -f
```

The Job will:
- Clone each configured Git repository
- Synchronize packages from the specified path to the PVC (removing existing versions first)
- Remove orphaned packages (packages in PVC but not in any Git repository)
- Terminate automatically upon completion

### Step 5: Deploy MSR

Deploy the MSR instance that mounts the packages PVC:

```bash
kubectl apply -f manifests/msr/
```

This will create:
- MSR Deployment with packages mounted using subPath
- MSR Service exposing ports 5555 (HTTP) and 5543 (HTTPS)

**Important**: Before deploying, ensure you have:
1. Created the registry secret: `kubectl create secret docker-registry msr-regcred --docker-server=ibmwebmethods.azurecr.io --docker-username=<username> --docker-password=<password>`
2. Updated the deployment's volumeMounts section if you added more packages

Verify the deployment:
```bash
# Check deployment status
kubectl get deployment msr

# Check pods
kubectl get pods -l app=msr

# View logs
kubectl logs -l app=msr -f
```

### Step 6: Synchronize Packages

To synchronize packages with the latest code from Git:

```bash
# Delete the completed Job
kubectl delete job msr-packages-sync

# Recreate it to synchronize with latest changes
kubectl apply -f manifests/sync/04-init-job.yaml
```

The synchronization process will:
- Update existing packages with the latest version from Git
- Add new packages found in the Git repositories
- Remove packages that are no longer present in any configured Git repository

**Note**: MSR pods will automatically pick up the updated packages on restart.



## NFS Shared Storage (Optional)

This project includes optional NFS storage configuration for additional use cases beyond Git-synchronized packages.

### Use Cases

1. **Test Data Storage**: Mount shared test data files accessible by multiple MSR instances
2. **Alternative Package Storage**: Use NFS instead of Git synchronization for packages (simpler but less automated)
3. **Shared Configuration**: Store shared configuration files across MSR deployments
4. **File Exchange**: Enable file-based integration between microservices

### Setup

**Quick Start:**

1. Configure NFS server (on bastion or external server)
2. Edit PV with your NFS server details:
   ```bash
   # Edit manifests/nfs/01-pv.yaml
   # Update server and path fields
   oc apply -f manifests/nfs/01-pv.yaml
   ```

3. Create PVC:
   ```bash
   oc apply -f manifests/nfs/02-pvc.yaml
   ```

4. The MSR deployment already includes the NFS mount at `/opt/softwareag/shared`
