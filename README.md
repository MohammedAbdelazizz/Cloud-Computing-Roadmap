# ☁️ Cloud Computing Roadmap

A free, step-by-step learning path that takes you from **zero** to **cloud and DevOps engineer**: networking, Linux, Bash and Git, then AWS, then Docker, CI/CD, Terraform, Ansible and Kubernetes.

Every week gives you curated videos and courses, exact checkpoints, and a hands-on lab, so you always know what to watch, what to build, and what to do next.

---

## 🗺️ Roadmap at a Glance

| Level | Track | Duration | What you learn |
|-------|-------|----------|----------------|
| 🟢&nbsp;**Beginner** | [Basics](./01-Beginner/basics.md) | 6 weeks | Networking, Linux (RHEL), Bash scripting, Git & GitHub, Tech Fundamentals recap |
| 🟡&nbsp;**Intermediate** | [AWS Cloud Practitioner (CLF-C02)](./02-Intermediate/aws-cloud-practitioner.md) | 4 weeks | Cloud concepts, core AWS services, security, billing |
| 🟠&nbsp;**Intermediate** | [AWS Solutions Architect Associate (SAA-C03)](./02-Intermediate/aws-solutions-architect-associate.md) | 10 weeks | Designing secure, scalable, resilient and cost-effective architectures |
| 🔴&nbsp;**Advanced** | [DevOps](./03-Advanced/devops.md) | 7 weeks | Docker, GitHub Actions, Terraform, Ansible, Kubernetes |

**Recommended order:** Beginner → Cloud Practitioner → Solutions Architect → DevOps. Done back to back, that is about **27 weeks**.

---

## 📁 Repository Structure

```text
.
├── README.md
├── 01-Beginner/
│   └── basics.md
├── 02-Intermediate/
│   ├── aws-cloud-practitioner.md
│   ├── aws-solutions-architect-associate.md
│   └── tasks/                      # AWS tasks and labs
├── 03-Advanced/
│   └── devops.md
└── 04-Hands-On/                    # Labs for the Beginner and Advanced tracks
    ├── 01-Beginner/
    │   ├── network/
    │   ├── linux/
    │   ├── bash/
    │   └── git/
    └── 03-Advanced/
        ├── docker/
        ├── github-actions/
        ├── terraform/
        ├── ansible/
        └── Kubernetes/
```

---

## 🚀 How to Use This Roadmap

1. **Start with the track that matches your level.** Complete beginners should start with [Basics](./01-Beginner/basics.md).
2. **Follow one week at a time.** Each week lists its resources, a checkpoint (what exactly to watch or complete), and the lab for that week.
3. **Tick the checklists as you go.** Copy or fork the repo, and mark `- [x]` next to each item you finish.
4. **Do the mandatory practice before moving on.** Every week ends with a lab that links to the matching file. Finish it before starting the next week.
5. **Use the optional practice if you finish early.** Beginner weeks include extra drills for members who want to go deeper.
6. **Use the secondary resources when you are stuck.** If one explanation does not click, try the alternative source for the same topic.

### Reading the weekly pages

| Item | Meaning |
|------|---------|
| **Primary / Secondary resources** | The main course for the week, plus an alternative if you prefer a different style or language |
| **Checkpoint** | The exact videos, modules or timestamps to complete that week |
| **Practice (Mandatory)** | The lab you must complete, linked to its file |
| **Optional Hands-On Practice** | Extra exercises for members who finish early |
| 🛠 | A short guided practical video that is part of the required path |

Resources come in both Arabic and English, so you can pick whichever works best for you.

---

## 🧪 Labs

Each mandatory practice item links to a file in this repository that describes the task, what to build, and what proof to submit.

- **Beginner and Advanced labs:** [`04-Hands-On/`](./04-Hands-On)
- **AWS tasks and labs:** [`02-Intermediate/tasks/`](./02-Intermediate/tasks)

> Some lab files are still being written and are marked **[TODO]**.

---

## ⚠️ Cloud Cost Safety

Several labs create real cloud resources. To avoid unexpected charges:

- Use the **AWS Free Tier** wherever possible, and set up a **budget alert** on your account.
- **Terminate EC2 instances and delete unused resources immediately** after capturing your task proof. For Terraform labs, run `terraform destroy`.
- Run Kubernetes practice locally with **Minikube** instead of paying for a cloud instance.

---

## ✅ Prerequisites

- A computer that can run a Linux VM, WSL, or Fedora (see the setup tips in the Basics track)
- A free [GitHub](https://github.com) account
- A free [AWS](https://aws.amazon.com/free/) account (needed from the Intermediate track onward)
- Consistency: a few hours each week matters more than long, irregular sessions

---

## 📝 Submitting Your Work

Each lab asks for proof of completion, such as screenshots, command output, or a link to your repository.

We are yet to describe how and where members submit their proof.

---

## 🤝 Contributing

Found a broken link, an outdated video, or a better resource? Contributions are welcome.

1. Fork the repository.
2. Create a branch for your change.
3. Edit the relevant track or lab file.
4. Open a Pull Request describing what you changed and why.

Please keep the existing format: GitHub-flavored Markdown, checklists for checkpoints, and a short description for every resource.

---

