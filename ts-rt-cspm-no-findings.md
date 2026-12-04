---

copyright:
  years: 2026
lastupdated: "2026-12-04"

keywords: near real-time CSPM, RT CSPM, no findings, Code Engine, log ingestion, COS event subscription, cdr_ingestion_url, workload protection

subcollection: workload-protection

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Why don't findings appear in {{site.data.keyword.sysdigsecure_short}} when objects are in my {{site.data.keyword.cos_short}} bucket?
{: #ts-rt-cspm-no-findings}
{: troubleshoot}
{: support}

Resolve the issue where objects appear in your {{site.data.keyword.cos_full_notm}} bucket but no findings appear in {{site.data.keyword.sysdigsecure_full_notm}} after you enable near real-time cloud security posture management (CSPM).
{: shortdesc}

You followed the tutorial [Enabling near real-time cloud security posture management (CSPM)](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2). After a resource change, new objects appear in the {{site.data.keyword.cos_short}} archive bucket, but {{site.data.keyword.sysdigsecure_short}} doesn't show findings for the changed resource.
{: tsSymptoms}

A {{site.data.keyword.codeengineshort}} app forwards each new {{site.data.keyword.cos_short}} object to {{site.data.keyword.sysdigsecure_short}}. The forwarding might fail for one of the following reasons:
{: tsCauses}

- The {{site.data.keyword.codeengineshort}} app isn't running.
- The {{site.data.keyword.cos_short}} event subscription isn't active, so the app isn't triggered when new objects are written to the bucket.
- The log ingestion configuration on the {{site.data.keyword.sysdigsecure_short}} instance contains values that don't match the resources that you created, such as `cdr_bucket_name`, `cdr_trusted_profile_id`, or `cdr_ingestion_url`.

To resolve this issue, complete the following steps:
{: tsResolve}

1. Check that the {{site.data.keyword.codeengineshort}} app is running.

   ```sh
   ibmcloud ce application get --name sccwp-rt-cspm-app
   ```
   {: pre}

1. Check that the {{site.data.keyword.cos_short}} event subscription is active.

   ```sh
   ibmcloud ce subscription cos get --name rt-cspm-cos-sub
   ```
   {: pre}

1. Verify the log ingestion configuration on your {{site.data.keyword.sysdigsecure_short}} instance. In the `ibmcloud resource service-instance-update` command that you ran, confirm that the `cdr_bucket_name`, `cdr_trusted_profile_id`, and `cdr_ingestion_url` values match the bucket, trusted profile, and endpoint that you created. To correct the values, run the command again. For more information, see [Configure log ingestion in {{site.data.keyword.sysdigsecure_short}}](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2#cli-rt-cspm-wp-ingestion).

1. Make another small, reversible configuration change, and then check {{site.data.keyword.sysdigsecure_short}} for the updated findings. For more information, see [Verify that near real-time CSPM is working](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2#cli-rt-cspm-verify).
