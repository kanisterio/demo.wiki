Goal: Detail the integration and benefits of protecting EDB with Kasten using a Kanister blueprint; make it compelling for a technical decision maker.
---

# Introduction and Overview

As more Kubernetes workloads progress to persistent storage on the cluster, the 35-year-old, open-source [PostgresSQL](https://postgresql.org/) database project has become a popular, reliable, and flexible solution for developers. The project’s extensibility has reached to embrace exotic AI training model vector storage and practical lifecycle management via Kubernetes Operators. In the cloud native era, the traditional separation of database and developer teams no longer holds, making it ideal to host the database and application together for management efficiencies with Kubernetes. 

 

Databases hold the most valuable transactions and information for an application, so high availability and data protection are paramount concerns for every organization. One leader in managing PostgreSQL is [EnterpriseDB](https://enterprisedb.com/) (EDB) and their offerings range from open-source solutions, such as the [CloudNativePG operator](https://cloudnative-pg.io/blog/running-postgresql-the-kubernetes-way/) to enterprise support for automated provisioning for failover, replication, load-balancing, and scaling on Kubernetes. [Veeam Kasten](https://www.veeam.com/products/cloud/kubernetes-data-protection.html) is a leader in Kubernetes data protection and contributed the [Kanister](https://kanister.io/) project for application consistent backups, which became a CNCF Sandbox project in 2023. Together, [EDB supports a Kanister blueprint](https://www.enterprisedb.com/docs/partner_docs/KastenbyVeeam/04-ConfiguringVeeamKasten/#install-the-edb-blueprint) which makes cloud native backup and recovery of PostgreSQL on Kubernetes a dream! 

 

# Cloud Native PostgreSQL Benefits 

 

The benefits of running the application and PostgreSQL on Kubernetes implicates deployment and independent scaling on the same Kubernetes cluster. This results in simplified deployment, maximum management and troubleshooting efficiency with an operator, minimal network latency while more traditional setups divided operations, logs, and teams across infrastructure and tools. Kubernetes Role Based Access Control separates resources to reproduce security isolation requirements, but a unified infrastructure and operating model, portable across hybrid clouds combines disparate staff knowledge, storage, tooling, configuration, and cost efficiencies. 

Contrast the traditional, proprietary database tooling which lacks automation to the [Kubernetes Operator](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/), which provides day 0 (provisioning) to day 2 (ongoing lifecycle maintenance) operations for the application. In this publication, the EnterpriseDB operator manages EDB's PostgreSQL.

Recovery Point Objectives (RPO) business outcome metrics are often constrained to traditional infrastructure. The infrastructure benefits set the stage for combining EnterpriseDB operator deployment with a Kanister blueprint. It takes one command to install the EnterpriseDB operator and a few more commands to configure YAML manifests (see below), including a Kanister PostgreSQL blueprint. 

 

# Cloud Native Backup and Recovery Benefits 

 

Kanister is a cloud native orchestration framework that provides application consistent backup and recovery. Kanister Blueprints are configured to produce or ingest backup artifacts for a specific database. They can be made as simple or as complex as the application needs to coordinate application, infrastructure, and database operations to quiesce state, produce other stateful artifacts, and export them to an off-cluster repository. Traditional infrastructure backups often fail to capture data at rest because they cannot address the application needs, which is why application consistent backups are a superset of existing and traditional techniques combined with Kubernetes, application, and database facilities.

 

Contrast a few cloud native commands and YAML configuration manifests to traditional backups efforts, which are tied to each vendor’s storage and hypervisor or cloud, often separated for database and application. These separate concerns must be coordinated, use separate tooling to provide infrastructure snapshots or system backups, and for databases, can add logical tooling, whose artifacts must be exported. This is the traditional data management and orchestration problem. In the cloud native era, application consistent backup and recovery eclipses the traditional constraints, builds on the Kubernetes infrastructure and operational advantages, and provides application RPO by combining all available methods into one operational concern: the Kanister blueprint which uses the EnterpriseDB operator. 

 
# Configuring EDB and Kanister Blueprint

The following is adapted from the [EDB documentation](https://www.enterprisedb.com/docs/partner_docs/KastenbyVeeam/04-ConfiguringVeeamKasten), please consult it for prerequisites for your Kubernetes cluster:

1. Install the EDB Postgres for Kubernetes operator.

```bash
kubectl apply -f https://get.enterprisedb.io/cnp/postgresql-operator-1.20.2.yaml
```

2. Create a namespace, customize and apply your `cluster-example.yaml` file:

```bash
kubectl create ns edb
cat << 'EoM' > cluster-example.yaml

# Example of PostgreSQL cluster
apiVersion: postgresql.k8s.enterprisedb.io/v1
kind: Cluster
metadata:
  name: cluster-example
  annotations:
    "k8s.enterprisedb.io/addons": '["kasten"]'    
spec:
  instances: 3
  # Example of rolling update strategy:
  # - unsupervised: automated update of the primary once all
  #                 replicas have been upgraded (default)
  # - supervised: requires manual supervision to perform
  #               the switchover of the primary
  primaryUpdateStrategy: unsupervised
  # Require 1Gi of space
  storage:
    size: 1Gi

EoM

kubectl apply -f cluster-example.yaml -n edb
```

3. Wait until the cluster is completely ready (watch for "Cluster in healthy state"):

```bash

kubectl get clusters.postgresql.k8s.enterprisedb.io -n edb
NAME              AGE   INSTANCES   READY   STATUS                     PRIMARY
cluster-example   19m   3           3       Cluster in healthy state   cluster-example-1

```

4. Install the Cloud Native PostgreSQL plugin:

```bash
curl -sSfL \
  https://github.com/EnterpriseDB/kubectl-cnp/raw/main/install.sh | \
  sudo sh -s -- -b /usr/local/bin
```

5. Create a client certificate to the database:

```bash
kubectl cnp certificate cluster-app \
  --cnp-cluster cluster-example \
  --cnp-user app \
  -n edb
```

6. Create the database client manifest `client.yaml` and apply:

```bash

cat << 'EoM' > client.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cert-test
spec:
  replicas: 1
  selector:
    matchLabels:
      app: webtest
  template:
    metadata:
      labels:
        app: webtest
    spec:
      containers:
        - image: ghcr.io/cloudnative-pg/webtest:1.6.0
          name: cert-test
          volumeMounts:
            - name: secret-volume-root-ca
              mountPath: /etc/secrets/ca
            - name: secret-volume-app
              mountPath: /etc/secrets/app
          ports:
            - containerPort: 8080
          env:
            - name: PGPASSWORD
              valueFrom:
                secretKeyRef:
                  name: cluster-example-app
                  key: password
            - name: DATABASE_URL
              value: >
                sslkey=/etc/secrets/app/tls.key
                sslcert=/etc/secrets/app/tls.crt
                sslrootcert=/etc/secrets/ca/ca.crt
                host=cluster-example-rw.default.svc
                dbname=app
                user=app
                sslmode=verify-full
            - name: SQL_QUERY
              value: SELECT 1
      volumes:
        - name: secret-volume-root-ca
          secret:
            secretName: cluster-example-ca
            defaultMode: 0600
        - name: secret-volume-app
          secret:
            secretName: cluster-app
            defaultMode: 0600

EoM

kubectl create -f client.yaml -n edb
```

7. Add sample data into the cluster to test the backup and restore:

```bash
kubectl exec -it deploy/cert-test -- bash
psql 'sslkey=/etc/secrets/app/tls.key sslcert=/etc/secrets/app/tls.crt sslrootcert=/etc/secrets/ca/ca.crt host=cluster-example-rw dbname=app user=app sslmode=verify-full'
\c app
DROP TABLE IF EXISTS links;
CREATE TABLE links (
	id SERIAL PRIMARY KEY,
	url VARCHAR(255) NOT NULL,
	name VARCHAR(255) NOT NULL,
	description VARCHAR (255),
        last_update DATE
);
INSERT INTO links (url, name, description, last_update) VALUES('https://kasten.io','Kasten','Backup on kubernetes',NOW());
select * from links;
\q
exit

```

8. Install the EDB Kanister Blueprint via `edb-hooks.yaml` and apply the manifest:

```bash
cat << 'EoM' > edb-hooks.yaml

apiVersion: cr.kanister.io/v1alpha1
kind: Blueprint
metadata:
  name: edb-hooks
  namespace: kasten-io
actions:
  backupPrehook:
    phases:
    - func: KubeTask
      name: edbPreBackupHook
      args:
        image: ghcr.io/kanisterio/kanister-kubectl-1.18:0.91.0
        command:
          - bash
          - -x 
          - -o
          - errexit
          - -o
          - pipefail
          - -c
          - |
            namespace={{ .Namespace.Name }}
            selector='kasten-enterprisedb.io/hasHooks=true'
            for pod in $(kubectl get po --no-headers -n $namespace -l $selector|awk '{print $1}')
            do
              preCommand=$(kubectl get po -n $namespace $pod -o jsonpath='{.metadata.annotations.kasten-enterprisedb\.io/pre-backup-command}')
              preOnErrorCommand=$(kubectl get po -n $namespace $pod -o jsonpath='{.metadata.annotations.kasten-enterprisedb\.io/pre-backup-on-error}')
              container=$(kubectl get po -n $namespace $pod -o jsonpath='{.metadata.annotations.kasten-enterprisedb\.io/pre-backup-container}')
              command=${preCommand//[\[\]\"\,]/' '} 
              result=$(kubectl exec -it $pod -c $container -n $namespace $pod -- bash -c "if $command; then echo success; else echo failure; fi" | tail -1)
              if [[ $result == "failure" ]]
              then 
                echo "Error after running $preCommand in $pod/$container"
                echo "Executing $preOnErrorCommand"
                command=${preOnErrorCommand//[\[\]\"\,]/' '}
                kubectl exec -it $pod -c $container -n $namespace $pod -- bash -c $command
                exit 1
              fi
            done
            exit 0  
  backupPosthook:
    phases:
    - func: KubeTask
      name: edbPostBackupHook
      args:
        image: ghcr.io/kanisterio/kanister-kubectl-1.18:0.91.0
        command:
          - bash
          - -x 
          - -o
          - errexit
          - -o
          - pipefail
          - -c
          - |
            namespace={{ .Namespace.Name }}
            selector='kasten-enterprisedb.io/hasHooks=true'
            for pod in $(kubectl get po --no-headers -n $namespace -l $selector|awk '{print $1}') 
            do
              postCommand=$(kubectl get po -n $namespace $pod -o jsonpath='{.metadata.annotations.kasten-enterprisedb\.io/post-backup-command}')
              container=$(kubectl get po -n $namespace $pod -o jsonpath='{.metadata.annotations.kasten-enterprisedb\.io/post-backup-container}')
              command=${postCommand//[\[\]\"\,]/' '} 
              result=$(kubectl exec -it $pod -c $container -n $namespace $pod -- bash -c "if $command; then echo success; else echo failure; fi" | tail -1)
              if [[ $result == "failure" ]]
              then 
                echo "Error after running $postCommand in $pod/$container"              
                exit 1
              fi
            done
            exit 0

EoM

kubectl create -f edb-hooks.yaml
```

9. Create a Veeam Kasten backup policy with EDB hooks or trigger Kanister manually, see the [EDB Documentation](https://www.enterprisedb.com/docs/partner_docs/KastenbyVeeam/04-ConfiguringVeeamKasten/#create-a-backup-policy-with-the-edb-hooks) for more detail.

# Understanding the Kanister EDB Blueprint

The `edb-hooks.yaml` Kanister EDB blueprint in step six, above, is very simple. The actions stanza contains two actions: `backupPrehook` and `backupPosthook.` Each calls the [Kanister function `KubeTask`](https://docs.kanister.io/functions.html#kubetask), which executes a container runtime environment: `image: ghcr.io/kanisterio/kanister-kubectl-1.18:0.91.0`. The container runs a Bash script which iterates over the EDB namespace pods with a selector of `selector='kasten-enterprisedb.io/hasHooks=true'` and calls the EDB pre- or post-backup command to trigger database freeze or unfreeze, respectively. The result of the command is evaluated and an error message is conditionally displayed.

The benefits of running this simple Kanister blueprint is that it sets up further customization and orchestration across other Kubernetes object if needed to complete an application consistent backup.

# Conclusion 

 

The combination of EDB’s PostgreSQL database operator and Kanister’s blueprint proves that cloud native database operations can be simple and application consistent. Veeam Kasten completes the experience by providing the easiest environment to schedule policy based data management of your EDB database with the EDB Kanister blueprint.

This simple starting point can grow to define everything your application, data, and business needs for application consistent data management and disaster recovery.

Are you ready to try application consistent backups? 

 

Begin with installing EnterpriseDB’s PostgreSQL operator with a Kasten blueprint. For a full enterprise data management experience with a GUI that provides automated, policy driven backup and disaster recovery and much more, try [Veeam Kasten with EDB blueprints](https://veeamkasten.dev/edb-and-kasten). 

 

Join our community and ask questions in the [CNCF Slack](https://communityinviter.com/apps/cloud-native/cncf): #kanister channel.