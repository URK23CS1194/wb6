# wb6
Use kubectl commands to create, scale, and manage Kubernetes resources like pods and deployments.




---

## ✅ **Aim**

To create, scale, and manage **Kubernetes resources (Pods and Deployments)** using **kubectl commands**.

---

## 📖 **Description**

Kubernetes is a container orchestration tool used to **deploy, manage, and scale containerized applications** automatically.

In this experiment, we use **kubectl (Kubernetes command-line tool)** to:

* Create a deployment using an **NGINX container**
* Scale the number of running pods
* Expose the application as a service
* Inspect logs and resources
* Clean up Kubernetes objects
* Deploy using a YAML configuration file

This demonstrates basic **Kubernetes resource management lifecycle**.

---

## 🛠️ **Procedure**

---

## 1️⃣ Create a Deployment

```bash id="kube1"
kubectl create deployment myapp --image=nginx:latest
```

👉 Check deployments:

```bash id="kube2"
kubectl get deployments
```

👉 Check running pods:

```bash id="kube3"
kubectl get pods
```

---

## 2️⃣ Scale the Deployment

👉 Scale up to 3 replicas:

```bash id="kube4"
kubectl scale deployment myapp --replicas=3
```

👉 Verify pods:

```bash id="kube5"
kubectl get pods
```

👉 Scale down to 1 replica:

```bash id="kube6"
kubectl scale deployment myapp --replicas=1
```

---

## 3️⃣ Expose, Inspect & Debug

👉 Expose deployment as a service:

```bash id="kube7"
kubectl expose deployment myapp --port=80 --type=NodePort
```

👉 View services:

```bash id="kube8"
kubectl get services
```

👉 Describe pod details:

```bash id="kube9"
kubectl describe pod <pod-name>
```

👉 View logs:

```bash id="kube10"
kubectl logs <pod-name>
```

---

## 4️⃣ Clean Up Resources

```bash id="kube11"
kubectl delete deployment myapp
kubectl delete service myapp
```

---

## 5️⃣ Using YAML Manifest (Deployment)

### 📄 `deployment.yaml`

```yaml id="kubeyaml1"
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: nginx:latest
        ports:
        - containerPort: 80
```

---

## 6️⃣ Apply YAML file

```bash id="kube12"
kubectl apply -f deployment.yaml
```

👉 Verify all resources:

```bash id="kube13"
kubectl get all
```

---

## 🎯 **Result**

Thus, Kubernetes resources were successfully created, scaled, exposed, inspected, and managed using **kubectl commands and YAML configuration**, demonstrating basic container orchestration operations.

---


kubectl create deployment myapp --image=nginx:latest
kubectl get deployments
kubectl get pods

# Scale up to 3 replicas
kubectl scale deployment myapp --replicas=3
kubectl get pods

# Scale back down
kubectl scale deployment myapp --replicas=1


kubectl expose deployment myapp --port=80 --type=NodePort
kubectl get services
kubectl describe pod <pod-name>
kubectl logs <pod-name>

# Clean up
kubectl delete deployment myapp
kubectl delete service myapp

apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: nginx:latest
        ports:
        - containerPort: 80


kubectl apply -f deployment.yaml
kubectl get all
        

