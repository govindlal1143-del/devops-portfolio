# 🚀 DevOps Engineer Portfolio
2
 
3
<div align="center">
4
5
![DevOps Banner](https://img.shields.io/badge/DevOps-Engineer-0A66C2?style=for-the-badge&logo=devdotto&logoColor=white)
6
![Workshop](https://img.shields.io/badge/Cloud_Train-DevOps_Workshop-00C4CC?style=for-the-badge)
7
![Status](https://img.shields.io/badge/Status-Actively_Learning-28a745?style=for-the-badge)
8
 
9
**Trained at [Cloud Train](https://www.thecloudtrain.com) | 7-Day Intensive DevOps Workshop**
10
 
11
*Bridging the gap between Development and Operations through automation, containerization, and continuous delivery.*
12
 
13
</div>
14
15
---
16
 
17
## 👨‍💻 About Me
18
 
19
I have completed an intensive **7-Day DevOps Workshop** by **Cloud Train**, where I gained hands-on experience with industry-standard DevOps tools and practices. This portfolio showcases everything I learned and built during the workshop.
20
 
21
---
22
 
23
## 🛠️ Tech Stack & Skills
24
 
25
<div align="center">
26
27
| Category | Tools |
28
|----------|-------|
29
| **Version Control** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white) |
30
| **CI/CD** | ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white) |
31
| **Containerization** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) |
32
| **Configuration Mgmt** | ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white) |
33
| **Orchestration** | ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white) |
34
| **Monitoring** | ![Nagios](https://img.shields.io/badge/Nagios-Monitoring-2C3E50?style=flat&logo=nagios&logoColor=white) |
35
 
36
</div>
37
38
---
39
 
40
## 📚 Workshop Curriculum — What I Learned
41
 
42
### 🔷 Day 1 — Introduction to DevOps
43
> **Concepts Covered:**
44
- Agile Model and the need for DevOps
45
- What is DevOps? DevOps culture & principles
46
- DevOps Lifecycle (Plan → Code → Build → Test → Release → Deploy → Operate → Monitor)
47
- Overview of popular DevOps tools
48
49
---
50
 
51
### 🔷 Day 2 — Version Control | GitHub
52
> **Concepts Covered:**
53
- What is Version Control? (Centralized vs Distributed)
54
- Introduction to Git & Git Lifecycle
55
- How Git works internally
56
- Common Git commands (`init`, `clone`, `add`, `commit`, `push`, `pull`)
57
- Working with Branches and Merging
58
59
> **🧪 Hands-On Practice:**
60
- Created a local Git repository
61
- Committed and pushed code to GitHub
62
- Worked with branches (`feature`, `main`) and performed merges
63
64
---
65
 
66
### 🔷 Day 3 — Continuous Integration | Jenkins
67
> **Concepts Covered:**
68
- Introduction to Continuous Integration (CI)
69
- What is Jenkins? Installing Jenkins
70
- Jenkins Master-Slave Architecture
71
- Jenkins integration with other DevOps tools
72
- Understanding CI/CD Pipelines
73
- Creating an end-to-end automated CI/CD Pipeline
74
75
> **🧪 Hands-On Practice:**
76
- Set up Jenkins on a server
77
- Created a Jenkins Pipeline job
78
- Configured an automated CI/CD pipeline that pulls code from GitHub and builds it
79
80
---
81
 
82
### 🔷 Day 4 — Containerization | Docker
83
> **Concepts Covered:**
84
- Introduction to Virtualization vs Containerization
85
- Docker ecosystem: Images, Containers, Volumes, Networks
86
- Docker Lifecycle
87
- Installing Docker & common Docker commands
88
- Creating a Docker Hub account
89
- Committing changes in a container
90
- Pushing images to Docker Hub
91
- Writing Dockerfiles
92
93
> **🧪 Hands-On Practice:**
94
- Built a custom Docker image using a `Dockerfile`
95
- Ran containers and committed changes
96
- Pushed a container image to Docker Hub
97
98
---
99
 
100
### 🔷 Day 5 — Configuration Management | Ansible
101
> **Concepts Covered:**
102
- What is Ansible? How Ansible works
103
- Ansible Architecture (Control Node, Managed Nodes, Inventory)
104
- Setting up Master-Slave configuration
105
- Ansible Playbooks (YAML-based automation)
106
- Ansible Roles
107
- Applying configuration using Ansible
108
109
> **🧪 Hands-On Practice:**
110
- Configured an Ansible control node with managed nodes
111
- Wrote and executed Ansible Playbooks to automate server configuration
112
- Used Ansible Roles to manage reusable configurations
113
114
---
115
 
116
### 🔷 Day 6 — Container Orchestration | Kubernetes
117
> **Concepts Covered:**
118
- Introduction to Kubernetes (K8s)
119
- Kubernetes Architecture (Master Node, Worker Node, etcd, API Server, Kubelet)
120
- Kubernetes Installation (Minikube / Kubeadm)
121
- Creating Deployments using YAML files
122
- Services in Kubernetes (ClusterIP, NodePort, LoadBalancer)
123
- Ingress in Kubernetes
124
125
> **🧪 Hands-On Practice:**
126
- Deployed containerized applications on a Kubernetes cluster
127
- Wrote Kubernetes YAML manifests for Deployments and Services
128
- Configured Ingress for routing traffic
129
130
---
131
 
132
### 🔷 Day 7 — Continuous Monitoring | Nagios
133
> **Concepts Covered:**
134
- What is Continuous Monitoring? Why it matters
135
- Introduction to Nagios & Nagios Architecture
136
- Monitoring services using Nagios
137
- Nagios Plugins — what they are and how to use them
138
- Monitoring system information (CPU, memory, disk) with Nagios Plugins
139
140
> **🧪 Hands-On Practice:**
141
- Set up Nagios monitoring server
142
- Configured Nagios to monitor host and services
143
- Used Nagios Plugins to track system health metrics
144
145
---
146
 
147
## 🗂️ Repository Structure
148
 
149
```
150
devops-portfolio/
151
│
152
├── 01-git-github/
153
│   ├── git-commands.md          # Commonly used Git commands
154
│   └── branching-strategy.md   # Git branching workflow
155
│
156
├── 02-jenkins-cicd/
157
│   ├── Jenkinsfile              # Sample CI/CD Pipeline
158
│   └── jenkins-setup.md        # Jenkins setup guide
159
│
160
├── 03-docker/
161
│   ├── Dockerfile               # Sample Dockerfile
162
│   ├── docker-commands.md       # Docker commands reference
163
│   └── docker-compose.yml       # Sample Docker Compose file
164
│
165
├── 04-ansible/
166
│   ├── inventory                # Ansible inventory file
167
│   ├── playbook.yml             # Sample Ansible Playbook
168
│   └── roles/                   # Ansible Roles directory
169
│
170
├── 05-kubernetes/
171
│   ├── deployment.yaml          # K8s Deployment manifest
172
│   ├── service.yaml             # K8s Service manifest
173
│   └── ingress.yaml             # K8s Ingress manifest
174
│
175
├── 06-nagios/
176
│   ├── nagios-setup.md         # Nagios installation guide
177
│   └── monitoring-config/       # Nagios config files
178
│
179
└── README.md                    # This file
180
```
181
 
182
---
183
 
184
## 🏆 Key Projects
185
 
186
### 1. 🔁 End-to-End CI/CD Pipeline
187
> **Tools Used:** Git + Jenkins + Docker + Kubernetes
188
- Code pushed to GitHub → Jenkins triggers build → Docker image created → Deployed on Kubernetes
189
190
### 2. 📦 Dockerized Web Application
191
> **Tools Used:** Docker, Dockerfile, Docker Hub
192
- Built a web application container, pushed to Docker Hub
193
194
### 3. ⚙️ Automated Server Configuration with Ansible
195
> **Tools Used:** Ansible, Playbooks, Roles
196
- Automated installation and configuration of web servers across multiple nodes
197
198
### 4. 📊 Infrastructure Monitoring with Nagios
199
> **Tools Used:** Nagios, Nagios Plugins
200
- Set up monitoring for CPU, memory, and disk usage across servers
201
202
---
203
 
204
## 📈 DevOps Lifecycle — How It All Connects
205
 
206
```
207
Plan → Code (Git/GitHub) → Build (Jenkins) → Test (Jenkins) 
208
  → Package (Docker) → Deploy (Kubernetes) → Monitor (Nagios)
209
       ↑                                              |
210
       └──────────── Feedback Loop ──────────────────┘
211
```
212
 
213
---
214
 
215
## 📜 Workshop Certificate
216
 
217
- **Workshop:** Cloud Train — DevOps Workshop (7 Days)
218
- **Platform:** [www.thecloudtrain.com](https://www.thecloudtrain.com)
219
- **Topics Covered:** DevOps, Git/GitHub, Jenkins, Docker, Ansible, Kubernetes, Nagios
220
221
---
222
 
223
## 📬 Connect With Me
224
 
225
<div align="center">
226
227
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com)
228
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com)
229
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your@email.com)
230
 
231
</div>
232
233
---
234
 
235
<div align="center">
236
237
⭐ **If you found this helpful, please star this repository!** ⭐
238
 
239
*Built with ❤️ after completing the Cloud Train DevOps Workshop*
240
 
241
</div>
