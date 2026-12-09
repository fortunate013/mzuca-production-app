# MZ-UCA Production App

A static web application served by Nginx in a Docker container.

## Project files
Index.html — application page
Dockerfile — builds the Nginx image and copies the page into it
.github/workflows/ci.yml — GitHub Actions workflow
.gitignore` — excludes local environment files

## Build and run locally

Build the image:
docker build -t mzuca-production-app:v1 .
Run the container:
docker run --rm -d --name mzuca-production-app -p 8080:80 mzuca-production-app:v1
Open [http://localhost:8080](http://localhost:8080). If port `8080` is busy, use another available host port, for example `-p 8082:80`.

## Lint and security scans

Hadolint was used to lint the Dockerfile:
hadolint Dockerfile
Trivy was used to scan the Dockerfile configuration:
trivy config Dockerfile
Build the image before scanning it with Trivy for vulnerabilities:
trivy image mzuca-production-app:v1

## Push to Amazon ECR

Set AWS_REGION to the region where the ECR repository exists. Get your AWS account ID:
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
Log in to ECR, tag the image, and push it:
aws ecr get-login-password --region "$AWS_REGION" \
  | docker login --username AWS --password-stdin \
      "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"
docker tag mzuca-production-app:v1 \
  "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/mzuca-production-app:v1"
docker push \
  "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/mzuca-production-app:v1"
