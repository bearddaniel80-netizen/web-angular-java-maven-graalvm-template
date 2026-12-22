# web-angular-java-maven-graalvm-template

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Angular 22](https://img.shields.io/badge/Angular-22-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![Material UI](https://img.shields.io/badge/Material%20UI-007FFF?style=for-the-badge&logo=mui&logoColor=white)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JDK 21](https://img.shields.io/badge/JDK-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![GraalVM](https://img.shields.io/badge/GraalVM-F29111?style=for-the-badge&logo=oracle&logoColor=white)
![Spring Boot 3.5.7](https://img.shields.io/badge/Spring%20Boot-3.5.7-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)

## Description
A secured api/frontend for the AQL.

---

## Screenshots

![Home page](https://bearddaniel80-netizen.github.io/web-assets-lib/template/angular_template_readme.png)

---

## Dependencies

- [Ansible Library](https://github.com/bearddaniel80-netizen/ansible-playbooks-lib.git)
- [Angular Component Library](https://github.com/bearddaniel80-netizen/typescript-angular-lib.git)
- [Web Assets Library](https://github.com/bearddaniel80-netizen/web-assets-lib.git)
- [Web Java Library](https://github.com/bearddaniel80-netizen/web-java-lib.git)
- [Web Template](https://github.com/bearddaniel80-netizen/web-template.git)

---

## To run

### Start services

Compatiable with `bash`, `powershell`, or `zsh`.

```bash
bash ./install.sh -prod
```

```text
./install.ps1 -prod
```

```zsh
zsh ./install.sh -prod
```

### Stop services

```bash
bash ./install.sh -t
```

```text
./install.ps1 -t
```

```zsh
zsh ./install.sh -t
```

### View frontend
[localhost](https://localhost)

### Health check
```bash
curl -ikL localhost/health
```

### Call API
```bash
curl -ikL localhost/api/data
```
---

## Toolbox

<div style="background: #6666; text-color: #0000">
<h2 style="text-align:center;">Docker / Kubernetes</h2>
<table style="width: 100%">
<tr>
<td><a href="toolbox/swarm/README.md">Docker Compose Swarm</a></td>
<td><a href="toolbox/kubernetes/README.md">Kubernetes</a></td>
<td><a href="toolbox/podman/README.md">Podman</a></td>
<td><a href="#">Production Run</a></td>
</tr>
</table>
</div>

<div style="background: #6666; text-color: #0000">
<h2 style="text-align:center;">Text Editors</h2>
<table style="width: 100%">
<tr>
<td><a href="toolbox/helix/README.md">Helix</a></td>
<td><a href="toolbox/sublime/README.md">Sublime Text</a></td>
<td><a href="toolbox/vim/README.md">Vim</a></td>
<td><a href="toolbox/vscode/README.md">VSCode</a></td>
</tr>
</table>
</div>

<div style="background: #6666; text-color: #0000">
<h2 style="text-align:center;">IDE</h2>
<table style="width: 100%">
<tr>
<td><a href="toolbox/eclipse/README.md">Eclipse</a></td>
<td><a href="toolbox/net-beans/README.md">NetBeans</a></td>
</tr>
</table>
</div>

<div style="background: #6666; text-color: #0000">
<h2 style="text-align:center;">Documentation</h2>
<table style="width: 100%">
<tr>
<td><a href="toolbox/javadocs/README.md">Javadocs</a></td>
</tr>
</table>
</div>

<div style="background: #6666; text-color: #0000">
<h2 style="text-align:center;">Security Scan</h2>
<table style="width: 100%">
<tr>
<td><a href="toolbox/trivy/README.md">Trivy</a></td>
</tr>
</table>
</div>

<div style="background: #6666; text-color: #0000">
<h2 style="text-align:center;">Test</h2>
<table style="width: 100%;">
<tr>
<td><a href="toolbox/jaeger/README.md">Jaeger</a></td>
<td><a href="toolbox/playwright/README.md">Playwright</a></td>
<td><a href="toolbox/postman/README.md">Postman</a></td>
<td><a href="toolbox/prometheus/README.md">Prometheus</a></td>
<td>
<p><i>This only works on Linux or Windows</i></p>
  <a href="toolbox/selenium/README.md">Selenium</a>
</td>
</tr>
<td colspan=5 style="text-align: center;"><a href="toolbox/sonar/README.md">SonartQube</a></td>
</tr>
<tr>
</table>
</div>

<div style="background: #6666; text-color: #0000">
<h2 style="text-align:center;">Log Analysis</h2>
<table style="width: 100%">
<tr>
<td><a href="toolbox/elk/README.md">ELK Stack</a></td>
<td><a href="toolbox/loki/README.md">Loki</a></td>
<td><a href="toolbox/splunk/README.md">Splunk</a></td>
</tr>
</table>
</div>

<div style="background: #6666; text-color: #0000">
<h2 style="text-align:center;">Virtual Test Machines</h2>
<p><i>These only work on Linux or Windows emmulating Linux</i></p>
<table style="width: 100%;">
<tr>
<td><a href="toolbox/macos/README.md">Mac Desktop</a></td>
<td><a href="toolbox/ubuntu/README.md">Ubuntu Desktop</a></td>
<td><a href="toolbox/ubuntu-server/README.md">Ubuntu Server</a></td>
<td><a href="toolbox/windows/README.md">Windows Desktop</a></td>
<td><a href="toolbox/windows-server/README.md">Windows Server</a></td>
</tr>
</table>
</div>


To view all availble options

```bash
bash ./install.sh -h
```

```text
./install.ps1 -h
```

```zsh
zsh ./install.sh -h
```

---

## Services

### Caddy
Reverse proxy with additional rate limit plugin. Manages self-signed ssl certificates.

### FastAPI
A Java Spring REST api only gateway protected by docker secrets file. 

### Frontend
A Java / Angular simple page that displays api data.

### BFF
A Java Spring BFF (backend for frontend) gateway protected by docker secrets file.

---

## Creating docker secrets
```bash
openssl rand -hex 32
```

---

## How docker secrets are shared
```text
             Docker secret
                  │
          ┌───────┴────────┐
          ▼                ▼
       Node.js           FastAPI
          │                │
          └── same key ────┘
```

---
## Network Flow

```text
                  PUBLIC
        ┌───────────┼───────────┐
        │           │           │
      Caddy      frontend     MinIO
        │                       │
        │                       │
        └───────────────────────┘

                  BACKEND
        ┌───────────┼───────────┐
        │           │           │
       Node      FastAPI       MinIO
```
---

## System Flow

```mermaid
flowchart TB
    %% Application Architecture
    node_0["Browser"]
    node_1["Frontend"]
    node_0 --> node_1
    node_2["Caddy"]
    node_1 --> node_2
    node_3["Node"]
    node_2 --> node_3
    node_4["FastAPI"]
    node_3 --> node_4
```