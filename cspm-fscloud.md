---

copyright:
  years:  2023, 2026
lastupdated: "2026-12-11"

keywords: IBM Cloud Framework for Financial Services, financial services policy, change log, posture controls, workload protection

subcollection: workload-protection

---

{{site.data.keyword.attribute-definition-list}}

# {{site.data.keyword.cloud_notm}} Framework for Financial Services policy change log
{: #financial-services}

Review the change log for the {{site.data.keyword.cloud_notm}} Framework for Financial Services policy in {{site.data.keyword.sysdigsecure_short}}, including new and updated security controls.
{: shortdesc}

The change log lists changes that were made, ordered by the version number.

When controls are edited, removed from, or added to this policy in a way that is not compatible with the current version, a new minor version is released. To take advantage of the changes in a new version, [link the new policy to your zone](https://docs.sysdig.com/en/sysdig-secure/manage_posture_policies/#link-the-policy-to-a-zone){: external}.

## Version 2.0 v3.0
{: #version-2-v3}

The following changes were made to the {{site.data.keyword.cloud_notm}} Framework for Financial Services 2.0 v3.0 policy compared to the {{site.data.keyword.cloud_notm}} Framework for Financial Services 2.0 v2.0 policy.

### Added posture controls
{: #version-2-v3-added}

The following {{site.data.keyword.cloud_notm}} posture controls were added to the policy.

| Posture control | Associated requirement(s) | Action |
|---|---|---|
| HTTPS listeners of VPC Application Load Balancers use Secrets Manager certificates | SC-8, SC-8(1) | Use a {{site.data.keyword.secrets-manager_short}} certificate on every HTTPS listener of a VPC Application Load Balancer. |
| VPC security groups and VPC network ACLs don't allow inbound traffic from 0.0.0.0/0 to restricted ports (parameter: restricted ports) | AC-4, SC-7(a), CM-7(b) | Remove the inbound rules that allow 0.0.0.0/0 to a restricted port, or adjust the port list in the control parameter. Ports 22 and 3389 are also checked by the SSH and RDP controls, so one rule can fail more than one control. |
| Secrets Manager secrets, arbitrary secrets and user credentials are not expired or about to expire (parameter: warning period in days, default 30) | IA-5(f) | Rotate or renew the secret before the warning period, or turn on automatic rotation. Destroyed and deactivated secrets pass. |
| No public VPC load balancers, except in exempted VPCs (parameter: exempted VPCs, one VPC ID or CRN per entry, empty by default) | AC-4, CM-7(a), SC-7(4)(a), SC-7(5) | Make the public load balancers private, or add their VPC to the exemption list. With an empty list, every public load balancer fails, so fill in the list first. The list applies in every policy that has the control. |
{: caption="Posture controls added in version 2.0 v3.0 of the {{site.data.keyword.cloud_notm}} Framework for Financial Services policy" caption-side="bottom"}

### Updated posture controls
{: #version-2-v3-updated}

The associated requirements of the following posture controls were updated with enhanced validation logic. Because these controls are not versioned, the updated controls apply across all policy versions. As a result, evaluation outcomes for existing policies may change. The previous implementation did not adequately handle all supported use cases; the updated logic addresses these gaps and provides more accurate and comprehensive control evaluation.

| Posture control | Associated requirement(s) | Action |
|---|---|---|
| KYOK and BYOK encryption (Block Storage, Cloud Object Storage, VSI boot and data volumes, Databases) | The controls now read the key type that {{site.data.keyword.cloud_notm}} reports. A {{site.data.keyword.keymanagementserviceshort}} Dedicated key counts as KYOK: it passes the KYOK controls and no longer passes the BYOK ones, the same as an {{site.data.keyword.hscrypto}} key today. | Nothing, if your keys are already the type the control asks for. If a resource used a {{site.data.keyword.keymanagementserviceshort}} Dedicated key to pass a BYOK control, it now fails that control. |
| Secrets Manager can be accessed only through a private endpoint (CBR or service) and allowed IPs | The control now reads the private-only setting where {{site.data.keyword.cloud_notm}} reports it. An instance with an enforced CBR rule (`cbr` in the first entry) that is also set to private-only now passes, whatever IP addresses the rule allows. | Nothing. Instances that failed for this reason now pass. |
| Key Protect can be accessed only through a private endpoint (CBR or service) and allowed IPs (FS 2.0 v2.0 and v3.0) | The IP check was inverted, and every entry after the first was read as one IP. It now works like the other CBR controls: every IP that the CBR rule allows must be in the second entry of the parameter, separated by commas. | If your CBR rule allows IP addresses, put them in the second entry of the parameter (`cbr` first, then the IPs). With `cbr` alone, an instance whose rule allows IPs now fails. |
| Schematics can be accessed only through a private endpoint (CBR or service) and allowed IPs; Schematics has no wildcards and wide flows in the CBR allow lists | Both controls now evaluate the CBR data of the {{site.data.keyword.bpshort}} instance. Before, they passed every instance without checking it. | The first control works like the other CBR controls with allowed IPs. It passes when {{site.data.keyword.cloud_notm}} reports the endpoints as restricted and every public IP address that the rule allows is in the parameter. With an empty parameter, a rule that allows public IP addresses fails, so list them. Fix any wildcard or wide flow that the second control reports. |
{: caption="Posture controls updated in version 2.0 v3.0 of the {{site.data.keyword.cloud_notm}} Framework for Financial Services policy" caption-side="bottom"}

The documentation for CBR and MFA controls has been updated to provide greater transparency into the control evaluation process. The revised guidance includes a new FAQ that documents the configurations and scenarios that satisfy the control requirements. These changes are limited to documentation and user-facing messaging; the underlying control logic remains unchanged. Consequently, no evaluation results or compliance outcomes are affected. see [How do context-based restrictions (CBR) and multifactor authentication (MFA) affect control results?](/docs/workload-protection?topic=workload-protection-workload-protection-faq#faq-cbr-mfa).
{: note}

## Version 2.0 v2.0
{: #version-2-v2}

The following changes were made to the {{site.data.keyword.cloud_notm}} Framework for Financial Services 2.0 v2.0 policy compared to the {{site.data.keyword.cloud_notm}} Framework for Financial Services 2.0 policy.

The {{site.data.keyword.cloud_notm}} Framework for Financial Services 2.0 v2.0 policy contains 418 unique posture controls, an increase of 170 controls compared to the 248 unique controls in the {{site.data.keyword.cloud_notm}} Framework for Financial Services 2.0 policy.
{: note}

The {{site.data.keyword.cloud_notm}} Framework for Financial Services 2.0 v2.0 policy includes 24 Kubernetes and Docker posture controls that evaluate your workloads. If you use {{site.data.keyword.containershort_notm}} or {{site.data.keyword.redhat_openshift_notm}} clusters, you must install the {{site.data.keyword.sysdigsecure_short}} agent in your clusters to evaluate these controls. For more information, see [Deploying the agent on Kubernetes clusters](/docs/workload-protection?topic=workload-protection-agent-deploy-kube-helm) and [Deploying the agent on {{site.data.keyword.redhat_openshift_notm}} clusters](/docs/workload-protection?topic=workload-protection-agent-deploy-openshift-helm).
{: important}

### Added posture controls
{: #version-2-v2-added}

The following {{site.data.keyword.cloud_notm}} posture controls were added to the policy.

| Posture control | Associated requirement(s) |
|---|---|
| Check that Cloud Logs is configured to collect global events generated by IBM Cloud services from the appropriate locations | AC-16(e) |
| Check that there is an Activity Tracker hosted event search defined in each region to collect location-based events | SI-4(2) |
| Check whether a support role has been assigned in IAM to manage cases in the IBM Cloud Support Center | ESA-2 |
| Check whether Access Policy does not grant full Key Protect:* permissions to non-dedicated users/groups/serviceIds | AC-6(2) |
| Check whether Access Policy grants full Hyper Protect Crypto Services permissions only to desired users/groups/serviceIds | AC-6(1)(a) |
| Check whether Access Policy grants full Key Protect:* permissions only to desired users/groups/serviceIds | AC-6(1)(a) |
| Check whether all encryption root key material is imported into Key Protect using an import token | SC-12(2) |
| Check whether all users originate from federation | AC-2(1), AC-2(l) |
| Check whether an Account has Direct Link enabled following your company policy | AC-4(21), SC-7(a) |
| Check whether an IBM Cloud Logs instance is available across all provisioned resource regions | SI-4(2) |
| Check whether an inactive user account has not been suspended | AC-2(2), AC-2(3)(d), AC-2(f) |
| Check whether API keys are not created in IAM during the initial setup of IAM users | AC-2(f) |
| Check whether App ID Cloud Directory password expiration policy is enabled | IA-5(f) |
| Check whether auditing is enabled in the account | AU-12(a), SI-4(5) |
| Check whether Backup for VPC can be accessed only through a private endpoint (Context-based restrictions or service) | CP-9(d) |
| Check whether block storage for VPC is enabled with IBM Cloud Monitoring | CA-7(a) |
| Check whether Cloud Internet Services (CIS) has DDoS protection enabled | SC-5(a) |
| Check whether Cloud Internet Services (CIS) has web application firewall enabled | AC-4(4), SC-5(b), SI-3(a) |
| Check whether Cloud Object Storage buckets are enabled with IBM Cloud Monitoring | CA-7(a) |
| Check whether Cloud Object Storage is enabled with encryption | CP-6(b) |
| Check whether Container Registry is enabled with IBM Cloud Monitoring | CA-7(a) |
| Check whether data retention for audit events | AU-11, CM-3(e) |
| Check whether Databases for Elasticsearch backups are enabled with customer-managed encryption | CP-6(b) |
| Check whether Databases for Elasticsearch version is up-to-date | SI-2(c) |
| Check whether Databases for etcd version is up-to-date | SI-2(c) |
| Check whether Databases for MongoDB version is up-to-date | SI-2(c) |
| Check whether Databases for PostgreSQL backups are enabled with customer-managed encryption | CP-6(b) |
| Check whether Databases for PostgreSQL version is up-to-date | SI-2(c) |
| Check whether Databases for Redis backups are enabled with customer-managed encryption | CP-6(b) |
| Check whether Databases for Redis is enabled with backup encryption | CP-9(d) |
| Check whether Databases for Redis version is up-to-date | SI-2(c) |
| Check whether Direct Link (2.0) allows no cross account connection approvals at the account level | AC-20(b), SC-7(4)(f) |
| Check whether dual authorization for deletion of all keys in a Key Protect instance is enabled | SC-12 |
| Check whether dual authorization for deletion of all keys in a Key Protect Single Tenant instance is enabled | SC-12 |
| Check whether Event Notifications is configured for each of the supported Services | SI-4(g) |
| Check whether IAM access groups can be accessed only through a private endpoint (Context-based restrictions or service) | SC-7(4)(f) |
| Check whether IAM access management can be accessed only through a private endpoint (Context-based restrictions or service) | SC-7(4)(f) |
| Check whether IAM identities can be accessed only through a private endpoint (Context-based restrictions or service) | SC-7(4)(f) |
| Check whether IAM users have classic infrastructure access | AC-6 |
| Check whether IBM Activity Tracker Event Routing Route is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Activity Tracker Event Routing Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Activity Tracker Event Routing Target is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Activity Tracker logs are encrypted at rest | SC-28 |
| Check whether IBM Activity Tracker trails are integrated with LogDNA logs | AU-6(1) |
| Check whether IBM App Id Cloud Directory Advanced Password Policy is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM App Id Cloud Directory Configuration is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM App Id Cloud Directory Custom Email Dispatcher Configuration is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM App Id Redirect Uri is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Billing Account Trait is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Catalog Management Account Settings is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Activity Tracker Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Catalog is configured with limited provider options | AC-20(b) |
| Check whether IBM Cloud File Storage Instance is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Logs Alert is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Logs Data Access Rule is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Logs Enrichment is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Logs Events To Metrics is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Logs Instance is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Logs Instance is using a bucket for long term storage or search | AU-9(2) |
| Check whether IBM Cloud Logs instance log retention is set to at least # days | AU-11, CM-3(e), SI-12 |
| Check whether IBM Cloud Logs Outgoing Webhook is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Logs Policy is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Logs Router Tenant is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Logs Rule Group is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Logs Stream is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Logs View is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Object Storage Bucket is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Cloud Shell Account Settings is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Code Engine Project is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Container Registry Image is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Container Registry Namespace is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Container Registry Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Direct Link Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Event Notifications Source is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Hyper Protect Crypto Services Key is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM IAM Access Groups Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM IAM Access Management Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM IAM Access Policy is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM IAM Identity Service Account Settings is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM IAM Identity Service APIKEY is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM IAM Identity Service CBR Resource is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Iam Identity Service Global Catalog Resource is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM IAM Identity Service Id is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Iam Identity Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM IAM Role is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Internet Services Zone is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Key Protect Key is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Key Protect key is rotated as appropriate | SC-12 |
| Check whether IBM Kubernetes Service Openshift Cluster is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Kubernetes Service Secret is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Kubernetes Service Worker is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Load Balancer Listener For VPC Instance is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Load Balancer Listener Policy For VPC Instance is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Load Balancer Pool For VPC Instance is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Log Analysis instance log retention is set to at least # days | AU-11, SI-12 |
| Check whether IBM Log Analysis Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Network ACL Rule is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM PowerVS Instance is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM PowerVS Network Address Group is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM PowerVS Network Instance is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM PowerVS Network Interface is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM PowerVS Network is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM PowerVS Network Security Group is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM PowerVS Volume is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM PowerVS Workspace is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM resources are provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Secrets Manager Secret Group is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Secrets Manager Secret is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Security Group For VPC Rule is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Transit Gateway Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM User Management Owner is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM User Management Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM User Management User is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Virtual Private Cloud Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM VPN For VPC Connection is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM VPN For VPC Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Watson Machine Learning Project is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBM Watson Machine Learning Service is provisioned in allowed region | CM-7(a), SC-7(5), SC-7(a) |
| Check whether IBMid password may contain only printable ASCII characters (in the range 33 - 126) | IA-5(1)(f), IA-5(1)(h) |
| Check whether IBMid password policy contains spaces or any of the following characters: ;:("?)<> | IA-5(1)(f), IA-5(1)(h) |
| Check whether IBMid password policy requires at least one lowercase letter | IA-5(1)(h) |
| Check whether IBMid password policy requires at least one number | IA-5(1)(h) |
| Check whether IBMid password policy requires at least one uppercase letter | IA-5(1)(h) |
| Check whether IBMid password policy requires minimum length of 12 characters | IA-5(1)(h) |
| Check whether Identity and Access Management (IAM) is enabled with audit logging | AC-2(4), AU-2(c) |
| Check whether Identity and Access Management (IAM) is enabled with audit logging (Cloud Logs) | AC-2(4), AU-2(c) |
| Check whether Key Protect can be accessed only through a private endpoint (Context-based restrictions or service) | SC-7(4)(a) |
| Check whether Key Protect can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | SC-7(4)(a) |
| Check whether Key Protect encryption keys that are generated by the service are enabled with automatic rotation | SC-12 |
| Check whether Key Protect has high availability | SC-6 |
| Check whether Key Protect is enabled with IBM Cloud Monitoring | CA-7(a) |
| Check whether Key Protect Single Tenant can be accessed only through a private endpoint (Context-based restrictions or service) | SC-7(4)(a) |
| Check whether Key Protect Single Tenant can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | SC-7(4)(a) |
| Check whether Key Protect Single Tenant is accessible only through private endpoints | SC-7(4)(a) |
| Check whether Key Protect Single Tenant is enabled with IBM Cloud Monitoring | CA-7(a) |
| Check whether Kubernetes Service version is up-to-date | RA-5(d), SI-2(c) |
| Check whether Kubernetes Service worker nodes are updated to the latest image to ensure patching of vulnerabilities | SI-2(c) |
| Check whether no owner account API key exists | AC-2(9) |
| Check whether no workspace network security groups allow inbound traffic from the Internet allowing access from 0.0.0.0/0 to telnet port (23) or RSH port (514) | AC-17(b) |
| Check whether public Load Balancers for VPC only allow inbound traffic from allowed IP ranges | AC-4, CM-7(a), SC-7(4)(a), SC-7(5), SC-7(10)(a) |
| Check whether the desired IBM services are Financial Services Validated | AC-20(1)(a), CM-6(b), CM-7(a), SC-7(5) |
| Check whether the EU supported setting is enabled in account settings | CM-6(b), CM-7(a), CM-9(c) |
| Check whether there are no wild cards in the private and public endpoints allow list for IAM identities (Context-based restrictions or service) | SC-7(4)(h) |
| Check whether there are no wild cards in the private and public endpoints allow list for Key Protect (Context-based restrictions or service) | SC-7(5) |
| Check whether there are no wild cards in the private and public endpoints allow list for Key Protect Single Tenant (Context-based restrictions or service) | SC-7(5) |
| Check whether Transit Gateway allows no cross account connection approvals at the account level | AC-20(b), SC-7(4)(f), SC-7(a) |
| Check whether user API key creation and service ID creation in the account are restricted via IAM roles | AC-2(e), AC-6(5), AC-6(10) |
| Check whether User Management can be accessed only through a private endpoint (Context-based restrictions or service) | SC-7(4)(f) |
| Check whether VPC network ACLs allow egress only to allowed IPs and ports per attached subnet | AC-4, CM-7(a), SC-7(4)(a), SC-7(5), SC-7(10)(a) |
| Check whether VPC network ACLs allow ingress only from allowed IPs per attached subnet | AC-4, CM-7(a), SC-7(4)(a), SC-7(5), SC-7(10)(a) |
| Check whether VPN Authentication methods are set as appropriate | AC-4(21), AC-17(b), IA-3, SA-10(a), SC-7(a) |
| Check whether VPN for VPC has a Dead Peer Detection policy that is set to 'restart' | SI-6(d) |
| Check whether VPN for VPC has a Diffie-Hellman group set to at least group # | SC-13(b) |
| Check whether VPN for VPC has an IPsec policy that does not have Perfect Forward Secrecy (PFS) disabled | SC-13(b) |
| Check whether VPN for VPC has Internet Key Exchange (IKE) policy authentication that is set to minimum 'sha256' | SC-13(b) |
| Check whether VPN for VPC has IPsec policy authentication that is set to minimum 'sha256' | SC-11(b), SC-13(b) |
| Ensure no PowerVS network access groups allow ingress from 0.0.0.0/0 to port 22 | AC-17(b) |
| IBMid does not allow changed or reset passwords to be the same as any of the 24 previously used passwords | IA-5(1)(e) |
| IBMid employs automated tools to determine if password authenticators satisfy IBMid password requirements | IA-5(1)(g) |
| IBMid enforces password expiry after 90 days | IA-5(f) |
| IBMid stores and transmits only encrypted representations of passwords | IA-5(1)(c), IA-5(1)(d), IA-5(g) |
| kubelet - Enable Protect Kernel Defaults | CM-6(b) |
| kubelet - Set Up Sysctl to Enable Protect Kernel Defaults | CM-6(b) |
{: caption="{{site.data.keyword.cloud_notm}} posture controls added in version 2.0 v2.0 of the {{site.data.keyword.cloud_notm}} Framework for Financial Services policy" caption-side="bottom"}

The following Kubernetes and Docker posture controls were added to the policy. These controls require the {{site.data.keyword.sysdigsecure_short}} agent.

| Posture control | Associated requirement(s) |
|---|---|
| API Server - Defined audit-policy-file | AU-2(a) |
| API Server - Policy Audit Covers Key Security Concerns | AU-2(c) |
| Approved Registries | CM-6(a) |
| Container allowing privileged sub processes | AC-6(5) |
| Container permitting root | AC-6(5) |
| Container running as privileged | AC-6(5) |
| Container with Forbidden Capabilities | CM-7(a) |
| Container with NET_RAW capability | CM-7(a) |
| Container with RunAsUser root or not set | AC-6(5) |
| Container with SYS_ADMIN capability | CM-7(a) |
| Container without liveness probe | CM-6(b) |
| Container without readiness probe | CM-6(b) |
| Disallowed Host Path Volumes | CM-6(b) |
| dockerd parameters --tlsverify, --tlscacert, --tlscert, and --tlskey are present | AC-17(b) |
| Encrypting Kubernetes Secrets at Rest in Etcd | SC-28 |
| No containers with docker.sock mounted | CM-6(b) |
| Non-init container running as privileged | AC-6(5) |
| Seccomp profile RuntimeDefault | CM-7(a) |
| Secrets - Env Variable Exposing Key from Secret | CM-6(b) |
| Secrets - Env Variable Exposing Secret | CM-6(b) |
| Workload missing CPU limit | CM-6(b) |
| Workload missing memory limit | CM-6(b) |
| Workload sharing HostNetworks | CM-7(b) |
| Workload with docker.sock access | CM-6(b) |
{: caption="Kubernetes and Docker posture controls added in version 2.0 v2.0 of the {{site.data.keyword.cloud_notm}} Framework for Financial Services policy" caption-side="bottom"}

### Removed posture controls
{: #version-2-v2-removed}

The following posture controls were removed from the policy.

| Posture control | Previously associated requirement(s) |
|---|---|
| Check for Admin Role Assigned to Service ID | AC-1(a), AC-2(d), AC-2(g), AC-3, AC-6 |
| Check whether any Cloud Object Storage buckets used by Activity Tracker Event Routing have resiliency set to cross region | AU-9(2), CP-6(1), CP-6(a), CP-6(b), CP-7(1), CP-7(a), CP-7(b), CP-7(c), CP-9(b), CP-9(d), CP-10, SC-6 |
| Check whether any Cloud Object Storage buckets used by Cloud Logs Event Routing are configured as cross-region | AU-9(a) |
| Check whether App ID redirect URIs are not using localhost or 127.0.0.1 | AC-4, CM-7(a), CM-7(b), SC-7(4)(a), SC-7(5), SC-7(a), SC-7(b) |
| Check whether App ID redirect URIs are not using wildcards (*) | AC-4, CM-7(a), CM-7(b), SC-7(4)(a), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Application Load Balancer for VPC has application port of the workload that is identifiable by the Auto Scale for VPC instance group definition | IA-4(b), IA-4(c) |
| Check whether Application Load Balancer for VPC has subnet identifiers of the workload that are identifiable by the Auto Scale for VPC instance group definition | IA-4(b), IA-4(c) |
| Check whether at least # instances of Transit Gateway have been created | AC-4, SC-2, SC-3 |
| Check whether at least # Virtual Private Cloud (VPC)s have been created | AC-4, SC-2, SC-3 |
| Check whether Cloud Object Storage quota enforcement is off for buckets that are configured to use Activity Tracker Event Routing | AC-4, AU-4, AU-11, SI-12 |
| Check whether Cloud Object Storage quota enforcement is off for buckets that are configured to use Cloud Logs Event Routing | AU-9(a) |
| Check whether Event Notifications is configured to work with Security and Compliance Center | SI-2(a), SI-5(a) |
| Check whether IBM Cloud File Storage is encrypted | SC-12, SC-12(2), SC-12(3) |
| Check whether IBM Cloud VPC uniquely identifies all physical devices before accepting a network connection | IA-3 |
| Check whether OpenShift cluster has image pull secrets enabled | IA-2, IA-5(c) |
| Check whether the API key has an appropriate rotation period | IA-5(g), SC-12, SC-12(2), SC-12(3), SC-28, SC-28(1) |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 to port PostgreSQL (5432) is restricted | SC-7(a), SC-7(b), SC-7(c) |
{: caption="Posture controls removed in version 2.0 v2.0 of the {{site.data.keyword.cloud_notm}} Framework for Financial Services policy" caption-side="bottom"}

### Updated posture controls
{: #version-2-v2-updated}

The associated requirements of the following posture controls were updated.

| Posture control | Added requirement(s) | Removed requirement(s) |
|---|---|---|
| Check that Hyper Protect Crypto Services has failover units in at least 2 different regions | - | CP-6(a), CP-6(b), CP-7(a), CP-7(b), CP-7(c), CP-9(b), CP-9(d), CP-10 |
| Check that there is an Activity Tracker event route defined in each region to collect location-based events | - | AU-2(a), AU-2(d), AU-3, AU-8(a), AU-8(b), AU-12(a), AU-12(b) |
| Check whether a Red Hat OpenShift cluster has at least # worker nodes across multiple zones | - | CP-7(1), CP-7(b), CP-7(c), CP-10 |
| Check whether a security group other than the default for Virtual Private Cloud is attached to all endpoints | - | SC-7(5), SC-7(b), SC-7(c) |
| Check whether account has at least one VPN or Direct Link configured | - | AC-4, SC-7(4)(a), SC-7(5), SC-7(a), SC-7(b), SC-11(b) |
| Check whether Activity Tracker Event Routing is configured to collect global events generated by IBM Cloud services | AC-16(e), CM-6(d) | AU-2(a), AU-2(d), AU-3, AU-8(a), AU-8(b), AU-12(a), AU-12(b), SI-4(c) |
| Check whether all network interfaces of a virtual server instance have at least one Virtual Private Cloud (VPC) security group attached | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(5), SC-7(b), SC-7(c) |
| Check whether all virtual server instances have at least one Virtual Private Cloud (VPC) security group attached | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(5), SC-7(b), SC-7(c) |
| Check whether an IBM Cloud Shell File Upload and File Download is enabled | - | SC-6 |
| Check whether an IBM Cloud Shell is not enabled | CM-6(1), CM-6(b), CM-7(a) | SC-6 |
| Check whether an IBM Cloud Shell Web Preview is enabled | - | SC-6 |
| Check whether App Configuration can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether App ID anonymous authentication is disabled | - | AC-14(a), CM-7(b) |
| Check whether App ID Cloud Directory advanced password management is enabled | - | AC-7(b), CM-7(b), IA-5(c) |
| Check whether App ID Cloud Directory avoid password reuse policy is enabled | IA-5(1)(e) | AC-7(a), AC-7(b), CM-7(b), IA-5(c) |
| Check whether App ID Cloud Directory prevent username in password policy is enabled | IA-5(1)(b) | - |
| Check whether App ID Cloud Directory users aren't able to self-sign up to applications | - | CM-7(b) |
| Check whether App ID Cloud Directory users aren't able to update their own accounts | - | CM-7(b) |
| Check whether App ID email dispatchers are using HTTPS only | IA-5(1)(c) | CM-7(a), SC-11(a), SC-11(b), SC-23 |
| Check whether App ID multifactor authentication (MFA) is enabled for Cloud Directory users | - | IA-2(1) |
| Check whether App ID password strength regex is configured | IA-5(1)(h) | - |
| Check whether App ID redirect URIs are using HTTPS only | IA-5(1)(c) | CM-7(a), SC-11(a), SC-23 |
| Check whether App ID runtime activity capture is enabled | - | AU-2(d) |
| Check whether App ID user profile updates from client apps is disabled | - | CM-7(b) |
| Check whether App ID webhooks are using HTTPS only | IA-5(1)(c) | CM-7(a), SC-11(a), SC-11(b), SC-23 |
| Check whether Application Load Balancer for VPC has public access disabled | - | CM-7(b), SC-7(5), SC-7(a) |
| Check whether Application Load Balancer for VPC is configured to accept only TLS 1.2 or higher client requests | - | CM-7(a), CM-7(b), SC-7(4)(c), SC-11(a), SC-11(b), SC-23 |
| Check whether Application Load Balancer for VPC listener is configured with default pool | - | CP-10 |
| Check whether Application Load Balancer for VPC pool uses the HTTPS protocol for HTTPS listeners | - | CM-7(a), CM-7(b), SC-7(4)(c), SC-11(a), SC-11(b), SC-23 |
| Check whether Application Load Balancer for VPC uses only TLS 1.2 or higher to its backend pool | - | CM-7(a), CM-7(b), SC-7(4)(c), SC-11(a), SC-11(b), SC-23 |
| Check whether authorized IP ranges are configured for the account | SC-7(4)(h) | SC-7(4)(a), SC-7(a) |
| Check whether Auto scale for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Backup for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | CP-9(d) | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Bare Metal Servers for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Block Storage for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Block Storage Snapshots for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Client VPN for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Cloud Internet Services (CIS) has TLS mode set to End-to-End CA signed | - | CM-7(a), SC-11(a), SC-11(b) |
| Check whether Cloud Object Storage bucket resiliency is set to cross region or regional | - | CP-6(1), CP-6(b), CP-7(1), CP-7(a), CP-7(b), CP-7(c), CP-9(b), CP-10 |
| Check whether Cloud Object Storage buckets have global GET permissions disabled via bucket policy | - | AC-1(a), AC-2(d), AC-2(g), AC-6 |
| Check whether Cloud Object Storage can be accessed only through a private endpoint or direct endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Cloud Object Storage network access is restricted to a specific IP range | - | SC-7(4)(a), SC-7(a) |
| Check whether Cloud Object Storage public access is disabled in IAM settings (not applicable to ACLs managed using S3 APIs) | - | AC-4, AC-6, CM-7(b), SC-7(4)(a), SC-7(a) |
| Check whether Code Engine can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Container Registry can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Container Registry image pushes and pulls take place only over private endpoints | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Container Registry Vulnerability Advisor scans for critical or high vulnerabilities in the system at least every # day(s) | - | CM-3(2), CM-4, CM-4(1), RA-5(2), RA-5(3), RA-5(b), RA-5(c), RA-5(d), SA-8, SA-10(1), SA-15(a), SI-2(b), SI-2(c), SI-2(d), SI-3(a) |
| Check whether Dedicated Host for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether DevSecOps Toolchain collects software bills of materials (SBOM) to provide transparency in build artifacts | ESA-4 | CM-2(2), CM-2(3), CM-2(a), CM-2(b), CM-3(2), CM-3(e), CM-3(f), CM-8(a), CM-8(b), SA-3(d), SA-8, SA-10(b), SA-15(a), SI-2(2), SI-2(a), SI-2(d), SI-7(a), SI-7(b) |
| Check whether DevSecOps Toolchain deployment has approved change documentation including security impact analysis | - | CM-2(2), CM-2(3), CM-2(a), CM-2(b), CM-3(a), CM-3(c), CM-3(e), CM-3(f), CM-3(g), CM-6(1), CM-6(c), CM-6(d), CM-8(1), CM-8(2), CM-8(a), CM-8(b), CM-9(a), CM-9(b), CM-9(c), SA-8, SA-10(a), SA-10(b), SA-10(c), SA-15(a), SI-2(2), SI-2(a), SI-2(b), SI-2(c), SI-2(d), SI-7(a), SI-7(b) |
| Check whether DevSecOps Toolchain passes acceptance tests to validate every deployment | SA-11(b) | CM-9(a), RA-5(c), RA-5(d), SA-15(a), SI-2(2), SI-2(a), SI-2(d) |
| Check whether DevSecOps Toolchain passes dynamic code scan to identify vulnerabilities in deployed artifacts | SA-11(e) | CM-3(2), CM-4, CM-7(1)(a), CM-7(b), RA-5(2), RA-5(3), RA-5(b), RA-5(c), RA-5(d), SA-8, SA-15(a), SI-2(2), SI-2(b), SI-2(c), SI-2(d) |
| Check whether DevSecOps Toolchain passes static code scan to identify vulnerabilities in source code | SA-11(e) | CM-3(2), CM-4, CM-4(1), CM-7(1)(a), CM-7(b), RA-5(2), RA-5(3), RA-5(b), RA-5(c), RA-5(d), SA-8, SA-15(a), SI-2(2), SI-2(b), SI-2(c), SI-2(d) |
| Check whether DevSecOps Toolchain passes unit tests to validate all code changes | SA-11(b) | SA-15(a), SI-2(2), SI-2(a), SI-2(d) |
| Check whether DevSecOps Toolchain scans build artifacts to identify vulnerabilities | SA-11(a) | CM-3(2), CM-4, CM-4(1), CM-7(1)(a), RA-5(2), RA-5(3), RA-5(b), RA-5(c), RA-5(d), SA-8, SA-15(a), SI-2(2), SI-2(b), SI-2(c) |
| Check whether DevSecOps Toolchain scans source code and their dependencies to identify vulnerabilities | SA-11(a) | CM-3(2), CM-4(1), CM-7(1)(a), RA-5(2), RA-5(3), RA-5(b), RA-5(c), RA-5(d), SA-8, SA-15(a), SI-2(2), SI-2(b), SI-2(c) |
| Check whether DevSecOps Toolchain signs build artifacts to attest their provenance | AU-10, SA-10(1) | CM-3(2), SA-3(d), SA-10(c), SA-15(a), SI-2(2), SI-2(a), SI-2(d), SI-7(b) |
| Check whether DevSecOps Toolchain source code contains no secrets | IA-5(7) | CM-3(2), CM-4, CM-4(1), CM-7(1)(a), CM-9(d), RA-5(2), RA-5(3), RA-5(a), RA-5(b), RA-5(c), RA-5(d), SA-3(d), SA-10(e), SA-15(a), SI-2(2), SI-2(a), SI-2(b), SI-2(c), SI-2(d) |
| Check whether DevSecOps Toolchain validates code against Center for Internet Security (CIS) Docker benchmarks to ensure container runtimes are configured securely | - | CM-3(2), CM-4, CM-4(1), CM-6(b), CM-6(c), CM-6(d), CM-7(1)(a), CM-7(b), RA-5(2), RA-5(3), RA-5(a), RA-5(c), RA-5(d), SA-3(d), SA-10(e), SA-15(a), SI-2(2), SI-2(a), SI-2(b), SI-2(c), SI-2(d) |
| Check whether DevSecOps Toolchain validates signature provenance of each deployed artifact | AU-10, SA-10(1) | CM-3(2), CM-4, SA-3(d), SA-10(c), SA-11(a), SA-15(a), SI-2(2), SI-2(a), SI-2(d) |
| Check whether DevSecOps Toolchain verifies all changes to source code have been manually reviewed | - | CM-3(2), CM-3(d), CM-3(g), CM-4, CM-4(1), CM-5, CM-6(1), CM-6(c), CM-6(d), CM-7(1)(a), CM-9(a), CM-9(b), CM-9(c), CM-9(d), SA-3(d), SA-8, SA-10(a), SA-10(b), SA-10(d), SA-10(e), SA-15(a), SI-2(2), SI-2(a), SI-2(d), SI-7(a), SI-7(b) |
| Check whether DevSecOps Toolchain verifies source code branch protection rules to enforce security policies | ESA-6 | CM-3(2), CM-4, CM-9(a), CM-9(d), SA-3(d), SA-10(e), SA-15(a), SI-2(2), SI-2(a), SI-2(b), SI-2(d), SI-7(a), SI-7(b) |
| Check whether Direct Link can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether DNS Services can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether each Application Load Balancer for VPC is configured to use at least # zones | - | CP-7(1), CP-7(b), CP-7(c), CP-10 |
| Check whether each Virtual Private Cloud is configured to use at least # zones | - | CP-7(1), CP-7(b), CP-7(c), CP-10 |
| Check whether Event Notifications can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Event Notifications is configured for Secrets Manager | - | SI-2(a) |
| Check whether Event Streams can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Flow Logs for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Flow Logs for VPC is enabled | SI-4(4)(b) | SI-4(b) |
| Check whether Hyper Protect Crypto Services can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Hyper Protect Crypto Services encryption keys that are generated by the service are rotated automatically at least every # months | - | IA-5(g), SC-12(2), SC-12(3) |
| Check whether Hyper Protect Crypto Services instance has at least # crypto units | SC-12(2) | CP-7(1), CP-7(c), CP-10 |
| Check whether Hyper Protect Crypto Services instance is enabled with a dual authorization deletion policy | - | SC-12(2), SC-12(3) |
| Check whether IAM access groups can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether IAM access management can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether IAM roles are used to create IAM policies for IBM resources | AC-2(7)(a) | AC-3, AC-6, IA-7 |
| Check whether IAM users are attached to at least one access group | AC-2(7)(a) | AC-3, AC-6, IA-7 |
| Check whether IBM Client VPN cipher is set as appropriate | SC-13(b) | SC-7(a) |
| Check whether IBM Cloud Kubernetes Service Ingress has TLS 1.2 enabled for all inbound traffic | - | SC-11(a), SC-13(a) |
| Check whether IBM Cloud Logs logs are encrypted at rest | SC-28 | - |
| Check whether IBM VPN For VPC Connection IKE Policy encryption is set as appropriate | SC-13(b) | SC-7(a) |
| Check whether IBM VPN For VPC Connection IPSEC Policy encryption is set as appropriate | SC-13(b) | SC-7(a) |
| Check whether IBM VPN IKEv1 protocol is not being used | SC-13(b) | SC-7(a) |
| Check whether Kubernetes Service can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Load Balancer for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether multifactor authentication (MFA) is enabled at the account level | - | IA-7 |
| Check whether no public access is granted via the IAM public access group | AC-2(i) | - |
| Check whether OpenShift version is up-to-date | RA-5(d), SI-2(c) | CM-8(3)(a) |
| Check whether OpenShift worker nodes are updated to the latest image to ensure patching of vulnerabilities | SI-2(c) | CM-8(3)(a) |
| Check whether permissions for API key creation are limited and configured in IAM settings for the account owner | - | AC-2(d), AC-3 |
| Check whether permissions for service ID creation are limited and configured in IAM settings for the account owner | IA-4(a) | AC-3 |
| Check whether provisioned services are IAM enabled | AC-20(1)(a) | ESA-3, ESA-5, SA-4(a), SA-4(b), SA-4(c), SA-4(d), SA-4(e), SA-4(f), SA-4(g) |
| Check whether Public Access to IBM Cloud File Storage is blocked | - | AC-6, SC-7(4)(a), SC-7(5), SC-7(a) |
| Check whether Red Hat OpenShift on IBM Cloud is accessible only by using private endpoints | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Schematics can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Secrets Manager arbitrary secrets are rotated at least every # days | IA-5(f) | IA-5(g) |
| Check whether Secrets Manager can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Secrets Manager user credentials are rotated at least every # days | IA-5(f) | IA-5(g) |
| Check whether Security and Compliance Center can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Security Groups for VPC contains no outbound rules in security groups that specify destination IP 8.8.8.8/32 to DNS port | SC-7(10)(a) | CM-7(a), SC-7(4)(a), SC-7(5), SC-7(a), SC-7(b) |
| Check whether sign out due to inactivity is set to # seconds or less for IBM Cloud accounts | SC-10 | - |
| Check whether the API key has been used within an appropriate time period | AC-2(3)(d) | IA-5(g), SC-12, SC-12(2), SC-12(3), SC-28, SC-28(1) |
| Check whether the Financial Services Validated setting is enabled in account settings | - | CA-3(a), ESA-5, SA-4(a) |
| Check whether there are at least # instances of Direct Link in an account | - | CP-7(1), CP-7(a), CP-8(2) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for App Configuration (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Auto Scale for VPC (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Backup for VPC (Context-based restrictions or service) | CP-9(d) | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Bare Metal Servers for VPC (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Block Storage for VPC (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Block Storage Snapshots for VPC (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Client VPN for VPC (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Cloud Object Storage (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Code Engine (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Container Registry (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Dedicated Host for VPC (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Direct Link (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for DNS Services (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Event Notifications (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Event Streams (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Flow Logs for VPC (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Hyper Protect Crypto Services (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for IAM access groups (Context-based restrictions or service) | SC-7(4)(h) | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for IAM access management (Context-based restrictions or service) | SC-7(4)(h) | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Kubernetes Service (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Load Balancer for VPC (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Schematics (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Secrets Manager (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Security and Compliance Center (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Transit Gateway (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for User Management (Context-based restrictions or service) | SC-7(4)(h) | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Virtual Private Cloud (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Virtual Private Endpoints for VPC (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Virtual Servers for VPC (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC floating IPs (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC images (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC network access control lists (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC placement groups (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC public gateways (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC security groups (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC SSH key (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC subnets (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPN for VPC (Context-based restrictions or service) | - | CM-7(a), CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b) |
| Check whether TLS 1.2 for all inbound traffic at IBM Cloud Kubernetes Service Ingress | - | SC-11(a), SC-11(b), SC-23 |
| Check whether Transit Gateway can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether user list visibility restrictions are configured in IAM settings for the account owner | AC-6(1)(b) | AC-6 |
| Check whether User Management can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Virtual Private Cloud (VPC) classic access is disabled | AC-4(21) | CM-7(b), SC-7(4)(a), SC-7(5), SC-7(a), SC-7(c) |
| Check whether Virtual Private Cloud (VPC) has no public gateways attached | - | CM-7(b), SC-7(4)(a), SC-7(5), SC-7(a), SC-7(c) |
| Check whether Virtual Private Cloud (VPC) has no public gateways attached at the time of provisioning | - | CM-7(b), SC-7(4)(a), SC-7(5), SC-7(a), SC-7(c) |
| Check whether Virtual Private Cloud (VPC) has no rules in the default security group | - | CM-7(b), SC-7(4)(a), SC-7(a), SC-7(b), SC-7(c) |
| Check whether Virtual Private Cloud (VPC) has no subnet with public gateway attached | - | SC-7(4)(a), SC-7(5), SC-7(a) |
| Check whether Virtual Private Cloud (VPC) network access control lists don't allow egress to 0.0.0.0/0 to any port | SC-7(10)(a) | CM-7(a), SC-7(4)(a), SC-7(5), SC-7(a), SC-7(c) |
| Check whether Virtual Private Cloud (VPC) network access control lists don't allow ingress from 0.0.0.0/0 to any port except 443 | - | SC-7(4)(a), SC-7(5), SC-7(b) |
| Check whether Virtual Private Cloud (VPC) security groups have inbound ports that are open only to permitted IP addresses | - | SC-7(4)(a), SC-7(5), SC-7(c) |
| Check whether Virtual Private Cloud (VPC) security groups have outbound ports that are open only to permitted IP addresses | SC-7(10)(a) | SC-7(4)(a), SC-7(5), SC-7(a), SC-7(c) |
| Check whether Virtual Private Cloud can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Virtual Private Cloud is configured with public gateways that are provisionable only within permitted zones | CM-7(1)(b) | SC-7(4)(a), SC-7(5), SC-7(a) |
| Check whether Virtual Private Endpoints for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether Virtual Servers for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether virtual servers for VPC instance doesn't have a floating IP | - | CM-7(b), SC-7(4)(a), SC-7(5), SC-7(a) |
| Check whether Virtual Servers for VPC instance has all interfaces with IP-spoofing disabled | - | CM-7(b), SC-7(4)(a), SC-7(5), SC-7(b) |
| Check whether Virtual Servers for VPC instance has the minimum # interfaces | - | AC-4, CM-7(b), SC-7(5), SC-7(a), SC-7(b), SC-7(c) |
| Check whether Virtual Servers for VPC instances are identifiable by the workload they are running based on the Auto Scale for VPC instance group definition | - | IA-4(c) |
| Check whether Virtual Servers for VPC is provisioned from either an encrypted or public image | - | SC-28(1) |
| Check whether VPC floating IPs can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether VPC images can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether VPC network access control lists can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether VPC placement groups can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether VPC public gateways can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether VPC security groups can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether VPC SSH keys can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether VPC subnets can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Check whether VPN for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled | - | CM-7(a), CM-7(b), SC-7(5), SC-7(a), SC-7(b) |
| Checks whether Toolchain is configured only with the allowed integration tools | SA-15(a) | CM-3(2), SA-8 |
| Cloud Object Storage is accessible only through TLS 1.2 or higher | - | CM-7(a), SC-11(a), SC-11(b), SC-23 |
| Ensure inbound traffic from the Internet allowing access from 0.0.0.0/0 to ports Telnet (23) or RSH (514) is restricted | - | SC-3, SC-7(b), SC-7(c) |
| Ensure inbound traffic from the Internet allowing access from 0.0.0.0/0 to ports Telnet (23) or RSH port (514) is restricted | - | SC-3, SC-7(b), SC-7(c) |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 ports DNS (53), POP3 (110), SMTP (25). DHCP (67, 68), SNMP (161, 162) is restricted | - | SC-3, SC-7(b), SC-7(c) |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 ports NetBIOS (139), SMB (445), FTP (21), TFTP (69) is restricted | - | SC-3, SC-7(b), SC-7(c) |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 to port DNS (53) is restricted | - | SC-3, SC-7(b), SC-7(c) |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 to port NetBIOS (139) is restricted | - | SC-3, SC-7(b), SC-7(c) |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 to port RDP (3389) is restricted | - | SC-3, SC-7(b), SC-7(c) |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 to ports PostgreSQL (5432), MySQL (3306), MSSQL (4333, 1433, 1434), OracleSQL (1521), MongoDB (27017) is restricted | - | SC-3, SC-7(b), SC-7(c) |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 to ports RDP (3389), SSH (22), VNC (Listener: 5500, Server: 5900), RPC (135, 111) is restricted | - | SC-3, SC-7(b), SC-7(c) |
| Ensure no PowerVS security groups allow ingress from 0.0.0.0/0 to port 22 | - | SC-3, SC-7(b), SC-7(c) |
| Ensure no workspace security groups allow ingress from 0.0.0.0/0 to port 3389 | - | SC-3, SC-7(b), SC-7(c) |
| Ensure that no PowerVS Network Security Group is allowing connections to the default Network Address Groups | - | SC-3, SC-7(b), SC-7(c) |
| IBM Cloud provides the means to associate a customer-defined security identifier and attributes with IBM Cloud resources (for example, tags) | CM-8(4), IA-4(c), SC-16 | - |
{: caption="Posture controls with updated requirements in version 2.0 v2.0 of the {{site.data.keyword.cloud_notm}} Framework for Financial Services policy" caption-side="bottom"}

### Updated requirements
{: #version-2-v2-requirements}

The following requirements were added to the policy: AC-2(1), AC-2(2), AC-2(3)(d), AC-2(7)(a), AC-2(9), AC-2(e), AC-2(f), AC-2(i), AC-2(l), AC-4(4), AC-4(21), AC-6(1)(a), AC-6(1)(b), AC-6(2), AC-6(5), AC-6(10), AC-16(e), AC-17(b), AC-20(1)(a), AC-20(b), AU-2(c), AU-6(1), AU-10, CA-7(a), CM-7(1)(b), CM-8(4), ESA-2, ESA-4, ESA-6, IA-4(a), IA-5(1)(b), IA-5(1)(c), IA-5(1)(d), IA-5(1)(e), IA-5(1)(f), IA-5(1)(g), IA-5(1)(h), IA-5(7), SA-11(b), SA-11(e), SC-5(a), SC-5(b), SC-7(4)(f), SC-7(4)(h), SC-7(10)(a), SC-16, SI-4(2), SI-4(4)(b), SI-4(5), SI-4(g), SI-6(d).

The following requirements were removed from the policy: AC-1(a), AU-2(d), AU-3, AU-8(a), AU-8(b), AU-12(b), CM-2(2), CM-2(3), CM-2(a), CM-2(b), CM-3(a), CM-3(c), CM-3(g), CM-6(c), CM-8(a), CM-8(b), CM-9(a), CM-9(b), CM-9(d), CP-7(b), CP-7(c), CP-8(2), CP-9(b), ESA-5, RA-5(2), RA-5(3), RA-5(c), SA-4(a), SA-4(b), SA-4(c), SA-4(d), SA-4(e), SA-4(f), SA-4(g), SC-2, SC-12(3), SC-13(a).

### Allowed region controls
{: #version-2-v2-allowed-region-controls}

For the following controls, configure the allowed region values as described in [P1: Allowed regions and locations](/docs/workload-protection?topic=workload-protection-cspm-configure-control#cspm-parameter-family-p1).

- Check whether IBM Activity Tracker Event Routing Route is provisioned in allowed region (`ibm_atracker_route`)
- Check whether IBM Activity Tracker Event Routing Service is provisioned in allowed region (`ibm_atracker_service`)
- Check whether IBM Activity Tracker Event Routing Target is provisioned in allowed region (`ibm_atracker_target`)
- Check whether IBM App Id Cloud Directory Advanced Password Policy is provisioned in allowed region (`ibm_appid_cloud-directory-advanced-password-policy`)
- Check whether IBM App Id Cloud Directory Configuration is provisioned in allowed region (`ibm_appid_cloud-directory-configuration`)
- Check whether IBM App Id Cloud Directory Custom Email Dispatcher Configuration is provisioned in allowed region (`ibm_appid_cloud-directory-custom-email-dispatcher-configuration`)
- Check whether IBM App Id Redirect Uri is provisioned in allowed region (`ibm_appid_redirect-uri`)
- Check whether IBM Billing Account Trait is provisioned in allowed region (`ibm_billing_account-trait`)
- Check whether IBM Catalog Management Account Settings is provisioned in allowed region (`ibm_globalcatalog-collection_account-settings`)
- Check whether IBM Cloud Activity Tracker Service is provisioned in allowed region (`ibm_logdnaat_service`)
- Check whether IBM Cloud File Storage Instance is provisioned in allowed region (`ibm_is.share_instance`)
- Check whether IBM Cloud Logs Alert is provisioned in allowed region (`ibm_logs_alert`)
- Check whether IBM Cloud Logs Data Access Rule is provisioned in allowed region (`ibm_logs_data_access_rule`)
- Check whether IBM Cloud Logs Enrichment is provisioned in allowed region (`ibm_logs_enrichment`)
- Check whether IBM Cloud Logs Events To Metrics is provisioned in allowed region (`ibm_logs_events_to_metrics`)
- Check whether IBM Cloud Logs Instance is provisioned in allowed region (`ibm_logs_instance`)
- Check whether IBM Cloud Logs Outgoing Webhook is provisioned in allowed region (`ibm_logs_outgoing_webhook`)
- Check whether IBM Cloud Logs Policy is provisioned in allowed region (`ibm_logs_policy`)
- Check whether IBM Cloud Logs Router Tenant is provisioned in allowed region (`ibm_logs-router_tenant`)
- Check whether IBM Cloud Logs Rule Group is provisioned in allowed region (`ibm_logs_rule_group`)
- Check whether IBM Cloud Logs Stream is provisioned in allowed region (`ibm_logs_stream`)
- Check whether IBM Cloud Logs View is provisioned in allowed region (`ibm_logs_view`)
- Check whether IBM Cloud Object Storage Bucket is provisioned in allowed region (`ibm_cloud-object-storage_bucket`)
- Check whether IBM Cloud Shell Account Settings is provisioned in allowed region (`ibm_cloudshell_account-settings`)
- Check whether IBM Code Engine Project is provisioned in allowed region (`ibm_codeengine_project`)
- Check whether IBM Container Registry Image is provisioned in allowed region (`ibm_container-registry_image`)
- Check whether IBM Container Registry Namespace is provisioned in allowed region (`ibm_container-registry_namespace`)
- Check whether IBM Container Registry Service is provisioned in allowed region (`ibm_container-registry_service`)
- Check whether IBM Direct Link Service is provisioned in allowed region (`ibm_directlink_service`)
- Check whether IBM Event Notifications Source is provisioned in allowed region (`ibm_event-notifications_source`)
- Check whether IBM Hyper Protect Crypto Services Key is provisioned in allowed region (`ibm_hs-crypto_key`)
- Check whether IBM IAM Access Groups Service is provisioned in allowed region (`ibm_iam-groups_service`)
- Check whether IBM IAM Access Management Service is provisioned in allowed region (`ibm_iam-access-management_service`)
- Check whether IBM IAM Access Policy is provisioned in allowed region (`ibm_iam-access-management_policy`)
- Check whether IBM IAM Identity Service APIKEY is provisioned in allowed region (`ibm_iam-identity_apikey`)
- Check whether IBM IAM Identity Service Account Settings is provisioned in allowed region (`ibm_iam-identity_accountsettings`)
- Check whether IBM IAM Identity Service CBR Resource is provisioned in allowed region (`ibm_iam-identity_cbr-resource`)
- Check whether IBM IAM Identity Service Id is provisioned in allowed region (`ibm_iam-identity_serviceid`)
- Check whether IBM IAM Role is provisioned in allowed region (`ibm_iam-access-management_role`)
- Check whether IBM Iam Identity Service Global Catalog Resource is provisioned in allowed region (`ibm_iam-identity_globalcatalog-resource`)
- Check whether IBM Iam Identity Service is provisioned in allowed region (`ibm_iam-identity_service`)
- Check whether IBM Internet Services Zone is provisioned in allowed region (`ibm_internet-svcs_zone`)
- Check whether IBM Key Protect Key is provisioned in allowed region (`ibm_kms_key`)
- Check whether IBM Kubernetes Service Openshift Cluster is provisioned in allowed region (`ibm_containers-kubernetes_openshift-cluster`)
- Check whether IBM Kubernetes Service Secret is provisioned in allowed region (`ibm_containers-kubernetes_secret`)
- Check whether IBM Kubernetes Service Worker is provisioned in allowed region (`ibm_containers-kubernetes_worker`)
- Check whether IBM Load Balancer Listener For VPC Instance is provisioned in allowed region (`ibm_is.load-balancer_listener`)
- Check whether IBM Load Balancer Listener Policy For VPC Instance is provisioned in allowed region (`ibm_is.load-balancer_listener-policy`)
- Check whether IBM Load Balancer Pool For VPC Instance is provisioned in allowed region (`ibm_is.load-balancer_pool`)
- Check whether IBM Log Analysis Service is provisioned in allowed region (`ibm_logdna_service`)
- Check whether IBM Network ACL Rule is provisioned in allowed region (`ibm_is.network-acl_rule`)
- Check whether IBM PowerVS Instance is provisioned in allowed region (`ibm_power-iaas.pvm-instance_instance`)
- Check whether IBM PowerVS Network Address Group is provisioned in allowed region (`ibm_power-iaas.network-address-group_instance`)
- Check whether IBM PowerVS Network Instance is provisioned in allowed region (`ibm_power-iaas.network_instance`)
- Check whether IBM PowerVS Network Interface is provisioned in allowed region (`ibm_power-iaas.network-interface_instance`)
- Check whether IBM PowerVS Network Security Group is provisioned in allowed region (`ibm_power-iaas.network-security-group_instance`)
- Check whether IBM PowerVS Network is provisioned in allowed region (`ibm_power-iaas_network`)
- Check whether IBM PowerVS Volume is provisioned in allowed region (`ibm_power-iaas.volume_instance`)
- Check whether IBM PowerVS Workspace is provisioned in allowed region (`ibm_power-iaas_workspace`)
- Check whether IBM Secrets Manager Secret Group is provisioned in allowed region (`ibm_secrets-manager_secret-group`)
- Check whether IBM Secrets Manager Secret is provisioned in allowed region (`ibm_secrets-manager_secret`)
- Check whether IBM Security Group For VPC Rule is provisioned in allowed region (`ibm_is.security-group_rule`)
- Check whether IBM Transit Gateway Service is provisioned in allowed region (`ibm_transit_service`)
- Check whether IBM User Management Owner is provisioned in allowed region (`ibm_user-management_owner`)
- Check whether IBM User Management Service is provisioned in allowed region (`ibm_user-management_service`)
- Check whether IBM User Management User is provisioned in allowed region (`ibm_user-management_user`)
- Check whether IBM VPN For VPC Connection is provisioned in allowed region (`ibm_is.vpn_connection`)
- Check whether IBM VPN For VPC Service is provisioned in allowed region (`ibm_is.vpn_service`)
- Check whether IBM Virtual Private Cloud Service is provisioned in allowed region (`ibm_is.vpc_service`)
- Check whether IBM Watson Machine Learning Project is provisioned in allowed region (`ibm_pm-20_project`)
- Check whether IBM Watson Machine Learning Service is provisioned in allowed region (`ibm_pm-20_service`)
- Check whether IBM resources are provisioned in allowed region (`IBM_ALL`)

### CBR allowed public IP controls
{: #version-2-v2-cbr-allowed-ip-controls}

For the following controls, configure the allowed public IP addresses as described in [P2: CBR allowed public IPs](/docs/workload-protection?topic=workload-protection-cspm-configure-control#cspm-parameter-family-p2).

- Check whether App Configuration can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_apprapp_instance`)
- Check whether Auto scale for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.instance-group_instance`)
- Check whether Backup for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.backup-policy_instance`)
- Check whether Bare Metal Servers for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.bare-metal-server_instance`)
- Check whether Block Storage Snapshots for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.snapshot_instance`)
- Check whether Block Storage for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.volume_instance`)
- Check whether Client VPN for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.vpn-server_instance`)
- Check whether Code Engine can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_codeengine_project`)
- Check whether Container Registry can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_container-registry_namespace`)
- Check whether DNS Services can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_dns-svcs_instance`)
- Check whether Dedicated Host for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.dedicated-host_instance`)
- Check whether Direct Link can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_directlink_instance`)
- Check whether Flow Logs for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.flow-log-collector_instance`)
- Check whether IAM access groups can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_iam-groups_service`)
- Check whether IAM access management can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_iam-access-management_service`)
- Check whether Load Balancer for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.load-balancer_instance`)
- Check whether Schematics can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_schematics_instance`)
- Check whether Security and Compliance Center can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_compliance_instance`)
- Check whether Transit Gateway can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_transit_instance`)
- Check whether User Management can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_user-management_service`)
- Check whether VPC SSH keys can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.key_instance`)
- Check whether VPC floating IPs can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.floating-ip_instance`)
- Check whether VPC images can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.image_instance`)
- Check whether VPC network access control lists can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.network-acl_instance`)
- Check whether VPC placement groups can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.placement-group_instance`)
- Check whether VPC public gateways can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.public-gateway_instance`)
- Check whether VPC security groups can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.security-group_instance`)
- Check whether VPC subnets can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.subnet_instance`)
- Check whether VPN for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.vpn_instance`)
- Check whether Virtual Private Cloud can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.vpc_instance`)
- Check whether Virtual Private Endpoints for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.endpoint-gateway_instance`)
- Check whether Virtual Servers for VPC can be accessed only through a private endpoint (Context-based restrictions or service) and public allowed IPs with MFA enabled (`ibm_is.instance_instance`)

### Wildcards and wide flows controls
{: #version-2-v2-widecard-controls}

For the following controls, configure the maximum netmask bit length as described in [P4: CBR allowlist: wildcards and wide flows](/docs/workload-protection?topic=workload-protection-cspm-configure-control#cspm-parameter-family-p4).

- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for App Configuration (Context-based restrictions or service) (`ibm_apprapp_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Auto Scale for VPC (Context-based restrictions or service) (`ibm_is.instance-group_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Backup for VPC (Context-based restrictions or service) (`ibm_is.backup-policy_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Bare Metal Servers for VPC (Context-based restrictions or service) (`ibm_is.bare-metal-server_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Block Storage Snapshots for VPC (Context-based restrictions or service) (`ibm_is.snapshot_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Block Storage for VPC (Context-based restrictions or service) (`ibm_is.volume_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Client VPN for VPC (Context-based restrictions or service) (`ibm_is.vpn-server_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Cloud Object Storage (Context-based restrictions or service) (`ibm_cloud-object-storage_bucket`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Code Engine (Context-based restrictions or service) (`ibm_codeengine_project`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Container Registry (Context-based restrictions or service) (`ibm_container-registry_namespace`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for DNS Services (Context-based restrictions or service) (`ibm_dns-svcs_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Dedicated Host for VPC (Context-based restrictions or service) (`ibm_is.dedicated-host_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Direct Link (Context-based restrictions or service) (`ibm_directlink_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Event Notifications (Context-based restrictions or service) (`ibm_event-notifications_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Event Streams (Context-based restrictions or service) (`ibm_messagehub_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Flow Logs for VPC (Context-based restrictions or service) (`ibm_is.flow-log-collector_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Hyper Protect Crypto Services (Context-based restrictions or service) (`ibm_hs-crypto_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for IAM access groups (Context-based restrictions or service) (`ibm_iam-groups_service`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for IAM access management (Context-based restrictions or service) (`ibm_iam-access-management_service`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Kubernetes Service (Context-based restrictions or service) (`ibm_containers-kubernetes_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Load Balancer for VPC (Context-based restrictions or service) (`ibm_is.load-balancer_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Schematics (Context-based restrictions or service) (`ibm_schematics_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Secrets Manager (Context-based restrictions or service) (`ibm_secrets-manager_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Security and Compliance Center (Context-based restrictions or service) (`ibm_compliance_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Transit Gateway (Context-based restrictions or service) (`ibm_transit_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for User Management (Context-based restrictions or service) (`ibm_user-management_service`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC SSH key (Context-based restrictions or service) (`ibm_is.key_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC floating IPs (Context-based restrictions or service) (`ibm_is.floating-ip_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC images (Context-based restrictions or service) (`ibm_is.image_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC network access control lists (Context-based restrictions or service) (`ibm_is.network-acl_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC placement groups (Context-based restrictions or service) (`ibm_is.placement-group_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC public gateways (Context-based restrictions or service) (`ibm_is.public-gateway_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC security groups (Context-based restrictions or service) (`ibm_is.security-group_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPC subnets (Context-based restrictions or service) (`ibm_is.subnet_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for VPN for VPC (Context-based restrictions or service) (`ibm_is.vpn_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Virtual Private Cloud (Context-based restrictions or service) (`ibm_is.vpc_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Virtual Private Endpoints for VPC (Context-based restrictions or service) (`ibm_is.endpoint-gateway_instance`)
- Check whether there are no wild cards and wide flows in the private and public endpoints allow list for Virtual Servers for VPC (Context-based restrictions or service) (`ibm_is.instance_instance`)

## Version 2.0
{: #version-2}

The following controls have been updated to {{site.data.keyword.cloud_notm}} Framework for Financial Services v2.0 compared to v1.1.

| Posture control                                                                                                                                                             | Associated requirement(s)                                   | Update                 |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------|------------------------|
| Check whether an IBM Cloud Shell File Upload and File Download is enabled                                                                                                   | SC-3, SC-6                                                  | This control was added |
| Check whether an IBM Cloud Shell is not enabled                                                                                                                             | SC-3, SC-6                                                  | This control was added |
| Check whether an IBM Cloud Shell Web Preview is enabled                                                                                                                     | SC-3, SC-6                                                  | This control was added |
| Check whether any Cloud Object Storage buckets used by Cloud Logs Event Routing are configured as cross-region                                                              | AU-9(a)                                                     | This control was added |
| Check whether Cloud Object Storage buckets have global GET permissions disabled via bucket policy                                                                           | AC-1(a), AC-2(d), AC-2(g), AC-3, AC-6                       | This control was added |
| Check whether Cloud Object Storage quota enforcement is off for buckets that are configured to use Cloud Logs Event Routing                                                 | AU-9(a)                                                     | This control was added |
| Check whether IBM Client VPN cipher is set as appropriate                                                                                                                   | SC-7(a)                                                     | This control was added |
| Check whether IBM Cloud File Storage is encrypted                                                                                                                           | SC-12(2), SC-12(3), SC-12                                   | This control was added |
| Check whether IBM Cloud Logs logs are encrypted at rest                                                                                                                     | AU-9(a)                                                     | This control was added |
| Check whether IBM VPN For VPC Connection IKE Policy encryption is set as appropriate                                                                                        | SC-7(a)                                                     | This control was added |
| Check whether IBM VPN For VPC Connection IPSEC Policy encryption is set as appropriate                                                                                      | SC-7(a)                                                     | This control was added |
| Check whether IBM VPN IKEv1 protocol is not being used                                                                                                                      | SC-7(a)                                                     | This control was added |
| Check whether Public Access to IBM Cloud File Storage is blocked                                                                                                            | AC-14(a), AC-4, AC-6, SC-7(4)(a), SC-7(5), SC-7(a), SC-7(b) | This control was added |
| Check whether the API key has an appropriate rotation period                                                                                                                | IA-5(g), SC-12(2), SC-12(3), SC-12, SC-28(1), SC-28         | This control was added |
| Check whether the API key has been used within an appropriate time period                                                                                                   | IA-5(g), SC-12(2), SC-12(3), SC-12, SC-28(1), SC-28         | This control was added |
| Ensure inbound traffic from the Internet allowing access from 0.0.0.0/0 to ports Telnet (23) or RSH (514) is restricted                                                     | AC-4, SC-3, SC-7(a), SC-7(b), SC-7(c)                       | This control was added |
| Ensure inbound traffic from the Internet allowing access from 0.0.0.0/0 to ports Telnet (23) or RSH port (514) is restricted                                                | AC-4, SC-3, SC-7(a), SC-7(b), SC-7(c)                       | This control was added |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 ports DNS (53), POP3 (110), SMTP (25). DHCP (67, 68), SNMP (161, 162) is restricted                                 | AC-4, SC-3, SC-7(a), SC-7(b), SC-7(c)                       | This control was added |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 ports NetBIOS (139), SMB (445), FTP (21), TFTP (69) is restricted                                                   | AC-4, SC-3, SC-7(a), SC-7(b), SC-7(c)                       | This control was added |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 to port DNS (53) is restricted                                                                                      | AC-4, SC-3, SC-7(a), SC-7(b), SC-7(c)                       | This control was added |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 to port NetBIOS (139) is restricted                                                                                 | AC-4, SC-3, SC-7(a), SC-7(b), SC-7(c)                       | This control was added |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 to port RDP (3389) is restricted                                                                                    | AC-4, SC-3, SC-7(a), SC-7(b), SC-7(c)                       | This control was added |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 to ports PostgreSQL (5432), MySQL (3306), MSSQL (4333, 1433, 1434), OracleSQL (1521), MongoDB (27017) is restricted | AC-4, SC-3, SC-7(a), SC-7(b), SC-7(c)                       | This control was added |
| Ensure inbound traffic from the Internet from 0.0.0.0/0 to ports RDP (3389), SSH (22), VNC (Listener: 5500, Server: 5900), RPC (135, 111) is restricted                     | AC-4, SC-3, SC-7(a), SC-7(b), SC-7(c)                       | This control was added |
| Ensure no PowerVS security groups allow ingress from 0.0.0.0/0 to port 22                                                                                                   | AC-4, SC-3, SC-7(a), SC-7(b), SC-7(c)                       | This control was added |
| Ensure no workspace security groups allow ingress from 0.0.0.0/0 to port 3389                                                                                               | AC-4, SC-3, SC-7(a), SC-7(b), SC-7(c)                       | This control was added |
{: caption="Summary of the changes for version v2.0 of the {{site.data.keyword.cloud_notm}} for Financial Services policy" caption-side="bottom"}

## Default parameters values based on {{site.data.keyword.cloud_notm}} Framework for Financial Services
{: #default-parameters}

The following {{site.data.keyword.sysdigsecure_full}} posture controls have default parameters based on the {{site.data.keyword.cloud_notm}} Framework for Financial Services:

| Control | Default parameter value |
|------------|-------------|
| Check whether App ID Cloud Directory lockout policy after # failed sign-in attempts | **5** |
| Check whether App ID Cloud Directory lockout period is set to # minutes | **30** |
| Check whether App ID access tokens are configured to expire after # minutes | **30** |
| Check whether sign out for active sessions is set to # seconds | **1800** |
| Check whether Hyper Protect Crypto Services encryption keys are rotated at least every # months| **12** |
| Check whether Secrets Manager user credentials are rotated at least every # days | **90** |
| Check whether VPN for VPC has a Diffie-Hellman group set to at least # | **14** |
| Check whether each Application Load Balancer for VPC is configured to use at least # zones | **3** |
| Check whether a Red Hat OpenShift cluster has at least # worker nodes across multiple zones | **3** |
| Check whether each Virtual Private Cloud is configured to use at least # zones | **3** |
| Check whether at least # instances of Transit Gateway have been created | **1** |
| Check whether VPN for VPC authentication is configured with a strong pre-shared key with a minimum length of # characters | **24** |
| Check whether at least # Virtual Private Cloud (VPC)s have been created | **1** |
| Check whether Virtual Servers for VPC instance has the minimum # interfaces | **1** |
| Check whether there are at least # instances of Direct Link in an account | **2** |
| Check whether Hyper Protect Crypto Services instance has at least # crypto units | **(2, 3)** |
| Checks whether Toolchain is configured only with the allowed integration tools | **['appconfig', 'artifactory', 'bitbucketgit', 'cloudobjectstorage', 'customtool', 'draservicebroker', 'eventnotifications', 'githubconsolidated', 'gitlab', 'hashicorpvault', 'hostedgit', 'keyprotect', 'pagerduty', 'pipeline', 'private_worker', 'saucelabs', 'secretsmanager', 'security_compliance', 'slack', 'sonarqube']** |
{: caption="Default parameter values for {{site.data.keyword.cloud_notm}} Framework for Financial Services posture controls" caption-side="bottom"}

The following posture controls are not included in the {{site.data.keyword.cloud_notm}} Framework for Financial Services 2.0 v2.0 policy. Their default parameter values apply only to earlier versions of the policy:
* Check whether Secrets Manager user credentials are rotated at least every # days
* Check whether VPN for VPC has a Diffie-Hellman group set to at least #
* Check whether at least # instances of Transit Gateway have been created
* Check whether at least # Virtual Private Cloud (VPC)s have been created
{: note}

## Understanding Financial Services policy versions
{: #policy-version}

{{site.data.keyword.sysdigsecure_full}} provides multiple Financial Services policies aligned to the [{{site.data.keyword.cloud_notm}} Framework for Financial Services specification](https://www.ibm.com/products/cloud/financial-services){: external}.
Policy naming follows this pattern:

`{{site.data.keyword.cloud_notm}} Framework for Financial Services <framework version> v<policy version>`
* `<framework version>` = {{site.data.keyword.cloud_notm}} Framework for Financial Services specification version.
* `<policy version>` = Version of the {{site.data.keyword.sysdigsecure_short}} policy implementation for that specification.

If the version is missing, the policy refers to version 1.1 of the {{site.data.keyword.cloud_notm}} Framework for Financial Services.
{: note}

For example:

* {{site.data.keyword.cloud_notm}} Framework for Financial Services 2.0 v2.0
  * Framework specification version: 2.0
  * {{site.data.keyword.sysdigsecure_short}} policy version: v2.0

When changes are introduced that are not compatible with an existing policy implementation, a new {{site.data.keyword.sysdigsecure_short}} policy version is released. Review the [release notes](/docs/workload-protection?topic=workload-protection-release-notes) and policy documentation before you migrate to a newer version.

Configure the required parameters before you run a scan. Some posture controls require customer-specific parameter values before they can be evaluated correctly. Controls that require parameter values fail by default if no customer-specific values are configured. For more information, see [Configuring control parameters](/docs/workload-protection?topic=workload-protection-cspm-configure-control).
{: important}

Before you use a new Financial Services policy, complete the following steps:

1. Review the [release notes](/docs/workload-protection?topic=workload-protection-release-notes) to understand changes and updates to existing controls and their logic.
2. Update the required parameter values to match your environment.
3. Associate the new Financial Services policy with a new or existing zone.

## Migrating to a new policy version
{: #policy-migration}

When a new Financial Services policy version becomes available, you can adopt it without disrupting your existing compliance monitoring. Review the [release notes](/docs/workload-protection?topic=workload-protection-release-notes) and policy documentation before you migrate to a newer version.

### Recommended approach
{: #policy-migration-approach}

To migrate to a new policy version, complete the following steps:

1. Identify the new policy version that you want to use.
2. Review any new controls and required parameters.
3. Associate the new policy with your existing zone.
4. Allow the initial compliance scan to complete.
5. Review the results and remediate any new findings.
6. After you validate the results, you can optionally remove older policy versions.

You can associate multiple policies with the same zone simultaneously to test and validate a new policy version before you remove the existing policy from the zone. It can take up to 24 hours for the first scan to complete and for the results to become available in the dashboard.
{: note}

### Effect of control updates on policy versions
{: #policy-control-updates}

Control requirements and evaluation logic in {{site.data.keyword.sysdigsecure_short}} are shared across all Financial Services policy versions. Any enhancement, correction, or update to the technical requirements or evaluation logic of a control is applied globally and affects both current and previous policy versions. These updates address identified limitations, improve accuracy, or resolve issues in control evaluation.
{: note}

A control that previously passed can fail after such an update if your environment no longer meets the revised requirements. When this occurs, the remediation guidance for the control explains the failure and describes the corrective actions that you need to take.

### Effort sizing reference
{: #effort-sizing}

Use the effort sizing in this section to estimate the work that is involved in upgrading to a newer policy version. Policy scans for the current and the newer version can run in parallel, so you can identify and remediate gaps that the updated requirements introduce before you fully transition to the newer policy.

The effort sizing is planning guidance only. Use it as a relative indicator. Actual implementation effort can vary significantly based on factors such as environment size, number of workloads, deployment model, operational processes, existing security posture, and the complexity of the required configuration or architectural changes.
{: important}

| Effort size | Description |
|-------------|-------------|
| Small | Changes are typically limited to documentation updates, configuration adjustments, or minor operational tasks with little to no architectural impact. These updates commonly result from enhancements to existing control requirements or evaluation logic. The remediation guidance for the control is generally sufficient to help you understand and address any newly identified compliance gaps. |
| Medium | Changes can require updates across multiple services, identity and access management (IAM) configurations, or the implementation of new controls. The remediation guidance provides the initial direction, but you often need to review the relevant product and service documentation to fully implement the required changes. Coordination across teams or service owners might be necessary. |
| Large | Changes involve significant architectural or operational modifications. Examples include deploying new agents, enabling new platform capabilities, redesigning workload configurations, or introducing new security monitoring components. These updates can require collaboration with infrastructure, platform, and operations teams; testing in non-production environments; change-management approvals; and the development or enhancement of automation to support deployment at scale across large environments. |
{: caption="Effort sizes for upgrading to a newer Financial Services policy version" caption-side="bottom"}

#### Examples of small changes
{: #effort-sizing-small}

* Update IAM permissions.
* Enable an existing service setting.
* Modify a configuration parameter.

#### Examples of medium changes
{: #effort-sizing-medium}

* Implement a new security feature across multiple cloud accounts.
* Update role structures or access models.
* Onboard additional services to satisfy a new control.

#### Examples of large changes
{: #effort-sizing-large}

* Deploy a new {{site.data.keyword.sysdigsecure_short}} agent.
* Roll out runtime protection capabilities across thousands of workloads.
* Redesign workload deployment processes to meet new policy requirements.
* Develop deployment automation to scale configuration changes across large environments.

This sizing is a planning aid, not a commitment of actual implementation effort. Perform your own impact assessment based on your environment, operational practices, change-management processes, and workload complexity.
{: note}

### General steps for using a new Financial Services policy
{: #policy-migration-steps}

The steps to start using a new Financial Services policy depend on whether you already have a zone configured. Choose the scenario that matches your environment.

#### Scenario 1: New {{site.data.keyword.sysdigsecure_short}} deployment
{: #scenario-new-deployment}

If a zone is not yet configured for your environment, complete the following steps:

1. Create a {{site.data.keyword.sysdigsecure_short}} instance.
2. Create a zone that includes:
   * Your {{site.data.keyword.cloud_notm}} account.
   * Resource groups.
   * Workloads.
   * Any additional resources that must be evaluated.
3. Associate the desired Financial Services policy with the zone.
4. Wait for the initial scan to complete.
5. Review the compliance results in the dashboard.

#### Scenario 2: Existing zone
{: #scenario-existing-zone}

If you already have a zone and an existing Financial Services policy, complete the following steps:

1. Identify the new Financial Services policy version that you want to evaluate.
2. Review all new controls and update any required parameters.
3. Verify parameter values for existing configurable controls.
4. Associate the new policy with the existing zone.
5. Allow the first scan to complete.
6. Review the compliance findings and remediation guidance.

After the first scan completes, you can perform the following actions to remediate findings:

1. Review all failed controls.
2. Identify the impacted resources.
3. Review the remediation guidance for each failed control.
4. Implement the required configuration changes.
5. Re-run or wait for the next scheduled evaluation.
6. Confirm that the findings are resolved.
