Incident Management Page with Evaluation Service and Frontend Service.

## Links/Outline
- [Summary](#Summary)
- [Incident Management](#IncidentManagement)
- [Evaluation Service](#Evaluation)
- [Frontend Service](#Frontend)
- [Terraform & Misc.](#Misc)

<a id="Summary" class="anchor"></a>
## Summary
Incident management is the process used by DevOps and IT Operations teams to respond to an unplanned event or service interruption and restore the service to its operational state. Our incident management team is in charge of this process. We have created templates for incident reports and incident postmortem analyses, directed others on how to deal with incidents, and kept track of all problematic events and happenings. We were also in charge of the deployment of the rss-evaluation and rss-frontend services.
* Team Leader: Jonathan Schmitz
* Team Members: Justin Cabrera, Robert Moody, Jared Malkin

<a id="IncidentManagement" class="anchor"></a>
## Incident Management
The Incident Management process is a set of procedures or actions taken to respond to and resolve an incident.
#### Steps
1. Incident Identification, Logging, and Categorization
    * Once identified, an incident is logged and then categorized.
2. Incident Notification and Escalation
    * All relevant people (customers, stakeholders, developers) should be notified
    * Depending on the category, an incident may need to be escalated to the proper people
3. Investigation and Diagnosis
    * Investigate the type, cause, and possible solutions for resolving the incident
    * Appropriate remediation steps should be taken (i.e. lessening the damage done)
4. Resolution and Recovery
    * Ensuring that incident is resolved
    * Restoring systems to full functioning
5. Incident Closure
    * Providing a report or retrospective to teams (Postmortem analysis)

#### Related Topics
* Problem Management
  * Finding a permanent solution to prevent the recurrence of an incident
  * Proactive. Attempt to find the underlying cause of incidents before they occur.
* Postmortem Analysis
  * Report that is completed after incident closure
  * Should include what went wrong (should be fixed) and what went well (should be repeated)
  * Includes list of action items with the name of the person responsible as well as a timestamp

<a id="Evaluation" class="anchor"></a>
## Evaluation Service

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

#### Implemented Changes ####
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
## Frontend Service
#### Implementing Frontend Service ####
* Clone the rss-frontend repository
* Create a namespace called rss-frontend
  * kubectl create namespace rss-frontend
* Apply the rss-frontend manifests (manifests are in a folder called rss-frontend-manifests)
  * service, ingress, deployment

#### Implemented Changes ####
* Restored reward.png image from previous commit in original repository

<a id="Misc" class="anchor"></a>
## Terraform
Terraform goes here.
