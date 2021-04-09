Incident Management Page with Evaluation Service and Frontend Service.

### Links/Outline
- [Summary](https://github.com/rss-sre-1/Rss-Quick-Start/wiki/Incident-Management#Summary)
- [Incident Management](https://github.com/rss-sre-1/Rss-Quick-Start/wiki/Incident-Management#IncidentManagement)
- [Evaluation Service](https://github.com/rss-sre-1/Rss-Quick-Start/wiki/Incident-Management#Evaluation)
- [Frontend Service](https://github.com/rss-sre-1/Rss-Quick-Start/wiki/Incident-Management#Frontend)
- [Terraform & Misc.](https://github.com/rss-sre-1/Rss-Quick-Start/wiki/Incident-Management#Misc)

<a id="Summary" class="anchor"></a>
### Summary
Summary goes here.

<a id="IncidentManagement" class="anchor"></a>
### Incident Management
Incident Management goes here.

<a id="Evaluation" class="anchor"></a>
### Evaluation Service

#### Implementing Evaluation Service ####

* Clone the rss-evaluation-service repository
* Create a namespace called rss-evaluation
  * kubectl create namespace rss-evaluation
* Apply the rss-evaluation manifests (manifests are in a folder called manifests)
  * service, ingress, deployment, loki-external, service-monitor, prometheus-rule, canary
* Create secret
  * kubectl create -n rss-evaluation secret generic rss-evaluation-credentials --from-literal=url=**REDACTED** --from-literal=username=**REDACTED** --from-literal=password=**REDACTED**
* Create fluentd configmap
  * kubectl create configmap -n rss-evaluation rss-evaluation-fluent-conf --from-file fluent.conf

#### Description/Implemented Features ####
* Converted the H2 database to Postgres
* Added logback and fluentd dependencies to the service
* Created a canary deployment manifest
* Update Dockerfile to integrate Pinpoint APM
* Exported logs to Loki
* Added custom counter metric to service
* Resolved recursive entity construction with Jsonbackreference

#### Features to be Implemented ####
* Exception Handling

<a id="Frontend" class="anchor"></a>
### Frontend Service
#### Implementing Frontend Service ####
* Clone the rss-frontend repository
* Create a namespace called rss-frontend
  * kubectl create namespace rss-frontend
* Apply the rss-frontend manifests (manifests are in a folder called rss-frontend-manifests)
  * service, ingress, deployment

#### Implemented Changes ####
* Restored reward.png image from previous commit in original repository

<a id="Misc" class="anchor"></a>
### Terraform
Terraform goes here.
