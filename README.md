![Yash Sonawane • Cloud and DevOps • Pune, India](assets/cloud-workflow.svg)

[![LinkedIn](assets/links/linkedin.svg)](https://www.linkedin.com/in/yash-sonawane01) [![Portfolio](assets/links/portfolio.svg)](https://yashportfolio-five-sepia.vercel.app) [![Articles](assets/links/articles.svg)](https://dev.to/yash_sonawane25) [![Email](assets/links/email.svg)](mailto:yashsonawane235@gmail.com)

I study electrical engineering in Pune. Lately I’ve been working on PostmortemAI, a tool that brings Kubernetes logs and metrics into the same incident report. I also write about Linux and cloud infrastructure on DEV Community.

**Looking for a six-month Cloud or DevOps internship** · Remote or on-site in India

## Selected projects

[![PostmortemAI](assets/links/postmortemai.svg)](https://github.com/yashsonawane25/PostmortemAI-AI-Powered-Site-Reliability-Platform)

When an alert fires, I want the logs and metrics for that incident in one place. I built a FastAPI service that receives an Alertmanager webhook, pulls data from Loki and Prometheus, and asks Claude to draft a report. An engineer still needs to check the suggested causes.

I wrote the Helm chart for the cluster agent. The demo uses simulated agent logs.

[![VoteOps](assets/links/voteops.svg)](https://github.com/yashsonawane25/VoteOps-Cloud-Native-GitOps-Deployment-Platform)

![A vote moves from the voting app through Redis, a worker and PostgreSQL to the results dashboard.](assets/vote-flow.svg)

I ran Docker’s voting app on a kind cluster on AWS EC2. I set up Argo CD to sync the five services with Git and used Helm to install Prometheus and Grafana so I could track CPU, memory and pod health.

[![InfraScale](assets/links/infrascale.svg)](https://github.com/yashsonawane25/InfraScale-Highly-Available-AWS-Infrastructure-with-Terraform)

I wrote Terraform modules for a three-tier AWS app across two availability zones. The frontend sits behind a public load balancer. The Go API uses an internal one, and PostgreSQL runs on RDS. I added CPU-based scaling and CloudWatch alarms.

[![Wanderlust](assets/links/wanderlust.svg)](https://github.com/yashsonawane25/Wanderlust-End-to-End-DevSecOps-GitOps-Pipeline)

I ran the open-source Wanderlust pipeline from Jenkins through to Amazon EKS, following each build through dependency checks, SonarQube and Argo CD. My changes were in Terraform, where I updated the EC2 machine image and SSH key path.

## Side projects

[![CloudTalk](assets/links/cloudtalk.svg)](https://github.com/yashsonawane25/CloudTalk-Kubernetes-Based-Real-Time-Messaging-Platform) [![ErrGuard](assets/links/errguard.svg)](https://github.com/yashsonawane25/ErrGuard-AI-Powered-DevOps-Troubleshooting-CLI) [![CKA Labs](assets/links/cka-labs.svg)](https://github.com/yashsonawane25/THE-CKA-MASTERY-BLUEPRINT)

**CloudTalk** runs the same chat app on Docker Compose and Kubernetes. **ErrGuard** turns failed shell commands into troubleshooting prompts. **CKA Labs** is where I keep my Kubernetes practice exercises.

## Writing

I’ve published **60+ articles** on DEV Community about Linux, Docker, Kubernetes, AWS and CI/CD.

[![Articles](assets/links/articles.svg)](https://dev.to/yash_sonawane25) [![Email](assets/links/email.svg)](mailto:yashsonawane235@gmail.com)
