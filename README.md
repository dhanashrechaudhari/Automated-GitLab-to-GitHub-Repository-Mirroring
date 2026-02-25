# 🚀 DevOps Project: Automated GitLab to GitHub Repository Mirroring

---

## 📌 Introduction

Designed and implemented an automated repository mirroring solution to synchronize source code from GitLab to GitHub in real time.

---

## 📋 Prerequisites

Before implementing GitLab → GitHub repository mirroring, ensure the following requirements are met:

### 👤 Accounts & Access

- Active account on GitLab  
- Active account on GitHub  
- Maintainer/Owner access to the GitLab repository  

---

### 🛠 Tools Required

- Git installed on your system  

```bash
git --version
```
- Basic understanding of:
    - Git commands (clone, push, remote)
    - Branching & version control concepts

## Implementation Steps

### Step 1: Create Repository (Project) in GitLab.

1. Create Project in GitLab
![](img/1.png)

2. Create Blank Project
![](img/2.png)

    ![](img/3.png)

    ![](img/4.png)

### Step 2: Create Repository in Github.
![](img/5.png)

![](img/6.png)

### Step 3: Configure Push Mirror in GitLab
1. Go to Setting and select repository
![](img/7.png)

2. Mirror the Repository
![](img/8.png)

3. Copy https github URL and Paste in Gitlab
![](img/9.png)

    ![](img/10.png)

4. Enter Username of Github
![](img/11.png)

5. Go to Github and Generate Token for password
![](img/12.png)

    ![](img/13.png)

    ![](img/14.png)

    ![](img/15.png)

### Step 4: Clone the Code of GitLab Repository
![](img/16.png)

### Step 5: Create file index.html
1. Add content in index.html
![](img/17.png)    

2. Push the file using source control
![](img/18.png)

    ![](img/19.png)

### Step 6: Index.html reflected in Github
![](img/20.png)

# Summary
This project demonstrates how to automate repository synchronization from GitLab to GitHub using Push
Mirroring. The GitLab repository acts as the primary source of truth, and every code push is automatically
mirrored to GitHub in real time.

By implementing secure token-based authentication and automated synchronization, this project ensures
repository redundancy, migration readiness, and improved disaster recovery capability aligning with realworld DevOps best practices.
