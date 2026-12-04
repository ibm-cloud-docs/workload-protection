---

copyright:
  years: 2026
lastupdated: "2026-12-04"

keywords: near real-time CSPM, RT CSPM, Activity Tracker target, atracker, app_config target, authorization error, App Config, workload protection

subcollection: workload-protection

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Why does creating the {{site.data.keyword.atracker_short}} target fail with an authorization error?
{: #ts-rt-cspm-atracker-target-auth}
{: troubleshoot}
{: support}

Resolve the authorization error that occurs when you create the {{site.data.keyword.atracker_short}} target for {{site.data.keyword.appconfig_full}} while you enable near real-time cloud security posture management (CSPM).
{: shortdesc}

You followed the tutorial [Enabling near real-time cloud security posture management (CSPM)](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2). When you create the `app_config` {{site.data.keyword.atracker_short}} target, the command fails with an authorization error.
{: tsSymptoms}

The {{site.data.keyword.atracker_short}} to {{site.data.keyword.appconfig_short}} service-to-service (S2S) authorization policy might not have propagated yet. If you create the target before the policy is active, the target creation fails.
{: tsCauses}

To resolve this issue, complete the following steps:
{: tsResolve}

1. Verify that the {{site.data.keyword.atracker_short}} to {{site.data.keyword.appconfig_short}} authorization policy exists.

   ```sh
   ibmcloud iam authorization-policies
   ```
   {: pre}

   If the policy is missing, [create the {{site.data.keyword.atracker_short}} to {{site.data.keyword.appconfig_short}} authorization policy](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2#cli-rt-cspm-iam-atracker-appconfig).

1. Wait 2 minutes after the policy is created so that it can propagate.

1. Create the target again by following [Create the {{site.data.keyword.atracker_short}} targets and routes](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2#cli-rt-cspm-at-target-route).
