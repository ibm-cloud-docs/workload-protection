---

copyright:
  years: 2026
lastupdated: "2026-12-11"

keywords: IBM Cloud workload protection FAQ, CSPM controls, context-based restrictions, CBR, multifactor authentication, MFA, endpoints_restricted, control parameters, config_v2

subcollection: workload-protection

content-type: faq

---

{{site.data.keyword.attribute-definition-list}}

# FAQ for CBR and MFA controls in {{site.data.keyword.sysdigsecure_short}}
{: #faq-cbr-mfa}

Get answers about how context-based restrictions (CBR) and multifactor authentication (MFA) affect {{site.data.keyword.sysdigsecure_short}} control results and parameters.
{: shortdesc}

Several controls check whether {{site.data.keyword.cloud_notm}} resources are protected by CBR and MFA. The following questions answer common questions about how these controls evaluate your configuration and how to set their parameters. For other questions about {{site.data.keyword.sysdigsecure_short}}, see the [general FAQ](/docs/workload-protection?topic=workload-protection-workload-protection-faq).

## Why does a CBR control fail when my parameter includes every IP address?
{: #faq-cbr-control-fails}
{: faq}

The context-based restrictions (CBR) controls do not evaluate your CBR rules. Instead, they read the `endpoints_restricted` value that {{site.data.keyword.appconfig_short}} reports for the resource, and then compare the allowed IP addresses in the rule with the IP addresses in your parameter. If {{site.data.keyword.appconfig_short}} reports the endpoints as not restricted, the control fails regardless of the parameter value.

{{site.data.keyword.sysdigsecure_short}} does not read a separate multifactor authentication (MFA) setting. However, MFA is one of the conditions that determine the `endpoints_restricted` value. For more information about parameters, go to [Configuring {{site.data.keyword.sysdigsecure_short}} control parameters](/docs/workload-protection?topic=workload-protection-cspm-configure-control).

## When does {{site.data.keyword.appconfig_short}} report the endpoints as restricted?
{: #faq-cbr-endpoints-restricted}
{: faq}

{{site.data.keyword.appconfig_short}} reads the combined rule data that the CBR API returns. It does not evaluate contexts one by one. The `endpoints_restricted` value is `true` when all of the following conditions are met:

- The rule covers the public endpoint.
- At least one public context has MFA and its own network zone, for example, your corporate or VPN IP range. An MFA context that has no network zone does not count.
- A private side exists. The private side is either a private endpoint context or a network zone context that has no endpoint type.

Service reference zones and VPC zones are read in the same way as IP range zones.

## Which CBR configurations pass?
{: #faq-cbr-passing-configurations}
{: faq}

More than one layout of the same rule results in `endpoints_restricted = true`:

Layout A: Network zone and MFA in one context
:   The context has MFA and a network zone. The context has no endpoint type, or it covers both the public and private endpoints.

Layout B: Network zones in separate contexts (recommended)
:   One public context has MFA and its own network zone. The {{site.data.keyword.appconfig_short}} service reference is in another context that does not require MFA. For example:

    - Context 1: Public endpoint, MFA, and a corporate or VPN IP zone.
    - Context 2: Private endpoint, {{site.data.keyword.appconfig_short}} zone, and no MFA.

The following configurations result in `endpoints_restricted = false`:

- A public MFA context that has no network zone, even if another context contains the {{site.data.keyword.appconfig_short}} zone and the private endpoint.
- A rule that covers only the public endpoint, even with MFA and IP addresses. This includes Layout A when its single context is public only.
- A public endpoint rule that has a network zone but no MFA context.

{{site.data.keyword.appconfig_short}} also reports the endpoints as restricted for the following configurations, when all the parts are in a single context of the rule:

| MFA | Endpoint type | Network zone | {{site.data.keyword.appconfig_short}} service reference |
|---|---|---|---|
| Yes | None | IP addresses | With or without |
| Yes | Public | IP addresses | Yes |
| Yes | Public and private | IP addresses | Yes |
| Yes | Private | IP addresses | Yes |
| No | Private | One or more zones with IP addresses | Yes (1) |
| Yes | None | {{site.data.keyword.appconfig_short}} service reference only | Yes |
| Yes | Public and private | {{site.data.keyword.appconfig_short}} service reference only | Yes |
| Yes | Private | With or without | Not applicable |
| No | Private | None | Not applicable (2) |
{: caption="CBR configurations that are reported as restricted" caption-side="bottom"}

1. This configuration can work for {{site.data.keyword.containershort}}. If you select only the private endpoint, you cannot add {{site.data.keyword.appconfig_short}} as a service reference, and {{site.data.keyword.appconfig_short}} cannot collect the data.
2. The {{site.data.keyword.keymanagementserviceshort}} Single Tenant and {{site.data.keyword.sysdigsecure_short}} controls that check whether a resource can be accessed only through a private endpoint also require the rule to allow at least one private IP address.

Some "CBR enforced" controls also pass when the instance itself allows private access only, regardless of the IP addresses that the CBR rule allows. For these controls, entry 1 of the parameter must still be `cbr`. The following conditions apply:

- Databases, {{site.data.keyword.hscrypto}}, {{site.data.keyword.keymanagementserviceshort}}, and Event Notifications: The public endpoint is disabled on the instance.
- {{site.data.keyword.containershort}}: The public service endpoint of the cluster is disabled.
- Event Streams and Messages for RabbitMQ: The private endpoint is enabled on the instance.
- {{site.data.keyword.secrets-manager_short}}: The instance is set to private only.

## Are there known issues with CBR controls for specific services?
{: #faq-cbr-known-issues}
{: faq}

Yes. The following known issues exist:

- **{{site.data.keyword.cos_full_notm}}**: The "CBR enforced" controls currently pass whenever the CBR rule includes a VPC or service reference zone, such as {{site.data.keyword.appconfig_short}}, regardless of the MFA and IP address settings.
- **{{site.data.keyword.bpshort}} (workspace)**: In `config_v2`, the CBR data is on the {{site.data.keyword.bpshort}} instance and not on the workspace. As a result, the workspace CBR controls have nothing to evaluate. Use the {{site.data.keyword.bpshort}} instance controls instead.

## Where do I put the {{site.data.keyword.appconfig_short}} service reference in a CBR rule?
{: #faq-cbr-appconfig-reference}
{: faq}

When you have a choice, put the {{site.data.keyword.appconfig_short}} service reference in a context that does not require MFA (Layout B). {{site.data.keyword.appconfig_short}} collects the data by using service-to-service calls, and nonhuman identities cannot satisfy MFA. A context that requires MFA might not admit these calls. If data collection is blocked, the stored configuration becomes outdated, and the controls can fail based on old data.

## Does the MFA setting in a CBR rule depend on the MFA setting of my account?
{: #faq-cbr-mfa-account}
{: faq}

No. The two settings are separate. A CBR rule has its own MFA setting. If you select **Account default MFA** in the rule, the rule follows the MFA level of the account.

The following MFA controls are also separate from CBR:

- **Check whether multifactor authentication (MFA) is enabled at the account level** checks the account login setting in {{site.data.keyword.iamshort}} (**Manage** > **Access (IAM)** > **Settings** > **Account login**). The CBR controls do not read this setting.
- **Check whether App ID multifactor authentication (MFA) is enabled for Cloud Directory users** checks the MFA setting of {{site.data.keyword.appid_short_notm}} Cloud Directory. Neither the account setting nor a CBR rule changes the result of this control.

If you use an external identity provider with MFA, you must also enable {{site.data.keyword.cloud_notm}} native MFA.

## What do I enter in the parameter for CBR controls?
{: #faq-cbr-parameter-format}
{: faq}

The parameter format depends on the control:

| Controls | Format | Example |
|---|---|---|
| "Can be accessed only through a private endpoint ... and public allowed IPs with MFA enabled" (VPC services, DNS Services, IAM access groups, IAM access management, User Management, {{site.data.keyword.tg_short}}, {{site.data.keyword.dl_short}}, and others; family P2) | One entry with all IP addresses separated by commas | `203.0.113.10/32,198.51.100.0/24` |
| "CBR enforced" (Databases, {{site.data.keyword.containershort}}, {{site.data.keyword.hscrypto}}, {{site.data.keyword.cos_full_notm}}, Event Notifications, Event Streams, {{site.data.keyword.keymanagementserviceshort}}, {{site.data.keyword.secrets-manager_short}}, Messages for RabbitMQ; family P3) | Entry 1 is exactly `cbr`. Entry 2 contains all IP addresses separated by commas. | `cbr`, `203.0.113.10/32,198.51.100.0/24` |
| {{site.data.keyword.bpshort}} | One entry with all IP addresses separated by commas | `203.0.113.10,198.51.100.0/24` |
| IAM identities, {{site.data.keyword.atracker_short}}, Cloud Logs, {{site.data.keyword.keymanagementserviceshort}} Single Tenant, {{site.data.keyword.sysdigsecure_short}} | One IP address per entry | `192.0.2.0/24`, `198.51.100.10` |
{: caption="Parameter formats for CBR controls" caption-side="bottom"}

Keep the following points in mind:

- Include every IP address that the rule allows, both private and public. For some services, {{site.data.keyword.sysdigsecure_short}} receives the private and public allow lists together. Extra entries never cause a control to fail.
- IP addresses are compared as exact text. For example, `10.0.0.0/8` does not cover `10.20.0.0/16`.
- For the "CBR enforced" controls, an empty parameter always fails.
- If the rule allows no IP addresses, the IP address check passes regardless of the parameter value.

## Why do {{site.data.keyword.containershort}} controls fail when the network zone has a public IP address?
{: #faq-cbr-kubernetes-public-ip}
{: faq}

For **All Service APIs**, {{site.data.keyword.containershort}} does not support MFA in CBR. MFA is supported only for the **Management APIs**. A rule for All Service APIs whose network zone allows public IP addresses is therefore reported as not restricted. No CBR configuration changes this result. The control also passes when the public service endpoint of the cluster is disabled.

## Do the wildcard and wide-flow controls depend on MFA?
{: #faq-cbr-wildcard-controls}
{: faq}

No. These controls read the wildcard flags and the netmask length that {{site.data.keyword.appconfig_short}} reports for the allow lists of the rule. {{site.data.keyword.appconfig_short}} reads them from the CBR rule and its network zones and does not add CIDRs of its own. A flagged wildcard, such as `0.0.0.0/0`, comes from a zone in the rule.

The parameter sets the minimum prefix length. With the default value of `0`, only the wildcard check applies.

## The config and config_v2 blocks of a resource show different values. Which block is used?
{: #faq-cbr-config-blocks}
{: faq}

{{site.data.keyword.sysdigsecure_short}} stores both blocks as {{site.data.keyword.appconfig_short}} sends them. The block that a control reads depends on the control:

| Controls | Block that is read |
|---|---|
| "Only through a private endpoint ... and public allowed IPs" (P2), Databases "CBR enforced", {{site.data.keyword.bpshort}} instance | `config_v2` when it is present, otherwise `config` |
| "CBR enforced" controls for {{site.data.keyword.cos_full_notm}}, watsonx project buckets, {{site.data.keyword.hscrypto}}, Event Notifications, Event Streams, {{site.data.keyword.keymanagementserviceshort}}, {{site.data.keyword.containershort}}, {{site.data.keyword.secrets-manager_short}}, and Messages for RabbitMQ; IAM identities, {{site.data.keyword.atracker_short}}, Cloud Logs | `config` |
| {{site.data.keyword.keymanagementserviceshort}} Single Tenant, {{site.data.keyword.bpshort}} workspace, {{site.data.keyword.sysdigsecure_short}} | `config_v2` |
{: caption="Configuration block that each control reads" caption-side="bottom"}

{{site.data.keyword.appconfig_short}} collects both blocks on the same schedule. If the blocks disagree for a resource, send the details that are listed in [What information do I send to support when a control still fails?](#faq-cbr-support-info) to {{site.data.keyword.IBM_notm}} Support.

## What information do I send to support when a control still fails?
{: #faq-cbr-support-info}
{: faq}

If a CBR or MFA control still fails after you review your configuration, open a support case and include the following information:

- The CRN of the {{site.data.keyword.appconfig_short}} instance where the configuration aggregator is enabled.
- The CRN of the resource that fails.
- The CBR rule ID, the rule, and its network zones. Screenshots are acceptable.
- The `config` and `config_v2` output for the resource, with the last refreshed time.
