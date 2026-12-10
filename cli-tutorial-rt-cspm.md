---

copyright:
   years: 2026
lastupdated: "2026-12-10"

keywords: real-time CSPM, RT CSPM, workload protection, app configuration, event notifications, activity tracker, atracker, tutorial

subcollection: workload-protection

content-type: tutorial
services: workload-protection, app-configuration, event-notifications, atracker, cloud-object-storage, codeengine
account-plan: paid
completion-time: 60m

---

{{site.data.keyword.attribute-definition-list}}

# Enabling near real-time cloud security posture management (CSPM)
{: #tutorial-enable-rt-cspm-v2}
{: toc-content-type="tutorial"}
{: toc-services="workload-protection, app-configuration, event-notifications, atracker, cloud-object-storage, codeengine"}
{: toc-completion-time="60m"}

Near real-time cloud security posture management (CSPM) extends standard CSPM by routing resource configuration-change events through {{site.data.keyword.appconfig_full}} and {{site.data.keyword.en_full}} to {{site.data.keyword.sysdigsecure_full_notm}}. This routing enables compliance findings to appear within minutes of a change rather than at the next scheduled scan cycle. In this tutorial, learn how to add near real-time CSPM to an existing {{site.data.keyword.sysdigsecure_short}} instance that already has CSPM enabled.
{: shortdesc}

## Objectives
{: #cli-rt-cspm-objectives}

- Route resource-change events from {{site.data.keyword.atracker_short}} to {{site.data.keyword.appconfig_short}}.
- Integrate {{site.data.keyword.appconfig_short}} with {{site.data.keyword.en_short}} so that detected changes are forwarded as notifications.
- Configure an {{site.data.keyword.en_short}} topic, {{site.data.keyword.cos_short}} destination, and subscription to archive filtered events to a {{site.data.keyword.cos_short}} bucket.
- Set up a {{site.data.keyword.codeengineshort}} app that reads the {{site.data.keyword.cos_short}} archive and forwards events to {{site.data.keyword.sysdigsecure_short}} for posture reconciliation.
- Configure {{site.data.keyword.sysdigsecure_short}} to ingest log events from the {{site.data.keyword.cos_short}} bucket.
- Verify the end-to-end event flow.

This tutorial configures the following event flow:

1. A resource change in the account generates an {{site.data.keyword.atracker_short}} event.
1. {{site.data.keyword.atracker_short}} forwards the event to {{site.data.keyword.appconfig_short}} through a dedicated `app_config` target and route.
1. {{site.data.keyword.appconfig_short}} processes the event through its configuration aggregator and publishes it to {{site.data.keyword.en_short}}.
1. {{site.data.keyword.en_short}} filters events with a topic rule and archives them to a {{site.data.keyword.cos_short}} bucket through an {{site.data.keyword.cos_short}} destination and subscription.
1. A {{site.data.keyword.codeengineshort}} app detects the new file in the {{site.data.keyword.cos_short}} bucket and forwards the event to {{site.data.keyword.sysdigsecure_short}}, triggering a posture reconciliation for the affected resource.

## Before you begin
{: #cli-rt-cspm-prereqs}

Before you start, make sure that you have the following resources and access in place:

- An existing {{site.data.keyword.sysdigsecure_full_notm}} instance with CSPM enabled and linked to an {{site.data.keyword.appconfig_short}} instance. If you need to set this up first, see [Getting started with {{site.data.keyword.sysdigsecure_short}}](/docs/workload-protection?topic=workload-protection-getting-started).
- An existing {{site.data.keyword.appconfig_short}} instance with the Enterprise or Standard plan. The configuration aggregator feature that near real-time CSPM requires is only available on the Enterprise or Standard plan.
- An {{site.data.keyword.en_short}} instance with the Standard plan in the same region as your {{site.data.keyword.appconfig_short}} instance.
- A {{site.data.keyword.cos_full_notm}} instance with a bucket to store the {{site.data.keyword.en_short}} notification archive.
- The {{site.data.keyword.cloud_notm}} CLI with the following plug-ins installed:
   - `atracker` — run `ibmcloud plugin install atracker` to install.
   - `event-notifications` — run `ibmcloud plugin install event-notifications` to install.
   - `code-engine` — run `ibmcloud plugin install code-engine` to install.
   - `cloud-object-storage` - run `ibmcloud plugin install cloud-object-storage` to install.

The following IAM access is required:

| Service | Platform role | Service role |
|---|---|---|
| {{site.data.keyword.iamlong}} (IAM Identity) | Operator | — |
| {{site.data.keyword.iamlong}} (IAM Access Management) | Administrator | — |
| {{site.data.keyword.atracker_short}} | Editor | — |
| {{site.data.keyword.appconfig_short}} | Editor | Manager |
| {{site.data.keyword.en_short}} | Editor | Manager |
| {{site.data.keyword.cos_short}} | Editor | Manager |
| {{site.data.keyword.codeengineshort}} | Editor | Manager |
| {{site.data.keyword.registryshort_notm}} | — | Reader |
| {{site.data.keyword.sysdigsecure_short}} | Editor | — |
{: caption="Required IAM access for the tutorial steps" caption-side="bottom"}

## Log in and set environment variables
{: #cli-rt-cspm-login}
{: step}

Log in to {{site.data.keyword.cloud_notm}} and export shell variables for the service identifiers that the remaining commands reference.

1. Log in to {{site.data.keyword.cloud_notm}}.

   ```sh
   ibmcloud login --sso
   ```
   {: pre}

1. Target the resource group that contains your existing services.

   ```sh
   ibmcloud target -g RESOURCE_GROUP_NAME
   ```
   {: pre}

1. Export your {{site.data.keyword.sysdigsecure_short}} instance details. You can find the instance name and CRN on the instance details page, or by running `ibmcloud resource service-instance WP_INSTANCE_NAME --output json`.

   ```sh
   export WP_INSTANCE_NAME="YOUR_WP_INSTANCE_NAME"
   export WP_CRN="crn:v1:bluemix:public:sysdig-secure:REGION::a/ACCOUNT_ID:INSTANCE_GUID::"
   export WP_ENDPOINT="us-south.security-compliance-secure.cloud.ibm.com"
   export ACCOUNT_ID="YOUR_ACCOUNT_ID"
   export REGION="us-south"
   ```
   {: pre}

1. Export your {{site.data.keyword.appconfig_short}} instance details. You can find the CRN and GUID on the [Resource list](/resources){: external} by clicking the instance's row, or by running `ibmcloud resource service-instance APP_CONFIG_INSTANCE_NAME --output json`.

   ```sh
   export APP_CONFIG_CRN="crn:v1:bluemix:public:apprapp:REGION::a/ACCOUNT_ID:INSTANCE_GUID::"
   export APP_CONFIG_GUID="INSTANCE_GUID"
   ```
   {: pre}

1. Export your {{site.data.keyword.en_short}} instance details.

   ```sh
   export EN_INSTANCE_GUID="EN_INSTANCE_GUID"
   export EN_ENDPOINT="https://REGION.event-notifications.cloud.ibm.com"
   export EN_INSTANCE_CRN="EN_INSTANCE_CRN"
   ```
   {: pre}

1. Export your {{site.data.keyword.cos_short}} instance and bucket details. Copy and save the bucket region — it is used to set up log ingestion in {{site.data.keyword.sysdigsecure_short}} later.

   ```sh
   export COS_INSTANCE_NAME="YOUR_COS_INSTANCE_NAME"
   export COS_INSTANCE_GUID="COS_INSTANCE_GUID"
   export COS_INSTANCE_CRN="COS_INSTANCE_CRN"
   export COS_BUCKET_NAME="YOUR_COS_BUCKET_NAME"
   export COS_BUCKET_REGION="us-south"
   ```
   {: pre}

1. **Optional (CDR):** If you also want to enable Cloud Detection and Response, export the CDR {{site.data.keyword.cos_short}} bucket details. You can reuse the same {{site.data.keyword.cos_short}} bucket as near real-time CSPM or use a separate one.

   ```sh
   export CDR_COS_BUCKET_NAME="${COS_BUCKET_NAME}"
   export CDR_COS_INSTANCE_CRN="crn:v1:bluemix:public:cloud-object-storage:global::a/ACCOUNT_ID:COS_INSTANCE_GUID::"
   export CDR_COS_INSTANCE_GUID="${COS_INSTANCE_GUID}"
   ```
   {: pre}

## Create the {{site.data.keyword.atracker_short}} to {{site.data.keyword.appconfig_short}} authorization policy
{: #cli-rt-cspm-iam-atracker-appconfig}
{: step}

{{site.data.keyword.atracker_short}} must be authorized to write events to your {{site.data.keyword.appconfig_short}} instance before you can create the target. Create a service-to-service (S2S) authorization policy that grants {{site.data.keyword.atracker_short}} the Configuration Update Reporter role on your {{site.data.keyword.appconfig_short}} instance.

```sh
ibmcloud iam authorization-policy-create atracker apprapp \
  "Configuration Update Reporter" \
  --target-service-instance-id ${APP_CONFIG_GUID}
```
{: pre}

Allow up to 2 minutes for the policy to propagate before you create the {{site.data.keyword.atracker_short}} target in the next step. Creating the target before the policy is active causes an authorization error.
{: important}

## Create the {{site.data.keyword.atracker_short}} targets and routes
{: #cli-rt-cspm-at-target-route}
{: step}

Create the {{site.data.keyword.atracker_short}} targets and routes that deliver events into the pipeline. The near real-time CSPM target sends events to {{site.data.keyword.appconfig_short}} for posture reconciliation. The optional CDR target sends events directly to an {{site.data.keyword.cos_short}} bucket for threat detection.

{{site.data.keyword.atracker_short}} routes are additive. Each target receives its own independent copy of every event.
{: note}

1. Create the near real-time CSPM `app_config` target that points to your {{site.data.keyword.appconfig_short}} instance.

   ```sh
   ibmcloud atracker target create \
     --name "my-rt-cspm-at-target" \
     --type app_config \
     --target-crn ${APP_CONFIG_CRN}
   ```
   {: pre}

   Save the target ID from the command output.

   ```sh
   export AT_TARGET_ID="TARGET_ID_FROM_OUTPUT"
   ```
   {: pre}

1. Create the near real-time CSPM route that sends events from all regions — including global account-level events — to the {{site.data.keyword.appconfig_short}} target.

   ```sh
   ibmcloud atracker route create \
     --name "my-rt-cspm-at-route" \
     --rules "[{\"locations\":[\"*\",\"global\"],\"target_ids\":[\"${AT_TARGET_ID}\"]}]"
   ```
   {: pre}

   `*` captures all regional events and `global` captures account-level events such as IAM changes. Both are required for comprehensive posture coverage.
   {: note}

1. (Optional) Create an IAM authorization policy that allows {{site.data.keyword.atracker_short}} to write directly to the CDR {{site.data.keyword.cos_short}} bucket. This policy is scoped to the specific bucket, not the entire {{site.data.keyword.cos_short}} instance.

   ```sh
   ibmcloud iam authorization-policy-create atracker cloud-object-storage \
     "Object Writer" \
     --target-service-instance-id ${CDR_COS_INSTANCE_GUID} \
     --target-resource-type bucket \
     --target-resource ${CDR_COS_BUCKET_NAME}
   ```
   {: pre}

1. (Optional) Create the CDR `cloud_object_storage` target that points directly to the CDR {{site.data.keyword.cos_short}} bucket. Replace `<region>` with the region of your CDR {{site.data.keyword.cos_short}} bucket.

   ```sh
   ibmcloud atracker target create \
     --name "my-cdr-at-target" \
     --type cloud-object-storage \
     --endpoint "https://s3.<region>.cloud-object-storage.appdomain.cloud" \
     --target-crn "${CDR_COS_INSTANCE_CRN}" \
     --bucket "${CDR_COS_BUCKET_NAME}" \
     --service-to-service-enabled true
   ```
   {: pre}

   Save the CDR target ID from the output.

   ```sh
   export CDR_AT_TARGET_ID="TARGET_ID_FROM_OUTPUT"
   ```
   {: pre}

1. (Optional) Create the CDR route.

   ```sh
   ibmcloud atracker route create \
     --name "my-cdr-at-route" \
     --rules "[{\"locations\":[\"*\",\"global\"],\"target_ids\":[\"${CDR_AT_TARGET_ID}\"]}]"
   ```
   {: pre}

## Integrate {{site.data.keyword.appconfig_short}} with {{site.data.keyword.en_short}}
{: #cli-rt-cspm-appconfig-en-integration}
{: step}

Register your {{site.data.keyword.en_short}} instance as an outbound integration in {{site.data.keyword.appconfig_short}}. This integration enables {{site.data.keyword.appconfig_short}} to emit a notification to {{site.data.keyword.en_short}} whenever the config aggregator detects a resource change.

Before you connect the two services, create an S2S authorization policy that grants {{site.data.keyword.appconfig_short}} the Event Source Manager role on {{site.data.keyword.en_short}}.

1. Create the S2S authorization policy.

   ```sh
   ibmcloud iam authorization-policy-create apprapp event-notifications \
     "Event Source Manager" \
     --source-service-instance-id ${APP_CONFIG_GUID} \
     --target-service-instance-id ${EN_INSTANCE_GUID}
   ```
   {: pre}

1. Register {{site.data.keyword.en_short}} as an integration in {{site.data.keyword.appconfig_short}}.

   ```sh
   ibmcloud ac integration-create \
     --guid ${APP_CONFIG_GUID} \
     --integration-id "my-en-ac-integration" \
     --integration-type EVENT_NOTIFICATIONS \
     --metadata "{\"event_notifications_instance_crn\": \"${EN_INSTANCE_CRN}\", \"event_notifications_endpoint\": \"${EN_ENDPOINT}\", \"event_notifications_source_name\": \"App Config Source\"}"
   ```
   {: pre}

   This registers {{site.data.keyword.appconfig_short}} as a source in your {{site.data.keyword.en_short}} instance, which makes it available to select when you create the topic in the next step.

## Create the {{site.data.keyword.en_short}} IAM authorization policy for {{site.data.keyword.cos_short}}
{: #cli-rt-cspm-iam-en-cos}
{: step}

{{site.data.keyword.en_short}} requires an S2S authorization policy before it can write notification archives to your {{site.data.keyword.cos_short}} bucket. Both Object Writer and Reader roles are required. Including Object Writer alone causes an `s2s_auth_invalid` error when you create the {{site.data.keyword.cos_short}} destination.

```sh
ibmcloud iam authorization-policy-create event-notifications cloud-object-storage \
  "Object Writer,Reader" \
  --source-service-instance-id ${EN_INSTANCE_GUID} \
  --target-service-instance-id ${COS_INSTANCE_GUID}
```
{: pre}

Wait at least 90 seconds after you create this policy before you proceed to create the {{site.data.keyword.cos_short}} destination. Creating the destination before the policy propagates causes the creation to fail with an `s2s_auth_invalid` error.
{: important}

## Create the {{site.data.keyword.en_short}} topic, destination, and subscription
{: #cli-rt-cspm-en-pipeline}
{: step}

Create an {{site.data.keyword.en_short}} topic that filters for {{site.data.keyword.appconfig_short}} configuration aggregator events, then create a {{site.data.keyword.cos_short}} destination and subscribe the topic to it.

1. Create the topic. The JSONPath filter `$.com.ibm.cloud.apprapp.config_aggregator.*` matches all event types that the config aggregator emits.

   ```sh
   ibmcloud en topic-create \
     --instance-id ${EN_INSTANCE_GUID} \
     --name "rt-cspm-topic" \
     --description "Routes AppConfig aggregator resource config-change events to RT CSPM subscribers" \
     --sources "[{\"id\":\"${APP_CONFIG_CRN}\",\"rules\":[{\"enabled\":true,\"event_type_filter\":\"$.*\",\"notification_filter\":\"$.type =~ 'com.ibm.cloud.apprapp.config_aggregator.*'\"}]}]"
   ```
   {: pre}

   Save the topic ID from the command output.

   ```sh
   export EN_TOPIC_ID="TOPIC_ID_FROM_OUTPUT"
   ```
   {: pre}

1. Create the {{site.data.keyword.cos_short}} destination.

   ```sh
   ibmcloud en destination-create \
     --instance-id ${EN_INSTANCE_GUID} \
     --name "rt-cspm-cos-destination" \
     --type ibmcos \
     --config "{\"params\":{\"bucket_name\":\"${COS_BUCKET_NAME}\",\"instance_id\":\"${COS_INSTANCE_GUID}\",\"endpoint\":\"https://s3.${COS_BUCKET_REGION}.cloud-object-storage.appdomain.cloud\"}}"
   ```
   {: pre}

   Save the destination ID from the output.

   ```sh
   export EN_DESTINATION_ID="DESTINATION_ID_FROM_OUTPUT"
   ```
   {: pre}

1. Create a subscription that connects the topic to the {{site.data.keyword.cos_short}} destination.

   ```sh
   ibmcloud en subscription-create \
     --instance-id ${EN_INSTANCE_GUID} \
     --name "rt-cspm-cos-sub" \
     --destination-id ${EN_DESTINATION_ID} \
     --topic-id ${EN_TOPIC_ID}
   ```
   {: pre}

## Set up the {{site.data.keyword.codeenginefull_notm}} log ingestion app
{: #cli-rt-cspm-codeengine}
{: step}

{{site.data.keyword.en_short}} archives notification payloads to {{site.data.keyword.cos_short}}, but nothing forwards them to {{site.data.keyword.sysdigsecure_short}} automatically. A {{site.data.keyword.codeengineshort}} app subscribes to {{site.data.keyword.cos_short}} bucket write events and forwards each new file to {{site.data.keyword.sysdigsecure_short}} for posture reconciliation. This step sets up the app and the IAM objects that it needs.

### Create a service ID and API key
{: #cli-rt-cspm-service-id}

The {{site.data.keyword.codeengineshort}} app uses a service ID and API key to authenticate when forwarding events to the {{site.data.keyword.sysdigsecure_short}} ingestion endpoint.

1. Create the Service ID.

   ```sh
   ibmcloud iam service-id-create send-rt-cspm-events-id \
     --description "Service ID for RT CSPM event forwarding"
   ```
   {: pre}

   Save the `ServiceId-xxx` value from the output.

   ```sh
   export SERVICE_ID="ServiceId-xxx"
   ```
   {: pre}

1. Create a service ID API key.

   ```sh
   ibmcloud iam service-api-key-create send-rt-cspm-events-key send-rt-cspm-events-id \
     --description "API key for RT CSPM Code Engine app"
   ```
   {: pre}

   Save the generated API key. It is only shown once.
   {: important}

   ```sh
   export SERVICE_API_KEY="API_KEY_FROM_OUTPUT"
   ```
   {: pre}

1. Grant the service ID Reader access to {{site.data.keyword.registrylong_notm}} so that {{site.data.keyword.codeengineshort}} can pull the app image.

   ```sh
   ibmcloud iam service-policy-create send-rt-cspm-events-id \
     --roles Reader \
     --service-name container-registry
   ```
   {: pre}

### Create a trusted profile
{: #cli-rt-cspm-trusted-profile}

A trusted profile grants the {{site.data.keyword.sysdigsecure_short}} instance and the {{site.data.keyword.codeengineshort}} app read access to the {{site.data.keyword.cos_short}} bucket without long-lived credentials.

1. Create the trusted profile.

   ```sh
   ibmcloud iam trusted-profile-create ibm-rt-cspm-wp-cos \
     --description "Trusted profile for Workload Protection interaction with COS bucket"
   ```
   {: pre}

   Save the profile ID from the output.

   ```sh
   export TRUSTED_PROFILE_ID="PROFILE_ID_FROM_OUTPUT"
   ```
   {: pre}

1. Assign a trust relationship for your {{site.data.keyword.sysdigsecure_short}} instance.

   ```sh
   ibmcloud iam trusted-profile-identity-create ibm-rt-cspm-wp-cos \
     --id ${WP_CRN} \
     --id-type CRN
   ```
   {: pre}

1. Assign a trust relationship for the service ID.

   ```sh
   ibmcloud iam trusted-profile-identity-create ibm-rt-cspm-wp-cos \
     --id ${SERVICE_ID} \
     --id-type serviceid
   ```
   {: pre}

1. Grant the trusted profile read access to the {{site.data.keyword.cos_short}} bucket.

   ```sh
   ibmcloud iam trusted-profile-policy-create ibm-rt-cspm-wp-cos \
     -r "Content Reader,Reader" \
     --service-name cloud-object-storage \
     --resource-type bucket \
     --resource ${COS_BUCKET_NAME}
   ```
   {: pre}

1. Grant the trusted profile Viewer access to the service ID.

   ```sh
   ibmcloud iam trusted-profile-policy-create ibm-rt-cspm-wp-cos \
     -r Viewer \
     --service-name iam-identity \
     --resource-type serviceid \
     --resource ${SERVICE_ID}
   ```
   {: pre}

### Create the {{site.data.keyword.codeengineshort}} project and secrets
{: #cli-rt-cspm-ce-secrets}

The {{site.data.keyword.codeengineshort}} project must exist in the same region as your {{site.data.keyword.cos_short}} bucket.

1. Create a {{site.data.keyword.codeengineshort}} project.

   ```sh
   ibmcloud ce project create --name rt-cspm-ce-project
   ```
   {: pre}

1. Create a secret to inject the service ID API key into the app.

   ```sh
   ibmcloud ce secret create \
     --name rt-cspm-secrets \
     --from-literal API_KEY=${SERVICE_API_KEY}
   ```
   {: pre}

1. Create a registry secret to allow {{site.data.keyword.codeengineshort}} to pull the app image from {{site.data.keyword.registrylong_notm}}.

   ```sh
   ibmcloud ce secret create \
     --name icr-secret \
     --format registry \
     --server icr.io \
     --username iamapikey \
     --password ${SERVICE_API_KEY} \
     --email noreply@rt-cspm-app.ibm.cloud
   ```
   {: pre}

### Create the {{site.data.keyword.codeengineshort}} app
{: #cli-rt-cspm-ce-app}

Deploy the notification app to {{site.data.keyword.codeengineshort}}, using the secrets and trusted profile you created to authenticate and forward findings to your {{site.data.keyword.sysdigsecure_short}} instance.

```sh
ibmcloud ce application create \
  --name "sccwp-rt-cspm-app" \
  --image icr.io/ext/sysdig/cdr-notification-app:latest \
  --min-scale 1 \
  --max-scale 10 \
  --cpu 0.125 \
  --memory 500M \
  --request-timeout 60 \
  --service-account default \
  --env TARGET_ACCOUNT_ID=${ACCOUNT_ID} \
  --env TRUSTED_PROFILE_ID=${TRUSTED_PROFILE_ID} \
  --env FORWARD_URL="https://${WP_ENDPOINT}/api/cloudingestion/webhooks/ibm/v1/${SERVICE_ID}" \
  --env-from-secret rt-cspm-secrets \
  --registry-secret icr-secret
```
{: pre}

### Connect the {{site.data.keyword.cos_short}} bucket to {{site.data.keyword.codeengineshort}}
{: #cli-rt-cspm-ce-cos-sub}

Grant {{site.data.keyword.codeengineshort}} permission to manage notifications on the {{site.data.keyword.cos_short}} instance, then create a subscription so the app is triggered each time {{site.data.keyword.en_short}} writes a new archive file to the bucket.

1. Create the authorization policy.

   ```sh
   ibmcloud iam authorization-policy-create codeengine cloud-object-storage \
     "Notifications Manager" \
     --source-service-instance-name rt-cspm-ce-project \
     --target-service-instance-name ${COS_INSTANCE_NAME}
   ```
   {: pre}

1. Create the {{site.data.keyword.cos_short}} event subscription.

   ```sh
   ibmcloud ce subscription cos create \
     --name rt-cspm-cos-sub \
     --bucket ${COS_BUCKET_NAME} \
     --destination sccwp-rt-cspm-app \
     --event-type write
   ```
   {: pre}

## Configure log ingestion in {{site.data.keyword.sysdigsecure_short}}
{: #cli-rt-cspm-wp-ingestion}
{: step}

Configure {{site.data.keyword.sysdigsecure_short}} to ingest log events from the {{site.data.keyword.cos_short}} bucket. This configuration tells {{site.data.keyword.sysdigsecure_short}} where to look for new event files and which trusted profile and service ID to use for authentication.

```sh
ibmcloud resource service-instance-update "${WP_INSTANCE_NAME}" \
  -p '{"enable_cdr": true, "target_cdr_accounts": [{"cdr_bucket_region": "'${COS_BUCKET_REGION}'", "cdr_bucket_name": "'${COS_BUCKET_NAME}'", "cdr_trusted_profile_id": "'${TRUSTED_PROFILE_ID}'", "cdr_service_id": "'${SERVICE_ID}'", "cdr_ingestion_url": "https://'${WP_ENDPOINT}'/api/cloudingestion/webhooks/ibm/v1/'${SERVICE_ID}'", "account_id": "'${ACCOUNT_ID}'"}]}' \
  -g Default
```
{: pre}

Despite the `enable_cdr` field name in the command, this step configures log ingestion. This shared capability enables both near real-time CSPM posture reconciliation and CDR threat detection. You are not required to use CDR threat detection to complete near real-time CSPM setup.
{: note}

## Enable real-time collection in {{site.data.keyword.appconfig_short}} by using the console
{: #cli-rt-cspm-enable-collection}
{: step}

The previous steps configure real-time collection in {{site.data.keyword.appconfig_short}}, but don't enable it. Enabling real-time collection is required for near real-time CSPM in {{site.data.keyword.sysdigsecure_short}}. Complete the following steps in the console.

1. In the {{site.data.keyword.cloud_notm}} console, go to the [Resource list](/resources).
1. Find your {{site.data.keyword.appconfig_short}} instance and click its name.
1. Click **Configuration aggregator**.
1. In the **Collection modes** section, turn on **Real-time collection**.

## Verify that near real-time CSPM is working
{: #cli-rt-cspm-verify}
{: step}

Confirm that the end-to-end pipeline is active by triggering a resource configuration change and verifying that the event flows through each stage.

1. Make a small, reversible configuration change. The following example adds a tag to your {{site.data.keyword.appconfig_short}} instance.

   ```sh
   ibmcloud resource tag-attach \
     --resource-id ${APP_CONFIG_CRN} \
     --tag-names "rt-cspm-test"
   ```
   {: pre}

1. Wait 2–3 minutes for {{site.data.keyword.atracker_short}} to capture the event and the pipeline to process it.

1. List objects in your {{site.data.keyword.cos_short}} bucket to confirm that a notification archive has arrived.

   ```sh
   ibmcloud cos config crn --crn "${COS_INSTANCE_CRN}" \
   ibmcloud cos objects --bucket "${COS_BUCKET_NAME}"
   ```
   {: pre}

   A new object appears in the bucket. {{site.data.keyword.en_short}} stores the archived notifications with a prefix that has the same name as the {{site.data.keyword.cos_short}} destination that you created earlier, `rt-cspm-cos-destination`.

   If no object appears after 5 minutes, verify that all three S2S authorization policies exist by running `ibmcloud iam authorization-policies`, and confirm that the {{site.data.keyword.en_short}} topic filter is `$.com.ibm.cloud.apprapp.config_aggregator.*`.

1. Wait 10–15 minutes after the object appears in the bucket for {{site.data.keyword.sysdigsecure_short}} to process the event.

1. In the {{site.data.keyword.cloud_notm}} console, click the **Navigation Menu** icon ![Navigation Menu icon](../icons/icon_hamburger.svg) **> Security > Compliance**, and then click the name of your instance of {{site.data.keyword.sysdigsecure_short}}.

1. Click **Open dashboard**.

1. Click **Inventory** to view the latest scan results. For more information, see [Resources](https://docs.sysdig.com/en/sysdig-secure/inventory-resources/){: external}.

1. Remove the test tag.

   ```sh
   ibmcloud resource tag-detach \
     --resource-id ${APP_CONFIG_CRN} \
     --tag-names "rt-cspm-test"
   ```
   {: pre}

## Next steps
{: #cli-rt-cspm-next-steps}

Near real-time CSPM is now active. {{site.data.keyword.sysdigsecure_short}} reconciles the posture of any resource that generates an {{site.data.keyword.atracker_short}} event, reducing the delay between a configuration change and its posture evaluation from hours to minutes.

If you enabled CDR, create a threat detection policy to detect and respond to suspicious activity in your {{site.data.keyword.cloud_notm}} environments. For more information, see [Creating {{site.data.keyword.cloud_notm}} threat detection policy](/docs/workload-protection?topic=workload-protection-cdr-about#cdr-policy).



## Troubleshooting
{: #cli-rt-cspm-troubleshooting}

If you run into problems while you complete this tutorial, see the following troubleshooting topics:

- [Why don't objects appear in my {{site.data.keyword.cos_short}} archive bucket after a resource change?](/docs/workload-protection?topic=workload-protection-ts-rt-cspm-no-cos-objects)
- [Why does creating the {{site.data.keyword.en_short}} {{site.data.keyword.cos_short}} destination fail with `s2s_auth_invalid`?](/docs/workload-protection?topic=workload-protection-ts-rt-cspm-s2s-auth-invalid)
- [Why does creating the {{site.data.keyword.atracker_short}} target fail with an authorization error?](/docs/workload-protection?topic=workload-protection-ts-rt-cspm-atracker-target-auth)
- [Why don't findings appear in {{site.data.keyword.sysdigsecure_short}} when objects are in my {{site.data.keyword.cos_short}} bucket?](/docs/workload-protection?topic=workload-protection-ts-rt-cspm-no-findings)
