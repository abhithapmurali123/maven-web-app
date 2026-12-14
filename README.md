
# Maven Web App - CI/CD Pipeline | Abhitha P Murali

## Project Overview

This project is my complete DevOps CI/CD Pipeline.
Java Maven Web App - GitHub-il push cheyyumbol Jenkins auto build cheythu SonarQube, Nexus, Tomcat, Docker vazhi deploy cheyyum.

I built this pipeline step-by-step on AWS EC2, fixed all errors and made it fully green.

**Live App:** http://<EC2-PUBLIC-IP>:8082/maven-web-app

| Project Detail | Value |
| --- | --- |
| GitHub Repo | abhithapmurali123/maven-web-app |
| Branch | master |
| Maven Coordinates | org.scopeindia:01-maven-web-app:3.0-RELEASE |
| WAR Output | target/maven-web-app.war |
| Tomcat Context | /maven-web-app |
| Docker Hub Image | abhithamurali/mavenwebapp:latest |
| Jenkins Job Name | project-pipeline |

## Tools & Ports

| Tool | Port / Version |
| --- | --- |
| Jenkins | 8080 |
| SonarQube | 9000 |
| Nexus | 8081 |
| Tomcat 9 | 8082 |
| Maven | 3.9.9 |
| Java | 17 |
| Docker | Latest |
| OS | Ubuntu 26.04 - AWS EC2 |

## My Pipeline Stages

1. Tool Install
2. Git Clone
3. Maven Build
4. SonarQube Analysis
5. Quality Gate
6. Publish WAR to Nexus
7. Deploy WAR to Tomcat
8. Docker Build
9. Docker Push

## What I Did - Full Steps

### 1. EC2 Setup
- Ubuntu 26.04 EC2 instance launch cheythu
- Security Group-il ports open cheythu: 8080, 9000, 8081, 8082, 22
- MobaXterm vazhi SSH connect cheythu

### 2. Jenkins, Java, Docker Install
- Java 17, Jenkins LTS, Docker install cheythu
- Jenkins user-nu Docker access koduthu:
```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
