# Kubernetes NGINX with AWS Application Load Balancer (Production 503 Debugging)

## 🚀 Project Summary

This project showcases hands-on experience deploying a containerized application on **Kubernetes**, exposing it using **NodePort**, and integrating with **AWS Application Load Balancer (ALB)**.

It demonstrates real-world **production-style troubleshooting** by identifying and resolving a critical **503 Service Temporarily Unavailable** issue caused by an **AWS Availability Zone (AZ) misconfiguration**.

This project reflects practical skills in **Kubernetes networking, AWS Load Balancing, and cloud infrastructure debugging**.

---

## 🛠️ Tech Stack

- Kubernetes
- Docker
- AWS EC2
- AWS Application Load Balancer (ALB)
- AWS Target Groups
- Linux (Ubuntu)
- Git & GitHub

---

## 🧱 Architecture

```
User
  |
  v
AWS Application Load Balancer (ALB)
  |
  v
EC2 Worker Node (NodePort)
  |
  v
Kubernetes Service (NodePort)
  |
  v
Kubernetes Pod (NGINX :80)
```

---

## 📂 Repository Structure

```
k8s-using-loadbalancing/
├── README.md
├── pod.yml
└── service.yml
```

---

## 🔧 Kubernetes Configuration

### Pod (`pod.yml`)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mypod
  labels:
    app: mynginx
spec:
  containers:
    - name: mycontainer
      image: nginx
      ports:
        - containerPort: 80
```

---

### Service (`service.yml`)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysvc
spec:
  selector:
    app: mynginx
  type: NodePort
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

---

## 🚀 Deployment & Validation

```bash
kubectl apply -f pod.yml
kubectl apply -f service.yml

kubectl get pods -o wide
kubectl get svc mysvc
```

Validated external access using:

- NodeIP:NodePort
- AWS ALB DNS name

---

## ❌ Production Issue: 503 Service Temporarily Unavailable

### Business Impact

- Application inaccessible through Load Balancer
- ALB returning HTTP 503
- Target Group showing Unhealthy/Unused targets

---

## 🔍 Root Cause Analysis

Identified a critical **AWS Availability Zone mismatch**:

- EC2 Kubernetes node running in: `ap-south-1c`
- ALB subnets not enabled for: `ap-south-1c`

As a result, ALB could not route traffic to the Kubernetes node.

---

## ✅ Resolution

- Enabled correct subnet (`ap-south-1c`) on ALB
- Verified Target Group health checks
- Confirmed backend targets became **Healthy**

### Result

- ALB successfully routed traffic to Kubernetes Service
- 503 errors eliminated
- Application accessible via ALB DNS

---

## 🔐 Security & Networking Highlights

- Configured NodePort range (30000–32767) on EC2 Security Groups
- Configured ALB Security Groups for HTTP access
- Validated health checks and backend connectivity

---

## 💡 Best Practices Demonstrated

- Systematic cloud infrastructure troubleshooting
- AWS ALB + Kubernetes NodePort integration
- Availability Zone alignment for high availability
- Production-style root cause analysis (RCA)
- Clean GitHub project structure and documentation

---

## 🎯 Key Skills Demonstrated

- Kubernetes networking & services
- AWS Load Balancer & Target Groups
- Cloud security group configuration
- Debugging 503 errors in production-like environments
- Infrastructure problem isolation & resolution
- DevOps troubleshooting methodology

---

## 👨‍💻 Author

**Rajiv Nakhawa**  
Aspiring DevOps Engineer | AWS | Docker | Kubernetes | Linux  

---

## 📬 Contact

Feel free to connect with me on LinkedIn or GitHub for DevOps & Cloud opportunities.

---

⭐ This project represents hands-on production troubleshooting experience and cloud-native operations skills.
