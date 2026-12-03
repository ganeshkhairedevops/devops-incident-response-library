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
| Repository Name | `image-ecr`                                              |
| Region          | `us-east-1`                                                 |
| Repository URI  | `130289976483.abe.ecr.us-east-1.amazonaws.com/image-ecr` |

---

# 🔧 Step 1: Create ECR Repository

```bash
aws ecr create-repository \
  --repository-name image-ecr \
  --region us-east-1
```

---

# 🔐 Step 2: Authenticate Docker to ECR

```bash
aws ecr get-login-password --region us-east-1 | \
docker login --username AWS --password-stdin 130289976483.abe.ecr.us-east-1.amazonaws.com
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
docker build -t image-ecr .
```

---

# 🏷️ Step 4: Tag the Image

```bash
docker tag image-ecr:latest \
130289976483.abe.ecr.us-east-1.amazonaws.com/image-ecr:latest
```

---

# 🚀 Step 5: Push Image to ECR

```bash
docker push 130289976483.abe.ecr.us-east-1.amazonaws.com/image-ecr:latest
```

---

# 🔍 Step 6: Verify Image

```bash
aws ecr list-images \
--repository-name image-ecr \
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
Docker Image (image-ecr:latest)
        │
        ▼
Amazon ECR (image-ecr)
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
