# oddball-code-challenge-repo-1756158847112

# Coding Challenge

## Problem Description
Hello, DevOps Engineer! In this challenge, you will be tasked with building a CI/CD pipeline using GitHub Actions to automate the deployment of a simple application to an AWS environment. The application will be a basic Node.js service that runs in a Docker container and is deployed to an Amazon ECS cluster. Your goal is to ensure that the service is properly deployed, monitored, and can be rolled back in case of errors.

## Requirements
1. Create a GitHub Actions workflow that:
   - Builds a Docker image from the provided Dockerfile.
   - Pushes the Docker image to Amazon ECR (Elastic Container Registry).
   - Deploys the image to an Amazon ECS service.
   - Includes error handling and rollback capabilities in case of deployment failures.
   
2. Write an Ansible playbook that sets up the necessary AWS infrastructure components, including:
   - An ECS cluster
   - An ECR repository
   - A sample security group and IAM roles for the ECS task

3. Document the CI/CD process and the Ansible playbook, outlining the steps taken and the rationale behind them.

## Technical Specifications
- Use the provided starter code files for the Node.js application and Docker configuration.
- The application should listen on a specific port and respond with a simple "Hello, World!" message.
- Use the AWS SDK for JavaScript to interact with AWS services.
- Ensure that your GitHub Actions workflow is stored in the `.github/workflows` directory of your repository.

## Evaluation Criteria
- **Functionality**: Does the CI/CD pipeline work as intended? Does the application deploy successfully?
- **Code Quality**: Is the code well-structured, readable, and follows best practices?
- **Documentation**: Is the process documented clearly and completely?
- **Error Handling**: Are there appropriate error handling and rollback mechanisms in place?
- **Infrastructure as Code**: Is the Ansible playbook well-organized and functional?

## Submission Instructions
1. Fork the provided repository to your own GitHub account.
2. Complete the coding challenge by implementing the required features and fixing any bugs in the starter files.
3. Push your changes to your forked repository.
4. Submit the link to your GitHub repository along with a brief description of your implementation and any challenges you faced.

## Starter Code Files

### `Dockerfile`
```dockerfile
# Use the official Node.js image
FROM node:14

# Create and change to the app directory
WORKDIR /usr/src/app

# Copy the package.json and install dependencies
COPY package.json ./
RUN npm install

# Copy the application code
COPY . .

# Expose the port the app runs on
EXPOSE 8080

# Start the application
CMD ["node", "app.js"]
```

### `app.js`
```javascript
const express = require('express');
const app = express();
const PORT = process.env.PORT || 8080;

app.get('/', (req, res) => {
    res.send('Hello, World!');
});

app.listen(PORT, () => {
    console.log(`Server is running on port ${PORT}`);
});
```

### `ci-cd.yml`
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Build Docker image
      run: |
        docker build -t my-app .

    - name: Log in to Amazon ECR
      run: |
        aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <your-account-id>.dkr.ecr.us-east-1.amazonaws.com

    - name: Push Docker image to ECR
      run: |
        docker tag my-app:latest <your-account-id>.dkr.ecr.us-east-1.amazonaws.com/my-app:latest
        docker push <your-account-id>.dkr.ecr.us-east-1.amazonaws.com/my-app:latest

    - name: Deploy to ECS
      run: |
        # Commands to deploy your Docker image to ECS
```

### `playbook.yml`
```yaml
---
- name: Set up AWS infrastructure
  hosts: localhost
  gather_facts: no
  tasks:
    - name: Create ECS Cluster
      ecs_cluster:
        name: my-ecs-cluster

    - name: Create ECR Repository
      ecr_repository:
        name: my-app
        state: present

    - name: Create Security Group
      ec2_group:
        name: my-app-sg
        description: Security group for my app
        region: us-east-1
        rules:
          - proto: tcp
            from_port: 80
            to_port: 80
            cidr_ip: 0.0.0.0/0
```

### Notes
- Be sure to replace `<your-account-id>` with your actual AWS account ID in the `ci-cd.yml` file.
- The starter files contain some bugs that you'll need to identify and fix during the challenge.
- You have 90 minutes to complete this challenge. Good luck!