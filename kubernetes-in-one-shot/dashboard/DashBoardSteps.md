# Kubernetes Dashboard Deployment (KIND)

## 1. Deploy the Kubernetes Dashboard

Apply the official Kubernetes Dashboard manifest:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
```

## 2. Create an Admin User

Create a file named `dashboard-admin-user.yml`.

Add the following configuration:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: admin-user
    namespace: kubernetes-dashboard
```

Apply the configuration:

```bash
kubectl apply -f dashboard-admin-user.yml
```

## 3. Get the Access Token

Generate an access token for the admin user:

```bash
kubectl -n kubernetes-dashboard create token admin-user
```

Copy the generated token. You will need it to log in to the Dashboard.

> **Security Note:** The admin token provides cluster-admin privileges. Never share it or upload it to GitHub.

## 4. Access the Kubernetes Dashboard

Start the Kubernetes proxy:

```bash
kubectl proxy
```

Keep this terminal running.

Open the following URL in your browser:

[http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/](http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/)

Select **Token** authentication and paste the access token generated in the previous step.

## 5. Delete the KIND Cluster

To delete the KIND cluster, run:

```bash
kind delete cluster --name my-kind-cluster
```

## 6. Important Notes

- **Multiple Clusters:** KIND supports multiple clusters. Use a unique `--name` for each cluster.
- **Custom Node Images:** Specify Kubernetes versions by updating the image in the KIND configuration file.
- **Ephemeral Clusters:** KIND clusters are local development clusters. Their lifecycle depends on the Docker/container runtime and cluster configuration.
- **Admin Access:** The `cluster-admin` role provides full control over the Kubernetes cluster. Use it only for learning and testing.
