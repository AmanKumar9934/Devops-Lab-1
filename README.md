# Devops-Lab-1
DevOps Foundations & Continuous Integration (CI/CD)

Lab 1 – CI/CD Workflow Implementation Using Git, GitHub and Jenkins

Project Overview

This project demonstrates the implementation of a basic Continuous Integration and Continuous Deployment (CI/CD) pipeline using Git, GitHub, and Jenkins.

The objective is to automate the software delivery process, including source code management, building, testing, and deployment.

The practical was performed using Ubuntu 24.04 through WSL2 on Windows 11.

Technologies Used

Technology| Purpose
Windows 11| Host Operating System
WSL2| Linux Environment
Ubuntu 24.04| Operating System
Git| Version Control
GitHub| Source Code Hosting
Java 21| Jenkins Runtime
Jenkins| CI/CD Automation
Python| Sample Application
Pytest| Automated Testing

CI/CD Workflow Architecture

Developer
    |
    v
   Git
    |
    v
GitHub Repository
    |
    v
  Jenkins
    |
    v
+----------------+
|  Build Stage   |
+----------------+
    |
    v
+----------------+
|   Test Stage   |
+----------------+
    |
    v
+----------------+
|  Deploy Stage  |
+----------------+
    |
    v
Application Deployed

Pipeline Stages

1. Build

- Jenkins creates a Python virtual environment.
- Installs project dependencies.
- Checks application syntax.

2. Test

- Executes automated test cases using Pytest.
- Verifies application functionality.
- Reports test results.

3. Deploy

- Creates a deployment directory.
- Copies the application files into the deployment folder.

4. Post-Build

- Archives deployment artifacts.
- Displays pipeline execution status.

Project Objectives

- Understand Git and version control.
- Create and manage GitHub repositories.
- Install and configure Jenkins.
- Implement an automated CI/CD pipeline.
- Execute Build, Test, and Deploy stages.
- Automate application deployment.

Results

The CI/CD workflow was successfully implemented.

- Git repository created and pushed to GitHub.
- Jenkins configured to retrieve source code.
- Automated pipeline executed successfully.
- Build, Test, and Deploy stages completed.
- Automated tests passed.
- Application copied into the deployment directory.

Conclusion

Successfully implemented a basic CI/CD workflow using Git, GitHub, and Jenkins on Ubuntu through WSL2 on Windows.

This practical provided hands-on experience with version control, automated builds, software testing, pipeline configuration, and application deployment.

