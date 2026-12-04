---

copyright:
  years: 2026
lastupdated: "2026-12-04"

keywords: near real-time CSPM, RT CSPM, s2s_auth_invalid, Event Notifications, COS destination, authorization policy, Object Writer, Reader, workload protection

subcollection: workload-protection

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Why does creating the {{site.data.keyword.en_short}} {{site.data.keyword.cos_short}} destination fail with `s2s_auth_invalid`?
{: #ts-rt-cspm-s2s-auth-invalid}
{: troubleshoot}
{: support}

Resolve the `s2s_auth_invalid` error that occurs when you create the {{site.data.keyword.en_full}} {{site.data.keyword.cos_full_notm}} destination while you enable near real-time cloud security posture management (CSPM).
{: shortdesc}

You followed the tutorial [Enabling near real-time cloud security posture management (CSPM)](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2). When you create the {{site.data.keyword.cos_short}} destination in {{site.data.keyword.en_short}}, the command fails with the following error:
{: tsSymptoms}

> s2s_auth_invalid

The error might occur for one of the following reasons:
{: tsCauses}

- The {{site.data.keyword.en_short}} to {{site.data.keyword.cos_short}} authorization policy was created recently and hasn't propagated yet.
- The authorization policy doesn't include both the Object Writer and Reader roles. If the policy includes only Object Writer, destination creation fails.

To resolve this issue, complete the following steps:
{: tsResolve}

1. Verify that the {{site.data.keyword.en_short}} to {{site.data.keyword.cos_short}} authorization policy exists and includes both the Object Writer and Reader roles.

   ```sh
   ibmcloud iam authorization-policies
   ```
   {: pre}

   If the policy is missing or doesn't include both roles, create or correct it by following [Create the {{site.data.keyword.en_short}} IAM authorization policy for {{site.data.keyword.cos_short}}](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2#cli-rt-cspm-iam-en-cos).

1. Wait at least 90 seconds after the policy is created or corrected so that it can propagate.

1. Retry the creating the destination by following [Create the {{site.data.keyword.en_short}} topic, destination, and subscription](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2#cli-rt-cspm-en-pipeline).
