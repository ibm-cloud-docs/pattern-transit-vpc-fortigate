---

copyright:
  years: 2025
lastupdated: "2026-02-26"

keywords:

subcollection: pattern-transit-vpc-fortigate

---

{{site.data.keyword.attribute-definition-list}}

# Overview
{: #overview}

This deployment guide provides a specific implementation scenario for securing multiple landing zones using a transit {{site.data.keyword.vpc_short}} architecture with FortiGate firewalls on {{site.data.keyword.cloud_notm}}. Building upon the foundational concepts presented in the [Securing multiple landing zones with a transit VPC and advanced security capabilities](https://cloud.ibm.com/docs/pattern-transit-vpc?topic=pattern-transit-vpc-transit-vpc) whitepaper, this guide demonstrates a practical deployment using FortiGate Next-Generation Firewalls (NGFW) as the security appliance within the transit {{site.data.keyword.vpc_short}}. The guide covers the complete architecture design, detailed deployment steps, and configuration procedures for implementing high-availability FortiGate clusters to inspect and control traffic flows between landing zones, on-premises networks, and the internet, providing enterprise-grade security and network segmentation for multi-tenant cloud environments.
