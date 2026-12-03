# 🐳 AWS ECR Setup & Docker Image Push

## 📌 Task Overview

The DevOps team needs to:

* Create a private Amazon ECR repository
* Build a Docker image from a Dockerfile
* Push the image to ECR with tag `latest`

---

# 📦 ECR Repository Details

| Attribute       | Value                                                       |
| --------------- | ----------------------------------------------------------- |
| Repository Name | `nautilus-ecr`                                              |
| Region          | `us-east-1`                                                 |
| Repository URI  | `130975976463.dkr.ecr.us-east-1.amazonaws.com/nautilus-ecr` |

---

# 🔧 Step 1: Create ECR Repository

```bash
aws ecr create-repository \
  --repository-name nautilus-ecr \
  --region us-east-1
```

---

# 🔐 Step 2: Authenticate Docker to ECR

```bash
aws ecr get-login-password --region us-east-1 | \
docker login --username AWS --password-stdin 130975976463.dkr.ecr.us-east-1.amazonaws.com
```

Expected output:

```text
Login Succeeded
```

---

# 🏗️ Step 3: Build Docker Image

Navigate to the directory containing Dockerfile:

```bash
cd /root/pyapp
```

Build the image:

```bash
docker build -t nautilus-ecr .
```

---

# 🏷️ Step 4: Tag the Image

```bash
docker tag nautilus-ecr:latest \
130975976463.dkr.ecr.us-east-1.amazonaws.com/nautilus-ecr:latest
```

---

# 🚀 Step 5: Push Image to ECR

```bash
docker push 130975976463.dkr.ecr.us-east-1.amazonaws.com/nautilus-ecr:latest
```

---

# 🔍 Step 6: Verify Image

```bash
aws ecr list-images \
--repository-name nautilus-ecr \
--region us-east-1
```

Expected output:

```json
{
  "imageIds": [
    {
      "imageTag": "latest"
    }
  ]
}
```

---

# 🏗️ Architecture

```text
Dockerfile (/root/pyapp)
        │
        ▼
Docker Image (nautilus-ecr:latest)
        │
        ▼
Amazon ECR (nautilus-ecr)
```

---

# ✅ Final Result

✔ ECR repository created
✔ Docker image built from Dockerfile
✔ Image tagged with `latest`
✔ Image pushed successfully to ECR

---

# 💡 DevOps Best Practices

* Always tag images properly (`latest`, version tags)
* Use ECR for secure image storage
* Authenticate before pushing images
* Verify images after push

---

# ⚠️ Common Errors

| Issue                       | Fix                         |
| --------------------------- | --------------------------- |
| `no basic auth credentials` | Run docker login again      |
| Push denied                 | Check repo URI & account ID |
| Image not found             | Ensure correct tag          |

---

🚀 **Task Completed Successfully**
