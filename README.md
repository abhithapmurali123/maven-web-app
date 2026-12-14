# Maven Web App - CI/CD Pipeline

## Project Overview

This project automates the build and delivery of a Java Maven Web Application using Jenkins on AWS EC2.

Jenkins pipeline builds WAR with Maven, checks code quality with SonarQube, publishes WAR to Nexus, deploys to Tomcat, and pushes Docker image to Docker Hub.

**Live App:** http://<EC2-PUBLIC-IP>:8082/maven-web-app

| Project Detail | Value |
| --- | --- |
| GitHub Repo | abhithapmurali123/maven-web-app |
| Branch | master |
| Maven Coordinates | org.scopeindia:01-maven-web-app:3.0-RELEASE |
| WAR Output | target/maven-web-app.war |
| Tomcat Context | /maven-web-app |
| Docker Hub Image | abhithamurali/mavenwebapp:latest |
| Jenkins Job | project-pipeline |

## Tools & Ports

| Tool | Configuration |
| --- | --- |
| Jenkins | Port 8080 |
| Maven | 3.9.12 |
| Java | 17 |
| SonarQube | Port 9000, lts-community |
| Nexus | Port 8081, 3.99.2 |
| Tomcat 9 | Port 8082 |
| Docker | Build & Push Image |
| OS | Ubuntu 26.04 - AWS EC2 |

## Pipeline Stages

1. Tool Install
2. Git Clone
3. Maven Build
4. SonarQube Analysis
5. Quality Gate
6. Publish WAR to Nexus
7. Deploy WAR to Tomcat
8. Docker Build
9. Docker Push

## Setup Steps

### 1. EC2 Setup
Ubuntu 26.04 EC2 launch cheythu. Security Group-il ports open cheythu: 22, 8080, 9000, 8081, 8082. MobaXterm vazhi SSH connect cheythu.

### 2. Jenkins, Java & Docker
Java 17, Jenkins LTS, Docker install cheythu. Jenkins user-nu Docker access koduthu, Jenkins restart cheythu.

### 3. SonarQube & Nexus
Rendum Docker containers aayi run cheythu. SonarQube - 9000, Nexus - 8081. Persistent volumes use cheythu.

### 4. Tomcat Setup
Tomcat 9 install cheythu `/opt/tomcat9`-il. Jenkins 8080 use cheyyunnathukond Tomcat port 8082 aakki. `tomcat-users.xml`-il manager-script role ulla user undakki.

### 5. settings.xml Configuration
Jenkins-il Nexus & Tomcat connect cheyyan `~/.m2/settings.xml` create cheythu, Nexus & TomcatServer details add cheythu. Pinne athu Jenkins home-il copy cheythu.

### 6. Jenkins Credentials
| Credential ID | Purpose |
| --- | --- |
| nexus-maven-settings | Secret file - Nexus settings |
| TomcatServer | Tomcat deploy |
| dockerhub-creds | Docker Hub login - Token as password |
| SonarQube token | SonarQube analysis |

### 7. Webhooks
**SonarQube Webhook:** `http://<EC2-PRIVATE-IP>:8080/sonarqube-webhook/`
**GitHub Webhook:** `http://<EC2-PUBLIC-IP>:8080/github-webhook/`

## Errors I Fixed

| Error | Fix |
| --- | --- |
| `Expected root element 'settings' but found 'servers'` | `<settings>` tag add cheythu |
| `cargo.remote.username and password mandatory` | Jenkinsfile-il `credentialsId: 'TomcatServer'` add cheythu |
| Docker `unauthorized` | DockerHub-il puthiya Access Token undakki update cheythu |
| Quality Gate stuck | SonarQube webhook add cheythu |

## Verify Results

- **Jenkins:** All 9 stages green ✅
- **SonarQube:** Quality Gate OK ✅
- **Nexus:** WAR & POM in maven-releases ✅
- **Tomcat:** App open aayi, HTTP 200 ✅
- **Docker Hub:** `abhithamurali/mavenwebapp:latest` ✅

## Security Notes

Passwords / Tokens GitHub-il idittilla. `settings.xml` commit cheythittilla. Real EC2 IP README-il idanda.

## Author

**Abhitha P Murali**
