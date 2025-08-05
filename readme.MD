
# 🚀 Helm Deployment 

This repository presents a **real-world implementation of Helm**, the Kubernetes package manager, used to deploy microservices such as **MongoDB**, **MySQL**, and more in the [K8-RoboShop](https://github.com/daws-84s/k8-roboshop-helm.git) project.

As a DevOps practitioner, I use this space to **demonstrate production-ready Helm deployments** while sharing practical insights for those looking to scale Kubernetes workloads efficiently.

> If you're exploring Helm or managing Kubernetes at scale, this repository serves as a practical, hands-on reference to get things done — the right way.

---

## 📦 What is Helm?

**Helm** is a powerful **package manager for Kubernetes**, similar to `apt` or `yum`. It simplifies the deployment and management of applications by packaging Kubernetes manifests into reusable units called **charts**.

### 🔑 Key Benefits

* 🔧 Declarative templating for Kubernetes YAML
* 🔁 Seamless upgrades, rollbacks, and versioning
* 📁 Centralized config with `values.yaml`
* ✅ CI/CD-friendly for repeatable deployments

---

## 🧰 Installing Helm

Install Helm using the official install script:

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

✅ Verify installation:

```bash
helm version
```

---

## 📂 Helm Chart Structure

Helm charts follow a standardized directory layout:

| File/Folder   | Purpose                                               |
| ------------- | ----------------------------------------------------- |
| `Chart.yaml`  | Metadata about the chart (name, version, description) |
| `values.yaml` | Default configuration values                          |
| `templates/`  | Templated Kubernetes manifests                        |

During deployment:

* Helm reads from `values.yaml`
* Placeholders like `{{ .Values.image.repository }}` are dynamically substituted
* Final manifests are rendered and sent to the Kubernetes API

---

## 🚀 Deploying a Helm Chart

From within a chart directory, run:

```bash
helm install <release-name> .
```

Example:

```bash
helm install nginx .
```

📝 Use the following commands to verify:

```bash
helm list
kubectl get pods
kubectl get svc
```

> If `replicaCount: 4` is set in `values.yaml`, 4 pods will be created.

---

## 🛠 Templating Logic in Helm

Helm's rendering engine processes:

1. `Chart.yaml` for metadata
2. Templates from the `templates/` folder
3. Values from `values.yaml`

### Example:

```yaml
# values.yaml
replicaCount: 4
```

```yaml
# templates/deployment.yaml
spec:
  replicas: {{ .Values.replicaCount }}
```

---

## 🔄 Helm CLI Reference

| Command                      | Description                       |
| ---------------------------- | --------------------------------- |
| `helm install <name> .`      | Install a new release             |
| `helm list`                  | List all installed releases       |
| `helm status <name>`         | Get the status of a release       |
| `helm upgrade <name> .`      | Upgrade a release with new values |
| `helm rollback <name> <rev>` | Rollback to a previous revision   |
| `helm history <name>`        | Show deployment revision history  |

✅ Check last command status:

```bash
echo $?
```

---

## 📦 Real-World Use Case: Open Source App Deployments

Helm simplifies deploying production-grade components:

* Databases (MongoDB, MySQL)
* Web and backend services
* Monitoring, logging, and messaging stacks

Helm also supports **external chart repositories**, just like Linux uses `.repo` files:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm search repo mysql
```

---

## 📡 Stateful Workloads & Dynamic Provisioning

Helm enables:

* 📦 Dynamic Persistent Volume Claims using `StorageClass`
* 🧠 StatefulSets with headless services
* 🎯 Custom container images set via `values.yaml`

### Example:

```yaml
image:
  repository: mongo
  tag: 6.0
```

---

## 🎯 Conclusion

Helm enables clean, modular, and production-ready Kubernetes deployments by offering:

* YAML templating with real configuration control
* Seamless upgrades and rollbacks
* Versioned, reusable charts for scalable CI/CD

Whether you're deploying microservices or full-stack applications, Helm helps turn infrastructure into **code that scales**.

---

## 📁 Project Repository

👉 [K8-RoboShop-Helm GitHub Repository](https://github.com/daws-84s/k8-roboshop-helm.git)

> This repository will continue evolving with improved chart structures, real-world patterns, and CI/CD integration examples.

---

