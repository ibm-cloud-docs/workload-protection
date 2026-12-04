---

copyright:
  years: 2026
lastupdated: "2026-12-04"

keywords: near real-time CSPM, RT CSPM, no objects in COS bucket, Event Notifications archive, authorization policy, topic filter, workload protection

subcollection: workload-protection

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Why don't objects appear in my {{site.data.keyword.cos_short}} bucket after a resource change?
{: #ts-rt-cspm-no-cos-objects}
{: troubleshoot}
{: support}

Resolve the issue where no objects appear in your {{site.data.keyword.cos_full_notm}} bucket after a resource change after you enabled near real-time cloud security posture management (CSPM).
{: shortdesc}

You followed the tutorial [Enabling near real-time cloud security posture management (CSPM)](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2). After you make a resource configuration change, such as adding a tag to your {{site.data.keyword.appconfig_short}} instance, no new objects appear in the {{site.data.keyword.cos_short}} archive bucket, even after waiting 5 minutes.
{: tsSymptoms}

Events flow from {{site.data.keyword.atracker_short}} to {{site.data.keyword.appconfig_short}}, then to {{site.data.keyword.en_full}}, and finally to {{site.data.keyword.cos_short}}. The flow might be interrupted for one of the following reasons:
{: tsCauses}

- One or more of the service-to-service (S2S) authorization policies is missing: {{site.data.keyword.atracker_short}} to {{site.data.keyword.appconfig_short}}, {{site.data.keyword.appconfig_short}} to {{site.data.keyword.en_short}}, or {{site.data.keyword.en_short}} to {{site.data.keyword.cos_short}}.
- The {{site.data.keyword.en_short}} topic filter doesn't match the events that the {{site.data.keyword.appconfig_short}} configuration aggregator emits.

To resolve this issue, complete the following steps:
{: tsResolve}

1. List the authorization policies in your account.

   ```sh
   ibmcloud iam authorization-policies
   ```
   {: pre}

1. Confirm that all three of the following policies are present:

   - {{site.data.keyword.atracker_short}} to {{site.data.keyword.appconfig_short}}
   - {{site.data.keyword.appconfig_short}} to {{site.data.keyword.en_short}}
   - {{site.data.keyword.en_short}} to {{site.data.keyword.cos_short}}

   If a policy is missing, create it by using the command in the corresponding tutorial step:

   - [Create the {{site.data.keyword.atracker_short}} to {{site.data.keyword.appconfig_short}} authorization policy](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2#cli-rt-cspm-iam-atracker-appconfig)
   - [Integrate {{site.data.keyword.appconfig_short}} with {{site.data.keyword.en_short}}](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2#cli-rt-cspm-appconfig-en-integration)
   - [Create the {{site.data.keyword.en_short}} IAM authorization policy for {{site.data.keyword.cos_short}}](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2#cli-rt-cspm-iam-en-cos)

1. Confirm that the {{site.data.keyword.en_short}} topic filter matches `$.com.ibm.cloud.apprapp.config_aggregator.*`. If the filter is different, correct it by [creating the {{site.data.keyword.en_short}} topic, destination, and subscription](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2#cli-rt-cspm-en-pipeline).

1. Make another small, reversible configuration change, wait 2-3 minutes, and then list the objects in your bucket.

   ```sh
   ibmcloud cos objects --bucket ${COS_BUCKET_NAME}
   ```
   {: pre}

For more information about verifying the pipeline, see [Verify that near real-time CSPM is working](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2#cli-rt-cspm-verify).
