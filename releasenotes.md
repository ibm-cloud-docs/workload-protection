---

copyright:
  years:  2023, 2026
lastupdated: "2026-12-04"

keywords: release notes, IBM Cloud, workload protection updates, cloud security, Sysdig Secure enhancements

subcollection: workload-protection

content-type: release-note

---

{{site.data.keyword.attribute-definition-list}}

# Release notes for {{site.data.keyword.sysdigsecure_full_notm}}
{: #release-notes}

Stay up-to-date with the latest updates and enhancements to {{site.data.keyword.sysdigsecure_full_notm}}, including new features, improvements, and security fixes.
{: shortdesc}

## December 2026
{: #workload-protection-dec26}

## 4 December 2026
{: #workload-protection-dec426}
{: release-note}

Near real-time cloud security posture management (CSPM) is now available
:   Near real-time CSPM reduces the gap between a resource change and its compliance finding by routing configuration-change events to {{site.data.keyword.sysdigsecure_short}} within minutes, rather than waiting for the next scheduled scan cycle. For more information, see [Enabling near real-time CSPM](/docs/workload-protection?topic=workload-protection-tutorial-enable-rt-cspm-v2).

## October 2026
{: #workload-protection-oct26}

## 29 October 2026
{: #workload-protection-oct2926}
{: release-note}

{{site.data.keyword.cloud_notm}} Framework for Financial Services v2.0
:   {{site.data.keyword.sysdigsecure_short}} now includes a new posture policy to continuously track compliance of the {{site.data.keyword.cloud_notm}} Framework for Financial Services v2.0.



## 1 October 2026
{: #workload-protection-oct0126}
{: release-note}

Supply Chain Findings for license and end-of-life risk (Technical Preview)
:   {{site.data.keyword.sysdigsecure_short}} adds a new **Attack Surface > Supply Chain Findings** page that lists license and end-of-life (EOL) findings across pipeline, registry, and runtime. The page is enabled by default and requires the **Scan Results** (Read) permission.

    Each package license is classified into one of nine categories, and a finding is raised at a fixed severity: **Critical** for Network Copyleft and Commercial Restriction, **Medium** for Proprietary, Restricted Use, and Copyleft, **Low** for Ambiguous, and **Negligible** for unrecognized licenses. Permissive and Weak Copyleft licenses do not raise a finding. When a package declares more than one license, the most restrictive license sets the finding, and the finding details list every license.

    EOL findings are raised for operating systems and the Go runtime that have reached end of life (**High**) or reach it within 90 days (**Medium**).

    You can group findings by package, image, or runtime resource, and filter by severity, stage, finding type, license category, license name (SPDX ID), cluster, namespace, and resource name. A new **Supply Chain Findings** tab is also available in the Resource Details and Component Details drawers.

    License findings currently cover Python, JavaScript, and RPM packages. License findings require Sysdig CLI Scanner v1.30.0, Cluster Shield v1.26.0, Host Shield v14.8.0, or later. Earlier versions do not report licenses.

    For more information, see [Supply Chain Findings](https://docs.sysdig.com/en/sysdig-secure/supply-chain-findings/){: external} and [License classification](https://docs.sysdig.com/en/sysdig-secure/license-classification/){: external}.

## September 2026
{: #workload-protection-sep26}

## 22 September 2026
{: #workload-protection-sep2226}
{: release-note}

Zones v2 API is now available; v1 Zones APIs are deprecated
:   {{site.data.keyword.sysdigsecure_short}} introduces a new Zones v2 API for grouping resources into Zones with structured filter expressions. As of September 2026, the v1 Zones APIs are deprecated and will be removed by March 31, 2027. For more information, see the [Zones API reference](/docs/apis/workload-protection#list-platform-zones). The Terraform provider is updated to use the v2 API through the [`sysdig_secure_zone`](https://registry.terraform.io/providers/sysdiglabs/sysdig/latest/docs/resources/secure_zone){: external} resource.

## 17 September 2026
{: #workload-protection-sep1726}
{: release-note}

Vulnerability Catalog
:   {{site.data.keyword.sysdigsecure_short}} adds a Vulnerability Catalog that you can use to search for any CVE known to {{site.data.keyword.sysdigsecure_short}}, independent of your scan results. Each CVE is enriched with Sysdig-normalized severity, exploit and CISA Known Exploited Vulnerabilities (KEV) signals, and per-vendor affected package ranges. The catalog is updated automatically with each vulnerability database update.

    To browse the catalog in the UI, go to **Policies > Vulnerability Catalog**. For more information, see the [{{site.data.keyword.sysdigsecure_short}} API reference](/apidocs/workload-protection#list-vulnerability-cves).

## 16 September 2026
{: #workload-protection-sep1626}
{: release-note}

Standalone binary scanning
:   {{site.data.keyword.sysdigsecure_short}} now detects vulnerabilities in executables that were not installed by a package manager, such as Redis, NGINX, OpenSSL, or Node.js binaries copied into a distroless or scratch image. Identified binaries are reported as Application components with a name, version, and hash, and receive vulnerability findings like any other component. The scanner identifies 69 applications, and more are added with each release. Binaries installed by a package manager and Go build metadata were already covered.

    Two new rules are available under **Component Content** in Rule Bundles: **Binary Allow List** fails an asset that contains a binary outside your approved set, and **Binary Deny List** fails an asset that contains a blocked binary. Rules match on the binary name, path, or hash. Entries in a Binary Deny List rule are combined with AND logic, so use one Binary Deny List rule per binary.

    Standalone binary scanning is enabled by default in Sysdig CLI Scanner v1.30.0 or later. Use v1.30.1 or later to avoid false positive vulnerabilities on Python interpreters and shared libraries. Support for other scanners follows in later releases. After you upgrade, finding counts can increase on assets that previously showed none, and assets that passed a policy can start to fail it, including in pipeline gates and the admission controller. Some binaries are identified without any associated vulnerabilities. This feature does not decompile binaries or detect malware.

    For more information, see [Standalone binary scanning](https://docs.sysdig.com/en/sysdig-secure/standalone-binary-scanning/){: external} and [Binary Allow List and Binary Deny List rules](https://docs.sysdig.com/en/sysdig-secure/policies/vulnerability_policies/rules/#binary-allow-list){: external}.

## July 2026
{: #workload-protection-jul26}

## 16 July 2026
{: #workload-protection-jul1626}
{: release-note}

Changes to {{site.data.keyword.cloud_notm}} CSPM controls for Context Based Restrictions
:   All posture controls related to CBR now fail by default. To make them pass, navigate to **Policies > Posture controls**, select the corresponding control, and add the necessary parameters.

## June 2026
{: #workload-protection-jun26}

## 12 June 2026
{: #workload-protection-jun1226}
{: release-note}

Software Lifecycle and End-of-Life Visibility for OS and Go Runtime
:   {{site.data.keyword.sysdigsecure_short}} Vulnerability Management now surfaces end-of-life (EOL) information for supported operating systems and the Go runtime. Lifecycle status appears in the Resource Details drawer (Components tab), component details, Findings Details drawer, scan result side panel, CLI scanner JSON output, and the Scan Results API.

    Each component is classified as **Active**, **Approaching End of Life** (within 90 days), or **End of Life**. When a component is approaching EOL, the number of remaining days is displayed.

    A new **Component Lifecycle** rule type is available in Rule Bundles. Use it to fail a policy evaluation when a component is past EOL or within 90 days of it. To enforce both conditions, add two Component Lifecycle rules to the same bundle.

    Evaluating Component Lifecycle rules in the CLI requires Sysdig CLI Scanner v1.27.1 or later. Earlier versions ignore the rule during policy evaluation.

    For more information, see [VM lifecycle visibility](https://docs.sysdig.com/en/sysdig-secure/vm-lifecycle-visibility/){: external}.

## April 2026
{: #workload-protection-apr26}

## 26 April 2026
{: #workload-protection-apr2626}
{: release-note}

Now Generally Available: Cloud Detection and Response for {{site.data.keyword.cloud_notm}}
:   {{site.data.keyword.sysdigsecure_short}} now provides near real-time threat detection and response (CDR) for {{site.data.keyword.cloud_notm}} audit logs. CDR ingests Activity Tracker events applying detection rules to identify threats such as privilege escalation, lateral movement, and suspicious API activity. For more information, see [Enabling Detection and Response for {{site.data.keyword.cloud_notm}}](/docs/workload-protection?topic=workload-protection-cdr-about).

## 21 April 2026
{: #workload-protection-apr2126}
{: release-note}

Resource Ownership
:   {{site.data.keyword.sysdigsecure_short}} now supports Resource Ownership, enabling automatic identification of who is responsible for a specific resource based on infrastructure metadata such as Kubernetes labels or cloud tags. Configure **Owner Keys** (for example, `compliance.owner` or `maintainer`) **Settings > Resource Ownership** to automatically map resources to their owners across your inventory and Graph Search. Ownership information is queryable via SysQL and surfaces in the Inventory view, supporting both operational visibility and ticket routing workflows. You can define up to 10 owner keys and 10 ticket assignee keys per instance.

## 1 April 2026
{: #workload-protection-apr0126}
{: release-note}

Improved Main Dashboard
: Introducing an improved main dashboard that provides a clearer separation between day‑to‑day security workflows and administration. This is a navigation‑only update and does not affect existing data, policies, configurations, or functionality.

## March 2026
{: #workload-protection-mar26}

## 17 March 2026
{: #workload-protection-mar1726}
{: release-note}

AI Agent Threat Detection
:   You can now detect suspicious behavior from AI agents (Codex, Gemini CLI, Claude Code) using our latest Runtime Policies. Enable these protections today under Policies > Runtime Policies.

File Integrity Monitoring (FIM) Runtime detections
:   A new runtime detection type, File Integrity Monitoring (FIM), is now available. You can configure this feature by creating FIM Policies (requires agent version 14.3 or higher). This detection helps you meet PCI DSS Requirements 10.5.5 and 11.5.

New posture report is now available
:   {{site.data.keyword.sysdigsecure_short}} now supports the `Resource Posture Report (Per Requirement view)`, which includes a comprehensive list of findings for all your posture results, categorized by policy, requirement, control and resource.

## December 2025
{: #workload-protection-dec25}


## 9 December 2025
{: #workload-protection-dec0925}
{: release-note}

Vulnerability Management rules now support complex image label validation
:   {{site.data.keyword.sysdigsecure_short}} vulnerability rule bundles for `Image Label` now allows you to verify the label and its value and ensure no conflicting labels exist.


## November 2025
{: #workload-protection-nov25}

## 18 November 2025
{: #workload-protection-nov1825}
{: release-note}

Vulnerability Management reports are now available in the Scheduler Manager
:   {{site.data.keyword.sysdigsecure_short}} reporting platform now provides the following vulnerability management reports:
    * Runtime: Kubernetes workloads and host vulnerability findings detected via agent in runtime.
    * Pipeline: Container image vulnerability findings from your CI/CD integrations.
    * Registry: Container image vulnerability findings from your container registries.

Threat Intelligence feed
:   The new {{site.data.keyword.sysdigsecure_short}} Threat Intelligence page automatically identifies emerging high profile risks with insights from misconfigurations, vulnerabilities, zero-days and active attacks that are affecting your environment. Each detection includes the impacted platforms, number of affected hosts or packages and a link to learn more about the impact.

## 4 November 2025
{: #workload-protection-nov0425}
{: release-note}

Image Signature Validation for Admission Control of Kubernetes Workloads
:    {{site.data.keyword.sysdigsecure_short}} now supports Image Signature Validation to ensure that only trusted and verifiable container images are deployed to your Kubernetes and OpenShift clusters.

    * This new capability, powered by Cosign, lets you enforce signature verification at admission time using trusted sources like Red Hat Trusted Artifact Signer (RHTAS), GitHub + Sigstore, or a self-hosted Sigstore instance.
    * Available starting with Cluster Shield 1.17.0, Image Signature Validation integrates with the {{site.data.keyword.sysdigsecure_short}} Admission Controller to strengthen supply chain security by preventing unsigned or tampered images before they reach your critical environments.
    * For more information, see the [Image Signature Validation Policy](/docs/sysdig-secure/policies/supply_chain_policies/image-signature-validation/){: external}.



## September 2025
{: #workload-protection-sep25}

## 26 September 2025
{: #workload-protection-sep2625}
{: release-note}

Resource Group ID is now supported to scope in zones
:   You can now scope your {{site.data.keyword.cloud_notm}} zones with resource group IDs in {{site.data.keyword.sysdigsecure_short}}. Learn more about setting scope in [Zones](https://docs.sysdig.com/en/sysdig-secure/zones/){: external}.

## August 2025
{: #workload-protection-aug25}

## 4 August 2025
{: #workload-protection-aug0425}
{: release-note}

{{site.data.keyword.cloud_notm}} Framework for Financial Services v2.0
:   {{site.data.keyword.sysdigsecure_short}} now includes a new posture policy to continuously track compliance of Financial Services v2.0.

## July 2025
{: #workload-protection-july25}

## 10 July 2025
{: #workload-protection-july1025}
{: release-note}

Now Generally Available: Admission Controller
:   {{site.data.keyword.sysdigsecure_short}} now provides a new Admission Controller, delivering powerful deploy-time security enforcement across Kubernetes environments. You can use Admission Controller to integrate Kubernetes Security Posture Management (KSPM) and Vulnerability Management (VM) into your deployment workflows. Admission Controller enables a shift-left approach by preventing risky configurations and vulnerable images from reaching production. The Admission Controller has the following features:

    * Deploy-time image scanning. Admission Controller integrates with scan policies to evaluate images at deployment time, blocking workloads that use images with CVEs, misconfigurations, or policy violations. Workloads are rejected before scheduling to a node, eliminating unnecessary risk.
    * Kubernetes audit logging. This feature enables Audit Detections to record API-level admission decisions, including who attempted deployments, when, and why actions were allowed or blocked. This provides a complete audit trail for security investigations and policy tuning. See also: [Kubernetes Audit Logging](https://docs.sysdig.com/en/sysdig-secure/classic-audit-logging/){: external}.
    * Kubernetes posture enforcement. This feature applies posture policies to define best practices, such as preventing privileged containers, enforcing non-root users, or applying resource limits. The Admission Controller evaluates these policies during admission and blocks non-compliant deployments. You can assign different policies per zone to account for environment-specific constraints (for example, staging versus production).


## June 2025
{: #workload-protection-june25}

## 27 June 2025
{: #workload-protection-june2725}
{: release-note}

Automatically detect {{site.data.keyword.cloud_notm}} Virtual Servers for VPC that are exposed
:    {{site.data.keyword.sysdigsecure_short}} now detects Virtual Servers for VPC that are exposed as part of the Network Exposure module. This update enhances visibility for {{site.data.keyword.cloud_notm}} customers by enabling identification and analysis of publicly exposed virtual servers, closing a critical security gap in multi-cloud environments. Exposed virtual servers can be analyzed under Inventory or Search.

Threats module is now available in {{site.data.keyword.sysdigsecure_short}}
:   Threats combine related security signals into a single, actionable security incident. It provides context driven correlation, such as Kubernetes workloads or attack phases. This consolidation accelerates understanding the scope and criticaly of threats. You can automate responses such as sending notifications when a new threat is discovered by using Automations under Policies.


## May 2025
{: #workload-protection-may25}

## 23 May 2025
{: #workload-protection-may2325}
{: release-note}

[IBM Cloud Shell settings](/docs/account?topic=account-shell-settings) are now supported for {{site.data.keyword.cloud_notm}} CSPM
:   {{site.data.keyword.sysdigsecure_short}} now ingests your {{site.data.keyword.cloud_notm}} Shell settings as part of Cloud Security Posture Management (CSPM). This enhancement enables you to validate the Cloud Shell locations and features with three new posture controls or by creating custom controls for more flexibility.

## 21 May 2025
{: #workload-protection-may2125}
{: release-note}

Automatically onboard new {{site.data.keyword.cloud_notm}} accounts for {{site.data.keyword.cloud_notm}} Enterprise
:   {{site.data.keyword.sysdigsecure_full_notm}} now automatically discovers and onboards newly created active IBM Cloud accounts, helping ensure your cloud environment is up-to-date without manual intervention. {{site.data.keyword.sysdigsecure_short}} performs this synchronization every 24 hours, onboarding new accounts and offboarding those that have been removed from your {{site.data.keyword.cloud_notm}} Enterprise. Resources associated with removed accounts will also be deleted from inventory.

## April 2025
{: #workload-protection-apr25}

## 12 April 2025
{: #workload-protection-apr1225}
{: release-note}

Updates to the {{site.data.keyword.sysdigsecure_full_notm}} infrastructure
:   {{site.data.keyword.sysdigsecure_full_notm}} is upgrading its network load balancers and service endpoints infrastructure. With this change the regional endpoints (public and private) use new virtual IP addresses. Action might be required when accessing {{site.data.keyword.sysdigsecure_full_notm}}:

    * If you use an IP address other than the URL domain name
    * If you have IP-based allowlists or firewall rules running in your environment
    * If you have IP address-specific routing

    For details on the changes and the new IP addresses, check out [Endpoints](/docs/workload-protection?topic=workload-protection-supported-endpoints).



### 7 April 2025
{: #workload-protection-apr725}
{: release-note}

Posture for Windows Servers
:   This feature provides compliance scanning for standalone Windows Server hosts, enabling security and regulatory compliance checks for Windows environments. With this release, CIS Windows Server 2022 Benchmark v3.0.0 and CIS Windows Server 2019 Benchmark v3.0.1 Posture policies are provided. For installation, see [Managing the {{site.data.keyword.sysdigsecure_short}} agent on Windows Servers](/docs/workload-protection?topic=workload-protection-agent-deploy-windows).

Host Scanning for Windows Servers
:   This feature provides coverage for Windows Server operating system vulnerabilities sourced from [Microsoft Security Response Center](https://www.microsoft.com/en-us/msrc){: external}. In addition, the Windows {{site.data.keyword.sysdigsecure_short}} agent detects any non operating-system package vulnerabilities. A single agent supports both Posture and Host Scanning features. For installation, see [Managing the {{site.data.keyword.sysdigsecure_short}} agent on Windows Servers](/docs/workload-protection?topic=workload-protection-agent-deploy-windows).

Power Virtual Server Cloud Security Posture Management
:   {{site.data.keyword.sysdigsecure_short}} now supports PowerVS resources as part of its Cloud Security Posture Management (CSPM) feature. Supported resources includes PowerVS Workspaces, Instances, Instance Volumnes, Networks, Network Security Groups and Public Networks. Any existing {{site.data.keyword.sysdigsecure_short}} with {{site.data.keyword.cloud_notm}} CSPM enabled will automatically begin collecting PowerVS resources.

## March 2025
{: #workload-protection-mar25}

### 27 March 2025
{: #workload-protection-mar2725}
{: release-note}

Tenant-Aware Hierarchical Posture Scanning
:   {{site.data.keyword.cloud_notm}} is introducing Tenant-Aware Hierarchical Posture Scanning, a new capability designed to streamline posture management in multi-tenant environments. This feature allows parent tenants to seamlessly integrate posture scanning results from child tenants, ensuring consistent policy application and reporting while eliminating the need for complex cross-region data transfers. To activate the Tenant-Aware Hierarchical Posture Scanning feature, customers must contact {{site.data.keyword.cloud_notm}} Support. Our team will assist with enabling the feature and guiding you through the setup process to ensure smooth integration into your environment.

In-Use for Linux Hosts is now available in {{site.data.keyword.cloud_notm}}
:   Starting with {{site.data.keyword.cloud_notm}} Linux v13.8.0, you can recognize In-Use Packages on hosts. This addition extends {{site.data.keyword.cloud_notm}} coverage and helps reduce scope of vulnerabilities you should care about first for remediation; further reducing noise in an ever expanding VM landscape.

### 19 March 2025
{: #workload-protection-mar1925}
{: release-note}

Resource Report (CSV) is now available in {{site.data.keyword.sysdigsecure_short}}
:   Resource Report generates a CSV that includes Compliance results with the resource details: Name, CRN, Control status, remediation, posture policy, resource labels and many more details. Scope the report to the policy you prefer: Financial Services framework, CIS Benchmark for IBM Cloud or Kubernetes, DORA or PCI that you can schedule daily, weekly or monthly. Start today by accessing your {{site.data.keyword.sysdigsecure_short}} UI and navigating to the **Reporting** page and selecting **New Schedule**.

## February 2025
{: #workload-protection-feb2025}

### 26 February 2025
{: #workload-protection-feb2625}
{: release-note}

Deprecation of v1beta1 APIs for Scanning Engine
:   As of 25 February 2025, the following APIs are deprecated:

- /secure/vulnerability/v1beta1/runtime-results
- /secure/vulnerability/v1beta1/registry-results
- /secure/vulnerability/v1beta1/pipeline-results
- /secure/vulnerability/v1beta1/results/<result-id>

The API v1 enhances consistency and alignment with platform API standards, and offers improved response schema:

- /secure/vulnerability/v1/runtime-results
- /secure/vulnerability/v1/registry-results
- /secure/vulnerability/v1/pipeline-results
- /secure/vulnerability/v1/results/<result-id>

If you are currently working with v1beta1 APIs, you must migrate to the new APIs by 1 September, 2025.

### 18 February 2025
{: #workload-protection-feb1825}
{: release-note}

Custom Risks for {{site.data.keyword.cloud_notm}}
:   Custom Risks empowers your security team to tackle unique security challenges by defining, writing, and executing custom risk patterns. Create adaptive queries tailored to your specific environment and risk tolerance, then build graph queries and save them as Custom Risks for ongoing management. Start today by accessing your {{site.data.keyword.sysdigsecure_short}} UI and navigating to the **Risks** page and selecting **Custom Risks**.

Graph Search for {{site.data.keyword.cloud_notm}}
:   This feature lets you explore and access data on GraphDB by querying entities and relationships with SysQL, including all {{site.data.keyword.cloud_notm}} findings. The intuitive query builder ensures a seamless experience and lets you proactively identify risky patterns before they escalate into full-fledged threats. Start today by accessing your {{site.data.keyword.sysdigsecure_short}} UI and navigating to the **Inventory** page and selecting **Search**.

Posture management for Oracle Cloud Infrastructure (OCI)
:   {{site.data.keyword.sysdigsecure_short}} now provides out-of-the-box posture policies and controls for Oracle Cloud Infrastructure (OCI), including graph-based security analytics and custom risks.

### 13 February 2025
{: #workload-protection-feb1325}
{: release-note}

Information Technology Security Guidance (ITSG-33) now available in {{site.data.keyword.sysdigsecure_short}}
:   {{site.data.keyword.sysdigsecure_short}} now provides an out-of-the-box policy and controls for Information Technology Security Guidance (ITSG-33). This policy can be leveraged to manage the overall posture for hybrid multicloud environments including {{site.data.keyword.cloud_notm}}, AWS, Azure, GCP, Kubernetes and Linux.

## January 2025
{: #workload-protection-jan2025}

### 13 January 2025
{: #workload-protection-jan1325}
{: release-note}

Posture Management for AIX servers on PowerVS
:   SCC {{site.data.keyword.sysdigsecure_short}} now provides posture compliance for AIX operating system, including multiple out-of-the-box policies
For more information, check out [Managing the {{site.data.keyword.sysdigsecure_short}} agent in AIX on PowerVS](/docs/workload-protection?topic=workload-protection-agent-deploy-aix-powervs).

Compliance Readiness Report
:   You can generate a PDF of the Compliance Readiness Report, providing an overview of the current state of a compliance policy. The report highlights the status of passing requirements and controls, along with the count of passing and failing resources for each control.

Malware Control Policy
:   SCC {{site.data.keyword.sysdigsecure_short}} is releasing a new Runtime Threat Policy for Malware Detection.
You can now detect Malware being executed in your environment by detecting the known malware hashes and utilize YARA rules to enhance the detection capabilities.
Create a new **Malware Control Policy** under Policies > Runtime Policies.

## October 2024
{: #workload-protection-oct24}

### 10 October 2024
{: #workload-protection-oct1024}
{: release-note}

Now Generally Available: Posture Management for IBM Cloud in SCC {{site.data.keyword.sysdigsecure_short}}
:   SCC {{site.data.keyword.sysdigsecure_short}} now provides posture management (CSPM) for IBM Cloud resources with regulatory and industry leading out-of-the-box policies, a unified compliance posture dashboard with detailed remediation guidance and a comprehensive view of assets across hybrid multicloud.

For more information, check out [About IBM Cloud Security Posture Management (CSPM)](/docs/workload-protection?topic=workload-protection-about).

## September 2024
{: #workload-protection-sep24}

### 30 September 2024
{: #workload-protection-sep3024}
{: release-note}

Full custom controls for CSPM
:   You can now create Custom Controls for CSPM via Terraform. Define your REGO code, remediation playbooks and severity from scratch to meet your compliance requirements

Package Deny List for Vulnerability rules
:   The new Package Deny list vulnerability rule lets you control which packages are allowed in your codebase.
    By defining these rules, you can enforce stricter security measures and maintain tighter control over your software artifacts.

New Posture Policies
:   {{site.data.keyword.sysdigsecure_short}} now includes Posture Policies for Bottlerocket, Rocky Linux 9, Ubuntu 20, Ubuntu 22, RHEL 8, and RHEL 9.
    These new policies are designed to help you maintain security compliance across a broader range of Linux distributions.

## August 2024
{: #workload-protection-aug24}

### 20 August 2024
{: #workload-protection-aug2024}
{: release-note}

Identify Network Exposure in Inventory
:   The new added Network Exposure tab in Inventory shows the reason and how resources are exposed. It supports Hosts and Workloads.

Resource Packages in Inventory
:   You can now use the Packages module in Inventory to track the vulnerabilities and the analyzed packages of your images.

    In addition, you can filter by Package to find all workloads with a specific package in your environment.

:   Layered Analysis
{{site.data.keyword.sysdigsecure_short}} now analyzes the image hierarchy exposing the layer each vulnerability has been identified or from which packages introduce each layer.
Better ownership and remediation details are included now by differentiating the base image and application layers and including a new set of recommendations to fix the major issues identified in the image.

## July 2024
{: #workload-protection-july24}

### 8 July 2024
{: #workload-protection-july0824}
{: release-note}

{{site.data.keyword.sysdigsecure_full}} now supports Cloud Security Posture Management (CSPM) for {{site.data.keyword.cloud_notm}} resources with the {{site.data.keyword.cloud_notm}} Framework for Financial Services, Digital Operational Resilience Act (DORA), CIS {{site.data.keyword.cloud_notm}} Foundations Benchmark, PCI, and many other industry related or best practices standards.

## April 2024
{: #workload-protection-apr24}

### 16 April 2024
{: #workload-protection-apr1624}
{: release-note}

{{site.data.keyword.sysdigsecure_short}} announces support for [Risks](https://docs.sysdig.com/en/sysdig-secure/risks/){: external}, a module that consolidates all findings from your multi-cloud environment and includes an attack path analysis to help you prioritize the major detected risks.

### 29 April 2024
{: #workload-protection-apr2924}
{: release-note}

{{site.data.keyword.sysdigsecure_short}} announces support for [Managing the {{site.data.keyword.sysdigsecure_short}} agent in Linux on PowerVS](/docs/workload-protection?topic=workload-protection-agent-deploy-linux-powervs).

## February 2024
{: #workload-protection-feb24}

### 8 February 2024
{: #workload-protection-feb0824}
{: release-note}

{{site.data.keyword.sysdigsecure_short}} announces the ability to [deploy and manage an agent on Satellite using a Helm chart](/docs/workload-protection?topic=workload-protection-agent-deploy-satellite).

### 20 February 2024
{: #workload-protection-feb2024}
{: release-note}

{{site.data.keyword.sysdigsecure_short}} announces support for [Inventory](https://docs.sysdig.com/en/docs/sysdig-secure/inventory/){: external}, a detailed view of all your resources across your multi-cloud environments (AWS, Azure and Google Public Cloud), Kubernetes environments (such as IKS, ROKS, or any other Kubernetes platform) as well as your container images.

## January 2024
{: #workload-protection-jan24}

### 18 January 2024
{: #workload-protection-jan1624}
{: release-note}

Deprecation of Sysdig Secure + Monitor plan in IBM Cloud Monitoring
: As of 18 January 2024, the Graduated Tier - Sysdig Secure + Monitor plan in IBM Cloud Monitoring is deprecated. For current {{site.data.keyword.sysdigsecure_short}} users, there is no change to functionality. However, if you are currently working with the Sysdig Secure through IBM Cloud Monitoring, you must move to a {{site.data.keyword.sysdigsecure_short}} based plan by the 18 August 2024 to maintain the same functionality. For more information about the transition see [the frequently asked questions](/docs/monitoring?topic=monitoring-faq#faq_4).

Deprecation of version 1 of the scanning engine
:   As of 18 January 2024, Version 1 of the scanning engine in {{site.data.keyword.sysdigsecure_short}} is deprecated. The functionality is replaced by a new scanning engine with better performance and more capabilities. Any new instances that are created starting today are automically configured to use the new engine. If you are currently working with an existing instance, you must migrate to the new engine by 18 January, 2025. When you migrate, you must also move from the legacy node-analyzer to the new one. In some cases, uninstalling and reinstalling by using Helm is the simplest approach. If you are working with a pipeline or registry scanning, you will need to start using the new scanning components. [Learn more about scanning engines](https://docs.sysdig.com/en/docs/sysdig-secure/scanning/new-scanning-engine/){: external}.

## September 2023
{: #workload-protection-sep23}

### 18 September 2023
{: #workload-protection-sep1823}
{: release-note}

New vulnerability scanning engine available
:   {{site.data.keyword.sysdigsecure_short}} announces the new vulnerability scanning engine is now available.

## May 2023
{: #workload-protection-may23}

### 10 May 2023
{: #workload-protection-may1023}
{: release-note}

Availability in additional regions
:   {{site.data.keyword.sysdigsecure_short}} is available for use in [multiple regions.](/docs/workload-protection?topic=workload-protection-supported-regions)

## April 2023
{: #workload-protection-apr23}

### 14 April 2023
{: #workload-protection-apr1423}
{: release-note}

Limited availability
:   {{site.data.keyword.sysdigsecure_short}} is available for limited use in the `us-east` region.
