## DevOps
**Description:** This section focuses on the tools and practices that power modern DevOps workflows. You will learn how to containerize applications, automate deployments, provision infrastructure as code, configure servers, and orchestrate containers. Every week ends with a hands-on lab, and the lab should be done before moving to the next week.

---

# 🔴 Advanced Track (DevOps)

## Docker (Weeks 1–2)

**Primary (Arabic):** 
- [Docker and Kubernetes | العلبة دي فيها سوعبان](https://www.youtube.com/watch?v=PrusdhS2lmo) *(Big Data بالعربي)*


### Week 1: Docker, Part 1
* **Checkpoint:** Watch `00:00:00 – 04:22:22` (~4h 22m) of the primary video
  - *Container architecture, Docker Engine, images, containers, networking, and storage/volumes.*
  - [ ] [`00:00:00` Intro](https://www.youtube.com/watch?v=PrusdhS2lmo)
  - [ ] [`00:00:30` Introduction to Containers](https://www.youtube.com/watch?v=PrusdhS2lmo&t=30s)
  - [ ] [`00:19:49` Container Architecture](https://www.youtube.com/watch?v=PrusdhS2lmo&t=1189s)
  - [ ] [`00:50:14` Introduction to Docker](https://www.youtube.com/watch?v=PrusdhS2lmo&t=3014s)
  - [ ] [`01:07:38` Installing Docker](https://www.youtube.com/watch?v=PrusdhS2lmo&t=4058s)
  - [ ] [`01:27:17` Container = Application](https://www.youtube.com/watch?v=PrusdhS2lmo&t=5237s)
  - [ ] [`01:43:21` Docker Engine Architecture](https://www.youtube.com/watch?v=PrusdhS2lmo&t=6201s)
  - [ ] [`01:51:17` Images - Deep Dive](https://www.youtube.com/watch?v=PrusdhS2lmo&t=6677s)
  - [ ] [`02:37:17` Docker in VSCode](https://www.youtube.com/watch?v=PrusdhS2lmo&t=9437s)
  - [ ] [`02:48:28` Containers - Deep Dive](https://www.youtube.com/watch?v=PrusdhS2lmo&t=10108s)
  - [ ] [`03:03:40` Network](https://www.youtube.com/watch?v=PrusdhS2lmo&t=11020s)
  - [ ] [`03:47:31` Storage](https://www.youtube.com/watch?v=PrusdhS2lmo&t=13651s)

**Practice (Mandatory)**
- [ ] [Docker Lab 1 (Docker Part 1)](../04-Hands-On/03-Advanced/docker/lab-1.md)

**Secondary (English):**
- [Complete Docker Course - From BEGINNER to PRO!](https://www.youtube.com/watch?v=RqTEHSBrYFw) *(DevOps Directive)*
---

### Week 2: Docker, Part 2
* **Checkpoint:** Watch `04:22:22 – 07:04:52` (~2h 42m) of the primary video
  - *Containerizing a real app, the Dockerfile deep dive, image registries (push/pull), and Docker Compose.*
  - [ ] [`04:22:22` Containerizing an Application](https://www.youtube.com/watch?v=PrusdhS2lmo&t=15742s)
  - [ ] [`04:55:23` Dockerfile - Deep Dive](https://www.youtube.com/watch?v=PrusdhS2lmo&t=17723s)
  - [ ] [`06:05:38` Image Registries](https://www.youtube.com/watch?v=PrusdhS2lmo&t=21938s)
  - [ ] [`06:16:10` Docker Compose](https://www.youtube.com/watch?v=PrusdhS2lmo&t=22570s&pp=0gcJCWMAwfN6Pr3D)

> ⚠️ **Skip `07:04:52 – 08:36:37` (~1.5 hours):** [Docker Swarm (`07:04:52`)](https://www.youtube.com/watch?v=PrusdhS2lmo&t=25492s), [Docker Stack (`08:04:17`)](https://www.youtube.com/watch?v=PrusdhS2lmo&t=29057s) and [Portainer (`08:27:15`)](https://www.youtube.com/watch?v=PrusdhS2lmo&t=30435s&pp=0gcJCWMAwfN6Pr3D). Kubernetes has become the standard for orchestration in cloud and DevOps roles, and Swarm is rarely used. Spend that time on Lab 2 instead.
>
> The Kubernetes intro starts at [`08:36:37`](https://www.youtube.com/watch?v=PrusdhS2lmo&t=30997s) in this same video. Stop at `07:04:52`: Kubernetes is covered by its own course in Weeks 6–7.

**Practice (Mandatory)**
- [ ] [Docker Lab 2 (Docker Part 2)](../04-Hands-On/03-Advanced/docker/lab-2.md)

**Secondary (English):** 
- [Complete Docker Course - From BEGINNER to PRO!](https://www.youtube.com/watch?v=RqTEHSBrYFw) *(DevOps Directive)*
---

## GitHub Actions (Week 3)

**Primary (English):** 
- [Complete GitHub Actions Course - From BEGINNER to PRO](https://www.youtube.com/watch?v=Xwpi0ITkL3U) *(DevOps Directive)*

### Week 3: CI/CD with GitHub Actions
* **Checkpoint:** Watch the primary course
  - [ ] [Complete GitHub Actions Course - From BEGINNER to PRO](https://www.youtube.com/watch?v=Xwpi0ITkL3U) *(DevOps Directive)*
    - *A full course taking you from beginner to pro with GitHub Actions workflows.*

**Practice (Mandatory)**
- [ ] [GitHub Actions Lab 3](../04-Hands-On/03-Advanced/github-actions/lab-3.md)

**Secondary (Arabic):** 
- [GitHub Actions](https://www.youtube.com/watch?v=7gJFHjXscr8) *(Ahmed Elfakharany)*
---

## Terraform (Week 4)

**Primary (English):**
- [Complete Terraform Course - From BEGINNER to PRO!](https://www.youtube.com/watch?v=7xngnjfIlK4) *(DevOps Directive)*

### Week 4: Infrastructure as Code with Terraform
* **Checkpoint:** Watch the primary course
  - [ ] [Complete Terraform Course - From BEGINNER to PRO!](https://www.youtube.com/watch?v=7xngnjfIlK4) *(DevOps Directive)*
    - *A full course taking you from beginner to pro with Terraform.*

**Practice (Mandatory)**
- [ ] [Terraform Lab 4](../04-Hands-On/03-Advanced/terraform/lab-4.md)

**Secondary (Arabic):** 
- [Terraform Arabic](https://www.youtube.com/watch?v=Op5jZTQaUgo) *(CloudKode)*
---

## Ansible (Week 5)

*Primary:*
- [Ansible Administration Course](https://www.youtube.com/playlist?list=PLOeEp3fYj7rojjhsYYgtM_iOOaPnigrmT)

### Week 5: Configuration Management with Ansible
- *Checkpoint:* Watch the primary playlist in three core blocks (AAC = Ansible Administration Course)
  - Infrastructure as Code & configuration management.

  - *1. Core Fundamentals (~2.5 hours)*
    - [ ] *1.* [AAC - INTRO](https://www.youtube.com/watch?v=dNJg3GrWDLg) & [AAC - Environment setup](https://www.youtube.com/watch?v=FoPnbzBqeDw)
      - 📝 On a modern Linux machine, use Python 3 and pip install ansible.
    - [ ] *2.* [AAC - AdHoc commands](https://www.youtube.com/watch?v=C_afmB_oDVs) (20:47): useful for quick one-liners across cloud servers
    - [ ] *3.* [AAC - Playbooks](https://www.youtube.com/watch?v=6KMTg_QzVxA), [AAC - Playbooks organize](https://www.youtube.com/watch?v=zbKYiF8EEeQ), & [AAC - Playbooks import](https://www.youtube.com/watch?v=T0mOPiGq83Y) (~33m total)
    - [ ] *4.* [AAC - Handlers (1)](https://www.youtube.com/watch?v=lSpCTfZLM34), [AAC - Handlers (2)](https://www.youtube.com/watch?v=v1VvyKgSk4E), [AAC - Handlers (3)](https://www.youtube.com/watch?v=T2nZJNXkD48) (~30m total)
    - [ ] *5.* [AAC - Roles structure (1)](https://www.youtube.com/watch?v=alkP53Y5wf4), [AAC - Roles structure (2)](https://www.youtube.com/watch?v=CtMhvxSFe5g), [AAC - Roles structure (3)](https://www.youtube.com/watch?v=xr5qU6JLSJk) (~43m total): teaches a proper project directory structure
    - [ ] *6.* [AAC - Ansible Galaxy](https://www.youtube.com/watch?v=d6EeuOndHHw) (13:59): shows how engineers reuse community roles instead of writing everything from scratch

  - *2. Logic, Variables & Secrets (~2 hours)*
    - [ ] *7.* [AAC - Vars (1)](https://www.youtube.com/watch?v=vwY2_Xs5fco), [AAC - Vars (2)](https://www.youtube.com/watch?v=jDC3zL3wW8s), [AAC - Vars (3)](https://www.youtube.com/watch?v=7iBbvlChxW0) (~22m total)
    - [ ] *8.* [AAC - Loops (1)](https://www.youtube.com/watch?v=2wZEOlGiCqk), [AAC - Loops (2)](https://www.youtube.com/watch?v=OzGVya9G7b0) (~14m total)
      - 📝 loop: is the modern equivalent of with_items:.
    - [ ] *9.* [AAC - Facts](https://www.youtube.com/watch?v=G65XbEW1Wnw) (11:07)
    - [ ] *10.* [AAC - Conditionals (1)](https://www.youtube.com/watch?v=tTOvV-hlRaU), [AAC - Conditionals (2)](https://www.youtube.com/watch?v=zXBcwbrhVJ8), [AAC - Conditionals (3)](https://www.youtube.com/watch?v=GZmPLmHZS6A), [AAC - Conditionals (4)](https://www.youtube.com/watch?v=5sckstWdlQE) (~50m total)
    - [ ] *11.* [AAC - Debug module](https://www.youtube.com/watch?v=m9HwwsAltus) & [AAC - Register](https://www.youtube.com/watch?v=mFttNdfbBZ0) (~19m total)
    - [ ] *12.* [AAC - Blocks](https://www.youtube.com/watch?v=VTI05wuMocM) (21:43): error handling (block / rescue / always) in production deployments
    - [ ] *13.* [AAC - Ansible Privilege Escalation](https://www.youtube.com/watch?v=kXguGBP1ouY) & [AAC - Ansible Vault](https://www.youtube.com/watch?v=GoItUZMse6k) (~26m total)

  - *3. Built-In Capstone Lab (~1.5 hours)*
    - Walks you through deploying a real Nginx + Flask + MariaDB stack with Ansible. Use it as a reference for Lab 5.
    - [ ] *14.* [AAC - 1st lab. Overview](https://www.youtube.com/watch?v=xjiyd3UqV5U)
    - [ ] *15.* [AAC - 1st lab. "Galera-MariaDB" standard deployment](https://www.youtube.com/watch?v=eUzYaBBeAvo)
    - [ ] *16.* [AAC - 1st lab. "Nginx-Flask" standard deployment](https://www.youtube.com/watch?v=MwVDZA2mLas)
    - [ ] *17.* [AAC - 1st lab. "WebApp" standard deployment](https://www.youtube.com/watch?v=zPwAIibXHdY)
    - [ ] *18.* [AAC - 1st Lab DBCluster-R1 Ansible Deployment](https://www.youtube.com/watch?v=Qu_nClIOolw)
    - [ ] *19.* [AAC - 1st Lab DBCluster-R2 Ansible Deployment](https://www.youtube.com/watch?v=SvEOlTpZL1c)
    - [ ] *20.* [AAC - 1st Lab DBCluster-R2 Ansible Deployment "Cont."](https://www.youtube.com/watch?v=BAm2sx_fPDY)
    - [ ] *21.* [AAC - 1st Lab WebHost-R1 "Nginx"](https://www.youtube.com/watch?v=JW8aznUp7cA)
    - [ ] *22.* [AAC - 1st Lab WebHost-R2 "Flask"](https://www.youtube.com/watch?v=Rg4FcPxoSmc)
    - [ ] *23.* [AAC - 1st Lab App.](https://www.youtube.com/watch?v=4_VrbjH4TcY)

  - *4. Optional Deep-Dive & Advanced Topics (Extra Reference)*
    - YAML internals, Ansible Tower/AWX, configuration tuning, execution strategies, and async jobs.
    - [ ] [AAC - YAML story (1)](https://www.youtube.com/watch?v=iwLzfcX2Hjo) · [(2)](https://www.youtube.com/watch?v=fTh-uAsllPY) · [(3)](https://www.youtube.com/watch?v=glwT2n0KDzM)
    - [ ] [AAC - Ansible Configuration (1)](https://www.youtube.com/watch?v=c5S-fXpVJNY) · [(2)](https://www.youtube.com/watch?v=ZorUoSFo4f4) · [(3)](https://www.youtube.com/watch?v=t01NR44aJo0)
    - [ ] [AAC - Ansible Story (1)](https://www.youtube.com/watch?v=nFHfUtYn-lc) · [(2)](https://www.youtube.com/watch?v=i4L53eYyj-I) · [(3)](https://www.youtube.com/watch?v=gR7nbGRbRK0) · [(4)](https://www.youtube.com/watch?v=z_yNSCYindg)
    - [ ] [AAC - Ansible Forks and Serial](https://www.youtube.com/watch?v=Zip5wA3g9gY) · [Forks](https://www.youtube.com/watch?v=XDrMwFWNz0c) · [Serial](https://www.youtube.com/watch?v=w3Wq7v5EBF8) · [Forks vs Serial](https://www.youtube.com/watch?v=eTrmL6R_znk)
    - [ ] [AAC - Ansible Strategy (1/2)](https://www.youtube.com/watch?v=Xbm_sYmHO7s) · [Lab (1/2)](https://www.youtube.com/watch?v=jBPbKYq9uk4) · [Lab (2/2)](https://www.youtube.com/watch?v=D0JOaYBVlqY) · [Strategy (2/2)](https://www.youtube.com/watch?v=RX0mHKFTjt0)
    - [ ] [AAC - Ansible Help "Docs" & Plugins](https://www.youtube.com/watch?v=KxRGMtUWJfQ) · [Async (1/2)](https://www.youtube.com/watch?v=7OsT3tsPtbY) · [Async (2/2)](https://www.youtube.com/watch?v=W3GdYmh3kcQ)
    - [ ] Ansible Tower Series: [Prepare](https://www.youtube.com/watch?v=dYE2NT3X8s0) · [Activate](https://www.youtube.com/watch?v=XHttd-vOk4s) · [Automation Hub](https://www.youtube.com/watch?v=Y5ptGpTBo0M) · [Creds](https://www.youtube.com/watch?v=qGtoXd4SiM8) · [Inventories](https://www.youtube.com/watch?v=nlew14SLPQk) · [Run Commands](https://www.youtube.com/watch?v=Q8ZMAwvoiXM) · [Jobs](https://www.youtube.com/watch?v=NBEqtq3mp4g)

*Practice (Mandatory)*
- [ ] [Ansible Lab 5](../04-Hands-On/03-Advanced/ansible/lab-5.md)

*Secondary:*
- [Linux Automation with Ansible course](https://www.youtube.com/playlist?list=PLvbyo73L4vfthKUsf0guv2uxrAy255Ht-) (Alaa Mohammed)
---

## Kubernetes (Weeks 6–7)

*Primary (Arabic):* [Kubernetes Playlist](https://www.youtube.com/playlist?list=PLX1bW_GeBRhDCHijCrMO5F-oHg52rRBpl) (Codographia)

> 💡 *Minikube Setup:* Install Minikube locally on your own Linux, Windows or Mac machine (use the two install videos in Week 6) instead of paying for an EC2 instance, so you don't spend AWS Free Tier hours just to practice Kubernetes basics.

### Week 6: Kubernetes, Part 1
* *Checkpoint:* Watch videos 1–22 of the primary playlist (foundations, Pods, Deployments, Services, deployment strategies, multi-container Pods)
  - Architecture and core concepts, local cluster setup, kubectl, Pods, Labels, Deployments, YAML manifests, Services, rolling updates, and multi-container Pods.
  - [ ] *1.* [Monolithic vs SOA vs Microservices](https://www.youtube.com/watch?v=jTggu1HiKyY)
  - [ ] *2.* [قبل أن تبدأ في تعلم Kubernetes](https://www.youtube.com/watch?v=T74Gi450T00)
  - [ ] *3.* [يعني ايه Kubernetes](https://www.youtube.com/watch?v=CGPwajg8O48)
  - [ ] *4.* [Kubernetes Architecture](https://www.youtube.com/watch?v=SKaif2D8qWM)
  - [ ] *5.* [شرح مفاهيم Kubernetes](https://www.youtube.com/watch?v=4ESSl0yRRjo)
  - [ ] *6.* [Installing Minikube on Ubuntu](https://www.youtube.com/watch?v=hdTRyR64YmM)
  - [ ] *7.* [Installing minikube](https://www.youtube.com/watch?v=qm1QFewkr-w)
  - [ ] *8.* [Basic kubectl Commands](https://www.youtube.com/watch?v=YnsMp91VdHc)
  - [ ] *9.* [Pods in Kubernetes](https://www.youtube.com/watch?v=6M3S2OZRcis)
  - [ ] *10.* [Labels and Selectors in Kubernetes](https://www.youtube.com/watch?v=tmuGFNsqiM0)
  - [ ] *11.* [Deployments in Kubernetes](https://www.youtube.com/watch?v=wpT_xJLUzNE)
  - [ ] *12.* [Deployment Manifest File in YAML](https://www.youtube.com/watch?v=67NBcyHzh68)
  - [ ] *13.* [Imperative and Declarative Configuration in Kubernetes](https://www.youtube.com/watch?v=er2eQ07HEyE)
  - [ ] *14.* [Services in Kubernetes](https://www.youtube.com/watch?v=ymP8y_X5KV0)
  - [ ] *15.* [Apache and Nginx Services in Kubernetes](https://www.youtube.com/watch?v=Km7XBbcycXM)
  - [ ] *16.* [Deploying Node.js Application in Kubernetes](https://www.youtube.com/watch?v=kTQ66kImZzw)
  - *17.* [Docker - Docker Compose - Docker Swarm - Kubernetes إيه الفرق بين؟ (Optional)](https://www.youtube.com/watch?v=p771z2urQqg)
  - [ ] *18.* [Deployment Strategies in Kubernetes](https://www.youtube.com/watch?v=vI7TbD64QkY)
  - [ ] *19.* [Rolling Update Deployment in Kubernetes](https://www.youtube.com/watch?v=5M5U82yEEjg)
  - [ ] *20.* [Recreate Deployment Strategy in Kubernetes](https://www.youtube.com/watch?v=XB8i6ouPl_M)
  - [ ] *21.* [Multi-Container Pods and Containers Communication in Kubernetes](https://www.youtube.com/watch?v=Ya52On-ZyEQ)
  - [ ] *22.* [Deploy Multi-Container Pod in Kubernetes](https://www.youtube.com/watch?v=EJ4Srr-2rI0)

*Practice (Mandatory)*
- [ ] [Kubernetes Lab 1 (Kubernetes Part 1)](../04-Hands-On/03-Advanced/Kubernetes/lab-1.md)

*Secondary (English):*
- [Kubernetes - DevOps Directive](https://youtu.be/2T86xAtR6Fo?si=2JZUdjK2xE2ZdE8C)

*Secondary (Arabic):*
- [Kubernetes - DolfinED](https://www.youtube.com/watch?v=-LF0O8T5sOI)

---

### Week 7: Kubernetes, Part 2
* *Checkpoint:* Watch videos 23–39 of the primary playlist (Ingress, storage, ConfigMaps, Secrets)
  - Routing traffic with Ingress, persistent storage with PV/PVC, and managing configuration and secrets.
  - [ ] *23.* [What is Ingress in Kubernetes?](https://www.youtube.com/watch?v=T0hHkAte1dU)
  - [ ] *24.* [Applying Ingress in Kubernetes](https://www.youtube.com/watch?v=ovTk1Uz7wNs)
  - [ ] *25.* [Ingress Types, Ingress Rules and Ingress Path Types](https://www.youtube.com/watch?v=F0HReBwkKE8)
  - [ ] *26.* [Deploy Fanout Ingress in Kubernetes (3 Apps Inside Cluster)](https://www.youtube.com/watch?v=INIKq9EJBEI)
  - [ ] *27.* [Deploy Named Based Virtual Hosting Ingress](https://www.youtube.com/watch?v=gAW5SeVbTPQ)
  - [ ] *28.* [Resetting Minikube Cluster](https://www.youtube.com/watch?v=YwwbGeqM2s0)
  - [ ] *29.* [Kubernetes Storage Architecture](https://www.youtube.com/watch?v=sA6s9l9wDxM)
  - *30.* [Kubernetes Certifications CKA CKAD CKS (optional)](https://www.youtube.com/watch?v=CIZUCrsGlUM)
  - [ ] *31.* [Configure Pod to Use Volume for Storage](https://www.youtube.com/watch?v=YKNbTzZFEPs)
  - [ ] *32.* [Configuring Persistent Volumes in Kubernetes](https://www.youtube.com/watch?v=vowRQ_UWJrE)
  - [ ] *33.* [Configuring Persistent Volumes Claims in Kubernetes](https://www.youtube.com/watch?v=td-vxTsauEY)
  - [ ] *34.* [Nginx Pod Configuration For Persistent Volume Claims](https://www.youtube.com/watch?v=2GaHp492OSI)
  - [ ] *35.* [ConfigMaps in Kubernetes](https://www.youtube.com/watch?v=_z40tH6LHIs)
  - [ ] *36.* [ConfigMaps in Kubernetes (Configuring Redis)](https://www.youtube.com/watch?v=MlT8aUQUqGU)
  - [ ] *37.* [Secrets in Kubernetes](https://www.youtube.com/watch?v=VVm7xpVqeYk)
  - [ ] *38.* [Applying Secrets in Kubernetes](https://www.youtube.com/watch?v=-_W5tG7s7oA)
  - [ ] *39.* [Managing Secrets using Configuration File in Kubernetes](https://www.youtube.com/watch?v=eEULE7hX9O4)

*Practice (Mandatory)*
- [ ] [Kubernetes Lab 2 (Kubernetes Part 2)](../04-Hands-On/03-Advanced/Kubernetes/lab-2.md)

*Secondary (English):*
- [Kubernetes - DevOps Directive](https://youtu.be/2T86xAtR6Fo?si=2JZUdjK2xE2ZdE8C)

*Secondary (Arabic):*
- [Kubernetes - DolfinED](https://www.youtube.com/watch?v=-LF0O8T5sOI)
---

#### DevOps Udemy Courses (Paid)
- [Imran Teli - Decoding DevOps](https://www.udemy.com/course/decodingdevops/?couponCode=26BBPAA2MX)

> ⚠️ **Mandatory Rule:** Delete or destroy any cloud resources you create (for example `terraform destroy`, or terminating EC2 instances) immediately after capturing your task proof to avoid unexpected AWS charges.

---

⬅️ [Back to Roadmap](../README.md)