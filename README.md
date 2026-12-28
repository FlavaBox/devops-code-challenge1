# DevOps Code Challenge 1 — Containerized Full-Stack App on AWS ECS

Full-stack React + Node.js/Express application containerized with Docker, provisioned on AWS with Terraform, deployed via Jenkins CI/CD (`main`) and GitHub Actions OIDC GitOps (`gitops`), and validated with load-tested ECS Fargate auto scaling.

## Architecture
- **Frontend:** React SPA served on port `3000` on AWS ECS Fargate (private subnets)
- **Backend:** Node.js/Express API returning a UUID on port `8080` on AWS ECS Fargate (private subnets)
- **Networking:** Custom VPC (`10.0.0.0/16`) across two Availability Zones in `us-east-1` with public/private subnets, NAT Gateways, and an Application Load Balancer (ALB) routing `/` to the frontend and `/api/*` to the backend
- **Container Registry:** Amazon ECR repositories for frontend and backend images
- **CI/CD (`main` branch):** Jenkins running in Docker on an EC2 instance with a GitHub webhook (`Jenkinsfile` builds, pushes to ECR, and forces ECS deployments)
- **GitOps (`gitops` branch):** GitHub Actions workflow (`.github/workflows/deploy.yml`) authenticating to AWS via IAM OIDC (no static AWS keys) to build, push to ECR, and deploy to ECS

## Local Setup (Docker)
```bash
# Build and run backend
cd backend
docker build -t backend:latest .
docker run -d -p 8080:8080 --name backend backend:latest

# Build and run frontend
cd ../frontend
docker build -t frontend:latest .
docker run -d -p 3000:3000 --name frontend frontend:latest
```
Open `http://localhost:3000` to verify `SUCCESS` and a generated UUID.

## Terraform Infrastructure (`us-east-1`)
```bash
cd terraform
terraform init
terraform plan
terraform apply
```
Key outputs include the ALB DNS name, ECR repository URLs, ECS cluster/service names, and Jenkins EC2 public IP. Update `backend/config.js` (`CORS_ORIGIN`) and `frontend/src/config.js` (`API_URL`, including the trailing `/api/` to match the ALB `/api/*` listener rule) with the ALB DNS name before pushing.

## Jenkins Setup (`main` branch)
1. SSH into the Jenkins EC2 instance and run Jenkins in Docker with the host Docker socket mounted and AWS CLI + Docker CLI installed inside the container.
2. Install Pipeline, Git, Docker Pipeline, and AWS plugins, and configure GitHub credentials plus a GitHub webhook pointing to `http://<JENKINS_PUBLIC_IP>:8080/github-webhook/`.
3. Push to `main` to trigger automated Docker builds, ECR pushes, and ECS Fargate rolling deployments.

## GitOps Setup (`gitops` branch)
- Configured an AWS IAM OIDC identity provider (`https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com`) and an IAM role scoped to the repository's `gitops` branch (`sub` claim) with ECR and ECS permissions.
- Pushing to `gitops` runs `.github/workflows/deploy.yml` in GitHub Actions to build, push to ECR, and update both ECS services without storing long-lived AWS credentials.

## Load Testing & Auto Scaling Results
- **Policy:** ECS Target Tracking Auto Scaling on average CPU utilization (`50%` target, `min_tasks = 1`, `max_tasks = 4`).
- **Load test:** Ran `siege` in benchmark mode via Docker from the Jenkins EC2 against `http://<ALB_DNS>` (`-b -c 200 -t 4M` across parallel containers).
- **Result:** Frontend CPU crossed the target threshold, CloudWatch `AlarmHigh` triggered, and ECS automatically scaled out additional frontend Fargate tasks before scaling back in once load ended.

## Teardown
Empty the ECR repositories (if images are present), then run:
```bash
cd terraform
terraform destroy
```
Verify in the AWS Console (`us-east-1`) that no EC2 instances, NAT Gateways, Elastic IPs, or Load Balancers remain.