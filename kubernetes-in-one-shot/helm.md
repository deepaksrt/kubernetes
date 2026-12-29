# Helm in Kubernetes

## What is Helm?

Helm is a package manager for Kubernetes. It helps us install, upgrade, manage, and uninstall applications inside a Kubernetes cluster.

Helm uses Charts to package Kubernetes resources such as Deployments, Services, ConfigMaps, and other YAML files.

### Why do we use Helm?

- Simplifies Kubernetes application deployment.
- Manages multiple Kubernetes YAML files.
- Supports application upgrades and rollbacks.
- Allows customization using `values.yaml`.
- Helps deploy applications in different environments such as Development, Testing, and Production.

---

## Step 1: Create a Helm Directory

First, create a directory named `helm`:

```bash
mkdir helm
cd helm
```

## Step 2: Install Helm

Download the official Helm installation script:

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
```

Give executable permission to the script:

```bash
chmod 700 get_helm.sh
```

Run the installation script:

```bash
./get_helm.sh
```

Verify Helm installation:

```bash
helm version
```

**Note:** This installation script installs Helm 4. Check the official Helm documentation for installation details.

---

## Step 3: Create a Helm Chart

Create an Apache Helm Chart:

```bash
helm create apache-helm
```

This command automatically generates a Helm Chart directory with the required files and folders.

Navigate inside the Chart directory:

```bash
cd apache-helm
```

### View the Helm Chart Structure

Use the `tree` command to view all directories and files:

```bash
tree
```

If the tree command is not installed:

```bash
sudo apt install tree
```

### Helm Chart Directory Structure

```text
apache-helm/
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
    ├── deployment.yaml
    ├── hpa.yaml
    ├── ingress.yaml
    ├── service.yaml
    ├── serviceaccount.yaml
    ├── _helpers.tpl
    ├── NOTES.txt
    └── tests/
```

### Important Files and Directories

- **Chart.yaml:** Contains chart metadata, name, version, and API version.
- **values.yaml:** Contains default configuration values for the application.
- **templates/:** Contains Kubernetes YAML templates.
- **charts/:** Stores chart dependencies.
- **_helpers.tpl:** Contains reusable Helm template definitions.
- **NOTES.txt:** Displays helpful information after installation.

---

## Step 4: Package the Helm Chart

Move back to the Helm directory:

```bash
cd ..
```

Package the Apache Helm Chart:

```bash
helm package apache-helm/
```

**Note:** This command packages the Chart into a `.tgz` archive file.

For example:

```text
apache-helm-0.1.0.tgz
```

The package can be used for distributing and deploying the Helm Chart.

---

## Step 5: Install Apache in Development Environment

Install Apache using Helm:

```bash
helm install dev-apache apache-helm -n dev-apache --create-namespace
```

**Command Explanation:**

- `helm install`: Installs a Helm Chart.
- `dev-apache`: Release name.
- `apache-helm`: Chart directory.
- `-n dev-apache`: Specifies the namespace.
- `--create-namespace`: Creates the namespace if it does not exist.

## Step 6: Install Apache in Production Environment

Install the same Chart in the Production namespace:

```bash
helm install prd-apache apache-helm -n prd-apache --create-namespace
```

**Note:** We can use the same Helm Chart to deploy applications in different environments with different release names and namespaces.

### Verify Helm Releases

Check all Helm releases:

```bash
helm list -A
```

Check Development resources:

```bash
kubectl get all -n dev-apache
```

Check Production resources:

```bash
kubectl get all -n prd-apache
```

---

# Helm Upgrade Process

Suppose we need to modify our application according to new requirements.

We can update the existing Helm Chart by modifying its YAML files.

## Step 7: Modify Helm Chart Configuration

Navigate to the Chart directory:

```bash
cd apache-helm
```

We can modify different files according to our requirements:

- `values.yaml`
- `templates/deployment.yaml`
- `templates/service.yaml`
- Other YAML files inside the templates directory.

**Note:** For example, we can change the replica count, container image, service type, port, and resource limits.

### Update Chart Version

Open `Chart.yaml`:

```bash
vim Chart.yaml
```

Increase the Chart version after making changes.

For example:

```yaml
apiVersion: v2
name: apache-helm
description: A Helm chart for Kubernetes
type: application
version: 0.2.0
appVersion: "1.16.0"
```

**Important:**

- `apiVersion` specifies the Helm Chart format version. Do not change it just because application configuration has changed.
- `version` should be incremented when releasing an updated Chart.
- `appVersion` represents the application version and can be updated when the application itself changes.

## Step 8: Package the Updated Helm Chart

Move back to the Helm directory:

```bash
cd ..
```

Package the updated Chart:

```bash
helm package apache-helm/
```

This generates a new `.tgz` archive with the updated Chart version.

## Step 9: Upgrade the Production Release

Upgrade the existing Production release:

```bash
helm upgrade prd-apache ./apache-helm -n prd-apache
```

**Note:** Helm updates the existing release using the modified Chart configuration.

The release name remains `prd-apache`. A new release is not created.

### Verify the Upgrade

```bash
helm list -n prd-apache
```

Check the release history:

```bash
helm history prd-apache -n prd-apache
```

---

# Helm Rollback Process

Suppose the latest application update causes an issue and we want to return to the previous working version.

Helm provides the rollback command to restore an earlier release revision.

## Step 10: Rollback to the Previous Revision

Check the release history:

```bash
helm history prd-apache -n prd-apache
```

Rollback to revision 1:

```bash
helm rollback prd-apache 1 -n prd-apache
```

**Command Explanation:**

- `helm rollback`: Restores a previous release revision.
- `prd-apache`: Release name.
- `1`: Revision number to restore.
- `-n prd-apache`: Specifies the Production namespace.

**Note:** Rollback creates a new revision that restores the configuration of the selected previous revision.

### Verify Rollback

```bash
helm history prd-apache -n prd-apache
```

```bash
helm list -n prd-apache
```

---

# Important Helm Commands

| Command | Description |
|---|---|
| `helm version` | Check Helm version |
| `helm create` | Create a new Helm Chart |
| `helm package` | Package a Helm Chart |
| `helm install` | Install a Helm Chart |
| `helm list -A` | List all Helm releases |
| `helm upgrade` | Upgrade an existing release |
| `helm history` | View release history |
| `helm rollback` | Restore a previous revision |
| `helm uninstall` | Uninstall a Helm release |
| `helm status` | Check release status |

---

## Conclusion

Helm makes Kubernetes application management easier by providing a structured way to package, deploy, upgrade, and roll back applications.

In this practical, we learned:

1. Installing Helm.
2. Creating an Apache Helm Chart.
3. Understanding Helm Chart directory structure.
4. Packaging a Helm Chart.
5. Deploying Apache in Development and Production namespaces.
6. Modifying Chart configuration.
7. Upgrading an existing release.
8. Rolling back to a previous release revision.

**Technologies Used:** Kubernetes, Helm, YAML, Linux.
