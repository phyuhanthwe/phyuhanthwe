# Phyu Han Thwe Portfolio

Infrastructure-focused portfolio website for **Phyu Han Thwe**, an entry-level DevOps / Cloud Engineer based in Bangkok, Thailand.

The site is intended for GitHub Pages at:

https://phyuhanthwe.github.io

## Purpose

This portfolio is designed to show practical proof of cloud, DevOps, infrastructure, and data engineering work. It should stay simple, readable, and evidence-first rather than animation-heavy.

Core sections:

- Hero summary with contact and resume links
- Technical skills for cloud, IaC, CI/CD, Linux, scripting, and data systems
- Featured infrastructure/data projects with architecture diagrams and repository links
- Internship and work experience timeline
- Certification image cards with verification links
- Contact links

## Featured Projects

### End-to-End DevOps Pipeline on AWS

Repository: https://github.com/phyuhanthwe/devops-aws-terraform-cicd-pipeline

Focus:

- GitHub Actions CI/CD
- Terraform-managed AWS infrastructure
- EC2, VPC, security groups, and OIDC authentication
- Docker image build and deployment
- PostgreSQL-backed application deployment

### Containerized Web App on AWS with Terraform

Repository: https://github.com/phyuhanthwe/terraform-ec2-docker-infra

Focus:

- Terraform provisioning for AWS VPC and EC2
- Docker installation through server bootstrap scripts
- Nginx container deployment
- Security group and SSH/HTTP access control

### DataTalks Data Engineering Zoomcamp

Repository: https://github.com/phyuhanthwe/datatalks_de_zoomcamp

Focus:

- Docker and PostgreSQL ingestion
- Workflow orchestration
- Terraform on Google Cloud
- Google Cloud Storage and BigQuery
- Python data engineering exercises

## Certifications

Certification images should live in:

```text
assets/proof/
```

Current intended certification proof includes:

- Data Analysis with Python
- Big Data Platforms
- DevOps with Docker
- SQL Intermediate
- Data Engineer Associate
- Coursera Introduction to SQL
- Cisco CCNA Introduction to Networks

Useful verification links:

- Data Analysis with Python: https://courses.mooc.fi/certificates/validate/wshbxzmg277eqyk
- Big Data Platforms: https://certificates.mooc.fi/validate/s6giomvmdg
- DevOps with Docker: https://courses.mooc.fi/certificates/validate/cbfpgk5vxbgqra8
- DevOps with Docker: https://courses.mooc.fi/certificates/validate/v4q4u9g5r8b4r53
- HackerRank SQL Intermediate: https://www.hackerrank.com/certificates/af0b7f3280ce
- DataCamp Data Engineer Associate: https://www.datacamp.com/certificate/DEA0011876077341
- Coursera Introduction to SQL: https://www.coursera.org/account/accomplishments/certificate/Z5RE4EGVP8EN

## Expected File Structure

```text
.
├── README.md
├── index.html
└── assets/
    ├── profile.jpg
    ├── projects/
    │   ├── devops-aws-terraform-cicd-infra.png
    │   └── terraform-ec2-docker-architecture.png
    ├── proof/
    │   ├── certificate-data-analyst.png
    │   ├── certificate-big-data-platforms-24.png
    │   ├── docker_basic.png
    │   ├── hackerank-sql-intermediate.png
    │   ├── de-associate.png
    │   ├── coursera-intro-to-sql.png
    │   └── cisco-ccna-introduction-to-networks.jpeg
    └── resume/
        └── phyuhan-thwe-devops-cloud-resume.pdf
```

## Local Testing

Start a local static server:

```bash
python3 -m http.server 8000
```

Open:

```text
http://127.0.0.1:8000/
```

Check whether the server is running:

```bash
curl -I http://127.0.0.1:8000/
```

Expected response includes:

```text
HTTP/1.0 200 OK
```

Check what is using port 8000:

```bash
lsof -i :8000
```

or:

```bash
ss -ltnp | grep :8000
```

Stop the local server:

```bash
kill <PID>
```

Use force only if needed:

```bash
kill -9 <PID>
```

## GitHub Pages

For a user site, the repository should be named:

```text
phyuhanthwe.github.io
```

GitHub Pages will serve `index.html` from the default branch root.

After pushing changes, visit:

```text
https://phyuhanthwe.github.io
```

## Contact

- GitHub: https://github.com/phyuhanthwe
- LinkedIn: https://www.linkedin.com/in/phyuhanthwe/
