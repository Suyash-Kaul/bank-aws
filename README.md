# Bank App: CI/CD Pipeline on AWS (GitHub Actions → Docker → ECR → ECS Fargate)

A Node.js application that is automatically tested, containerized, and deployed to AWS on every push to `main`. No manual steps and no long-lived AWS credentials.

**Live demo:** `http://http://bank-load-balancer-631645511.ap-south-1.elb.amazonaws.com/`
**Region:** `ap-south-1` (Mumbai)

---

## Architecture

```mermaid
flowchart LR
    Dev([Developer]) -->|git push to main| GH[GitHub Repository]
    GH -->|triggers| GA[GitHub Actions Workflow]

    subgraph CI["CI: Build and Test"]
        GA --> T[npm ci and npm test]
        T --> B[docker build]
    end

    GA -. OIDC token .-> STS[AWS STS: AssumeRoleWithWebIdentity]
    STS -. temporary credentials .-> GA

    B -->|push image tagged with commit SHA| ECR[(Amazon ECR)]

    subgraph CD["CD: Deploy"]
        GA -->|render new task definition| TD[ECS Task Definition]
        TD -->|rolling update| SVC[ECS Service: Fargate]
    end

    ECR -->|pull image| SVC
    SVC --> TASK[Container: Node.js 26]
    TASK -->|logs| CW[CloudWatch Logs]

    User([End User]) -->|HTTP 80| ALB[Application Load Balancer]
    ALB -->|health check /health, forward to port 3000| TASK
```

### Flow in plain words

1. A developer pushes code to `main`.
2. GitHub Actions starts, installs dependencies, and runs tests.
3. The workflow gets **temporary AWS credentials through OIDC**. No access keys are stored in GitHub.
4. Docker builds the image, which is tagged with the **commit SHA** and pushed to **Amazon ECR**.
5. The workflow renders a new ECS task definition pointing at that image and updates the **ECS Fargate service**.
6. ECS starts new tasks, waits for the **ALB health checks** to pass, then stops the old tasks (rolling deployment).
7. Users reach the app through the Application Load Balancer's DNS name.

---

## Tech stack

| Area | Tools |
|---|---|
| Application | Node.js 26 (LTS) |
| Containerization | Docker (`node:26-alpine`) |
| CI/CD | GitHub Actions |
| Registry | Amazon ECR |
| Compute | Amazon ECS on AWS Fargate |
| Networking | Application Load Balancer, VPC, Security Groups |
| Security | IAM (least-privilege role), GitHub OIDC federation |
| Observability | Amazon CloudWatch Logs |

---

## Key features

- **Fully automated deployments:** every push to `main` builds, tests, and releases the app.
- **Keyless authentication:** GitHub Actions assumes an IAM role through OIDC, scoped to this repository and branch.
- **Traceable releases:** each image is tagged with its Git commit SHA, so any running version maps to an exact commit and rollbacks are one task-definition revision away.
- **Zero-downtime rollouts:** ECS rolling updates behind an ALB, with health checks at `/health`.
- **Automatic failure handling:** the ECS deployment circuit breaker stops and rolls back a bad release.
- **Centralized logging:** container logs stream to CloudWatch.

---

## Repository structure

```
.
├── .github/
│   └── workflows/
│       └── deploy.yml          # CI/CD pipeline
├── .aws/
│   └── task-definition.json    # ECS task definition template
├── Dockerfile
├── .dockerignore
├── server.js                   # application entry point
├── package.json
└── README.md
```

---

## How the pipeline works

`.github/workflows/deploy.yml` runs these steps on every push to `main`:

| Step | Action |
|---|---|
| Checkout | `actions/checkout` |
| Set up Node 26 | `actions/setup-node` |
| Install and test | `npm ci`, `npm test` |
| Authenticate to AWS | `aws-actions/configure-aws-credentials` (OIDC role) |
| Log in to ECR | `aws-actions/amazon-ecr-login` |
| Build and push | `docker build` and `docker push` with the commit SHA tag |
| Render task definition | `aws-actions/amazon-ecs-render-task-definition` |
| Deploy | `aws-actions/amazon-ecs-deploy-task-definition` (waits for service stability) |

---

## AWS setup summary

1. **ECR:** private repository for the app image.
2. **ECS:** Fargate cluster, task definition (256 CPU, 512 MB), and a service with 1 desired task.
3. **ALB:** internet-facing, HTTP listener on port 80, target group on the container port with a `/health` check.
4. **Security groups:** ALB accepts port 80 from the internet. The tasks accept the container port only from the ALB's security group.
5. **IAM:**
   - Task execution role (`AmazonECSTaskExecutionRolePolicy`)
   - GitHub Actions deploy role with an OIDC trust policy restricted to this repo's `main` branch, and a least-privilege permissions policy (ECR push, ECS deploy, `iam:PassRole`)

---

## Run locally

```bash
git clone https://github.com/Suyash-Kaul/bank-aws.git
cd bank-aws
docker build -t bank-app .
docker run -p 3000:3000 bank-app
```

Open `http://localhost:3000`.

On Apple Silicon Macs, build with `--platform linux/amd64` so the image runs on Fargate's default x86 architecture.

---

## Problems I solved

| Problem | Cause | Fix |
|---|---|---|
| ECS deployment circuit breaker triggered | Tasks failed to start or pass health checks | Read the stopped-task reason and CloudWatch logs, then corrected port, health path, and networking |
| ALB DNS unreachable | Security group had no inbound rule for port 80 | Added an inbound HTTP rule and confirmed the ALB was internet-facing |
| `credentials could not be loaded` | Missing or misnamed secret and workflow permissions | Added the `AWS_ROLE_ARN` secret and `id-token: write` permission |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Trust policy `sub` condition did not match the repo and branch | Corrected the OIDC trust policy to the exact `repo:OWNER/REPO:ref:refs/heads/main` |
| `403 Forbidden` on image push | IAM policy lacked required ECR actions or had a mismatched repo ARN | Added the missing ECR actions and aligned the repository ARN |
| `service is MISSING` | Pipeline can update an ECS service but not create one | Created the service with the exact cluster and service names used in the workflow |

---

## Cost notes

The Application Load Balancer and the Fargate task are the main ongoing costs. When not demoing, set the service's desired count to 0 or delete the ALB and service.

---

## Future improvements

- [ ] Recreate the infrastructure with Terraform (Infrastructure as Code)
- [ ] Add a container vulnerability scan (Trivy) to the pipeline
- [ ] Run tests and linting on pull requests with branch protection
- [ ] HTTPS with Route 53 and an ACM certificate
- [ ] Store secrets in AWS Secrets Manager or SSM Parameter Store
- [ ] CloudWatch alarms and ECS auto scaling

---

## What I learned

- How to design a secure, automated delivery pipeline from source control to a container platform
- How OIDC federation replaces static credentials, and how IAM trust policies and permissions policies differ
- How ECS, ALB health checks, and security groups interact during a rolling deployment
- A systematic approach to debugging cloud deployments using service events, stopped-task reasons, and CloudWatch logs

---

## Author

**Suyash Kaul**
[LinkedIn](https://www.linkedin.com/in/suyashkaul) | [GitHub](https://github.com/Suyash-Kaul)