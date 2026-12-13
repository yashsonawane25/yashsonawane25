![Yash Sonawane • Cloud and DevOps • From electrical signals to cloud systems](assets/cloud-workflow.svg)

## I build cloud systems and trace what happens when they fail.

I’m Yash, an electrical engineering student in Pune. In the lab, I follow a signal through a circuit. In Kubernetes, I follow a request through services, logs and metrics. That’s how I got into DevOps.

**Open to a six-month Cloud or DevOps internship** · Remote or on-site in India

[![LinkedIn](assets/links/linkedin.svg)](https://www.linkedin.com/in/yash-sonawane01) [![Portfolio](assets/links/portfolio.svg)](https://yashportfolio-five-sepia.vercel.app) [![Articles](assets/links/articles.svg)](https://dev.to/yash_sonawane25) [![Email](assets/links/email.svg)](mailto:yashsonawane235@gmail.com)

## Featured work

[![PostmortemAI](assets/links/postmortemai.svg)](https://github.com/yashsonawane25/PostmortemAI-AI-Powered-Site-Reliability-Platform)

### An alert fired. What changed?

I built a FastAPI service that takes an Alertmanager webhook, gathers Prometheus metrics and Loki logs, and sends that context to Claude. The result is a draft incident report with possible causes for an engineer to check.

I also wrote the Helm chart for the cluster agent. The prototype uses simulated agent logs in the demo.

---

[![VoteOps](assets/links/voteops.svg)](https://github.com/yashsonawane25/VoteOps-Cloud-Native-GitOps-Deployment-Platform)

### What happens after you cast a vote?

![Vote to Redis to Worker to PostgreSQL to Result](assets/vote-flow.svg)

I deployed Docker’s five-service voting app on a kind cluster running on AWS EC2. I configured Argo CD to bring the cluster back in sync with Git and installed Prometheus and Grafana with Helm to track pod health, CPU and memory.

---

[![InfraScale](assets/links/infrascale.svg)](https://github.com/yashsonawane25/InfraScale-Highly-Available-AWS-Infrastructure-with-Terraform)

### One application, two availability zones

I wrote Terraform modules for a three-tier AWS application. A public load balancer routes traffic to the frontend, an internal one serves the API, and RDS runs PostgreSQL. I configured CPU-based scaling and CloudWatch alarms, then packaged the Node.js and Go services in distroless images.

---

[![Wanderlust](assets/links/wanderlust.svg)](https://github.com/yashsonawane25/Wanderlust-End-to-End-DevSecOps-GitOps-Pipeline)

### From a Jenkins build to Amazon EKS

I ran the open-source Wanderlust pipeline to see how dependency checks, SonarQube quality gates and Docker builds fit into an Argo CD deployment. I adapted the EC2 configuration in Terraform. The application, pipeline and Kubernetes manifests come from the upstream project.

## Tools and study projects

[![CloudTalk](assets/links/cloudtalk.svg)](https://github.com/yashsonawane25/CloudTalk-Kubernetes-Based-Real-Time-Messaging-Platform) [![ErrGuard](assets/links/errguard.svg)](https://github.com/yashsonawane25/ErrGuard-AI-Powered-DevOps-Troubleshooting-CLI) [![CKA Labs](assets/links/cka-labs.svg)](https://github.com/yashsonawane25/THE-CKA-MASTERY-BLUEPRINT)

**CloudTalk** compares Docker Compose and Kubernetes for a real-time chat app. **ErrGuard** is a Python CLI prototype that turns command errors into troubleshooting prompts. **CKA Labs** collects my Kubernetes administration exercises.

## Field notes

I’ve published **60+ technical articles** on DEV Community about Linux, containers, AWS and deployment pipelines.

[![Articles](assets/links/articles.svg)](https://dev.to/yash_sonawane25) [![Email](assets/links/email.svg)](mailto:yashsonawane235@gmail.com)
