Goal: Detail the integration and benefits of protecting EDB with Kasten using a Kanister blueprint; make it compelling for a technical decision maker.
---
# Introduction and Overview

As more Kubernetes workloads progress to persistent storage on the cluster, the 35-year-old, open-source [PostgresSQL](https://postgresql.org/) database project has become a popular, reliable, and flexible solution for developers. The project’s extensibility has reached to embrace exotic AI training model vector storage and practical lifecycle management via Kubernetes Operators. In the cloud native era, the traditional separation of database and developer teams no longer holds, making it ideal to host the database and application together for management efficiencies with Kubernetes. 

 

Databases hold the most valuable transactions and information for an application, so high availability and data protection are paramount concerns for every organization. One leader in managing PostgreSQL is [EnterpriseDB](https://enterprisedb.com/) and their offerings range from open-source solutions, such as the [CloudNativePG operator](https://cloudnative-pg.io/blog/running-postgresql-the-kubernetes-way/) to enterprise support for automated provisioning for failover, replication, load-balancing, and scaling on Kubernetes. [Veeam Kasten](https://www.veeam.com/products/cloud/kubernetes-data-protection.html) is a leader in Kubernetes data protection and contributed the [Kanister](https://kanister.io/) project for application consistent backups, which became a CNCF Sandbox project in 2023. Together, [EDB supports a Kanister blueprint](https://www.enterprisedb.com/docs/partner_docs/KastenbyVeeam/04-ConfiguringVeeamKasten/#install-the-edb-blueprint) which makes cloud native backup and recovery of PostgreSQL on Kubernetes a dream! 

 

Cloud Native PostgreSQL Benefits 

 

The benefits of running the application and PostgreSQL on Kubernetes implicates deployment and independent scaling on the same Kubernetes cluster. This results in simplified deployment, maximum management and troubleshooting efficiency with an operator, minimal network latency while more traditional setups divided operations, logs, and teams across infrastructure and tools. Kubernetes Role Based Access Control separates resources to reproduce security isolation requirements, but a unified infrastructure and operating model, portable across hybrid clouds combines disparate staff knowledge, storage, tooling, configuration, and cost efficiencies. 

 

Recovery Point Objectives (RPO) business outcome metrics are often constrained to traditional infrastructure. The infrastructure benefits set the stage for combining EnterpriseDB operator deployment with a Kanister blueprint. It takes one command to install the EnterpriseDB operator and a few more commands to configure YAML manifests, including a Kanister PostgreSQL blueprint. 

 

Cloud Native Backup and Recovery Benefits 

 

Kanister is a cloud native orchestration framework that provides application consistent backup and recovery. Kanister Blueprints are configured to produce or ingest backup artifacts for a specific database. They can be made as simple or as complex as the application needs to coordinate application, infrastructure, and database operations to quiesce state, produce other stateful artifacts, and export them to an off-cluster repository. 

 

Contrast a few cloud native commands and YAML configuration manifests to traditional backups efforts, which are tied to each vendor’s storage and hypervisor or cloud, often separated for database and application. These separate concerns must be coordinated, use separate tooling to provide infrastructure snapshots or system backups, and for databases, can add logical tooling, whose artifacts must be exported. This is the traditional data management and orchestration problem. In the cloud native era, application consistent backup and recovery eclipses the traditional constraints, builds on the Kubernetes infrastructure and operational advantages, and provides application RPO by combining all available methods into one operational concern: the Kanister blueprint which uses the EnterpriseDB operator. 

 

Examples 

[reproduce some of the EDB documentation here] 

 

Conclusion (Calls to Action) 

 

The combination of EDB’s PostgreSQL database operator and Kanister’s blueprint proves that cloud native database operations can be simple and application consistent. 

 

Are you ready to try application consistent backups? 

 

Begin with installing EnterpriseDB’s PostgreSQL operator with a Kasten blueprint. For a full enterprise data management experience, try [Veeam Kasten with EDB blueprints](https://veeamkasten.dev/edb-and-kasten). 

 

Join our community and ask questions in the [CNCF Slack](https://communityinviter.com/apps/cloud-native/cncf): #kanister channel.