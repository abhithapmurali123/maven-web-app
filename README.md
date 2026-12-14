# Maven Web App - CI/CD Pipeline | Abhitha P Murali

## Project Overview

This project is my complete DevOps CI/CD Pipeline.
Java Maven Web App - GitHub-il push cheyyumbol Jenkins auto build cheythu SonarQube, Nexus, Tomcat, Docker vazhi deploy cheyyum.

I built this pipeline step-by-step on AWS EC2, fixed all errors and made it fully green.

**Live App:** http://<EC2-PUBLIC-IP>:8082/maven-web-app

| Project Detail | Value |
| --- | --- |
| GitHub Repo | abhithapmurali123/maven-web-app |
| Branch | main |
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
* Ubuntu 26.04 EC2 instance launch cheythu
* Security Group-il ports open cheythu: 8080, 9000, 8081, 8082, 22
* MobaXterm vazhi SSH connect cheythu

### 2. Jenkins, Java, Docker Install
* Java 17, Jenkins LTS, Docker install cheythu
* Jenkins user-nu Docker access koduthu:
```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
### 3. SonarQube & Nexus - Docker-il
* SonarQube Docker container - Port 9000
* Nexus Docker container - Port 8081
* Persistent volumes use cheythu data save cheythu

### 4. Tomcat 9 Setup
* Tomcat 9 install cheythu `/opt/tomcat9`
* Port 8082 aakki, Jenkins 8080 use cheyyunnathukond
* `tomcat-users.xml`-il manager-script role ulla user undakki

### 5. http://settings.xml - My Main Fix
Ithaanu ente main issue aayirunnathu.

*Step 1:* File create cheythu:
nano ~/.m2/settings.xml
*Step 2:* Nexus + Tomcat rendu server add cheythu:
<settings>
  <servers>
    <server>
      <id>nexus</id>
      <username>admin</username>
      <password>****</password>
    </server>
    <server>
      <id>TomcatServer</id>
      <username>admin</username>
      <password>****</password>
    </server>
  </servers>
</settings>
*Important Fix:* First time file `<servers>` ennu thudangiyathukond error vannu:
> `Expected root element 'settings' but found 'servers'`

Athu fix cheyyan `<settings>` tag koodi add cheythu.

*Step 3:* Jenkins home-il copy cheythu, SFTP download venda:
sudo mkdir -p /var/lib/jenkins/.m2
sudo cp ~/.m2/settings.xml /var/lib/jenkins/.m2/settings.xml
sudo chown -R jenkins:jenkins /var/lib/jenkins/.m2
### 6. Jenkins Credentials
Jenkins-il ee credentials add cheythu:
Credential ID | Type | Purpose
nexus-maven-settings | Secret file | Nexus http://settings.xml
TomcatServer | Username with password | Tomcat deploy
dockerhub-creds | Username with password | Docker Hub - Token as password
SonarQube token | Secret text | SonarQube analysis
### 7. SonarQube Webhook Fix
SonarQube-il webhook add cheythu, illenkil Quality Gate-il wait cheythu nikkkum:
* *Name:* Jenkins
* *URL:* `http://<EC2-PRIVATE-IP>:8080/sonarqube-webhook/`

### 8. GitHub Webhook
GitHub Repo -> Settings -> Webhooks:
* *Payload URL:* `http://<EC2-PUBLIC-IP>:8080/github-webhook/`
* *Content type:* application/json
* *Event:* Just the push event

### 9. Tomcat Deploy Fix
First time ee error vannu:
> `cargo.remote.username and password are mandatory`

Fix: Jenkinsfile-il Deploy stage-il `credentialsId: 'TomcatServer'` add cheythu:
stage('Deploy WAR to Tomcat') {
    steps {
        deploy adapters: [tomcat9(
            credentialsId: 'TomcatServer',
            path: '',
            url: 'http://<EC2-IP>:8082/'
        )],
        contextPath: '/maven-web-app',
        war: '**/*.war'
    }
}
### 10. Docker Push Fix
First time ee error vannu:
> `unauthorized: incorrect username or password`

Fix: DockerHub-il puthiya Personal Access Token undakki, Jenkins credential-il password-nte sthanathu token paste cheythu.

## Errors I Fixed
Error | Fix
`Expected root element 'settings' but found 'servers'` | `<settings>` tag add cheythu
`cargo.remote.username and password mandatory` | `credentialsId: 'TomcatServer'` add cheythu
`Docker unauthorized` | DockerHub Access Token update cheythu
SFTP-il double click work aavilla | Terminal-il `cp` command use cheythu
Quality Gate stuck | SonarQube webhook add cheythu
## Verify Results

* *Jenkins:* All 9 stages green ✅
* *SonarQube:* Quality Gate - OK ✅
* *Nexus:* WAR + POM in maven-releases ✅
* *Tomcat:* http://<EC2-PUBLIC-IP>:8082/maven-web-app - HTTP 200, Welcome to SCOPE INDIA ✅
* *DockerHub:* `abhithamurali/mavenwebapp:latest` tag kaanum ✅

## How to Run
git clone https://github.com/abhithapmurali123/maven-web-app.git
cd maven-web-app
mvn clean package
## Security Notes

* Passwords / Tokens GitHub-il idittilla
* `settings.xml` GitHub-il commit cheythittilla
* Real EC2 IP README-il idanda
* Project kazhinju passwords maattanum

## Author

*Abhitha P Murali*
DevOps CI/CD Pipeline - SCOPE INDIA Project

**Ithu friendinte copy alla, ninte full journey aanu!**

**Ithu paste cheytho?**
