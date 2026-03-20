---

copyright:
  years: 2026
lastupdated: "2026-02-26"

keywords:

subcollection: pattern-transit-vpc-fortigate

---

{{site.data.keyword.attribute-definition-list}}

# Architecture
{: #architecture}

For this deployment guide, we created the following extensive test environment to simulate traffic flow for each of our connectivity use cases. Here is a diagram:

![Image 1](images/image-01.svg){: caption="Architecture Diagram" caption-side="bottom"}

## Architecture details:
{: #architecture details}

* Transit {{site.data.keyword.vpc_short}}

   A Linux {{site.data.keyword.vsi_is_short}} was deployed for initial connectivity tests. This Ubuntu {{site.data.keyword.vsi_is_short}} was used to simulate basic transparent routing by enabling IP forwarding. Having this simple {{site.data.keyword.vsi_is_short}} allowed us to test and trouble-shoot basic connectivity and functionality of all route tables before adding the Fortigate to the setup.

   The Linux {{site.data.keyword.vsi_is_short}} was replaced by the pair of Fortigate firewalls after connectivity between all components was validated. After adding the Fortigate we simply changed the "next hop" in the route tables from the Ubuntu IP to the IP of the Fortigate.

* Two spoke {{site.data.keyword.vpc_short}}s with a test {{site.data.keyword.vsi_is_short}} in each of them

    "Spokes TGW" the TGW used to connect the Spoke {{site.data.keyword.vpc_short}}s to the transit {{site.data.keyword.vpc_short}}

* External Access (North/South):

    - {{site.data.keyword.dl_short}}: *In order to simulate an on-prem network, a {{site.data.keyword.powerSys_notm}} workspace in Chennai was used; this {{site.data.keyword.powerSys_notm}} is connected to the Transit {{site.data.keyword.vpc_short}} via a {{site.data.keyword.dl_short}} Connect. However, this architecture is flexible enough to use any on-prem to {{site.data.keyword.cloud_notm}} topology a {{site.data.keyword.dl_short}} connectivity*.
        - The DL was terminated directly in the transit {{site.data.keyword.vpc_short}} (no TGW), this allows traffic control with an ingress route table that is separate from the TGW ingress route table.
        - A Linux based {{site.data.keyword.powerSys_notm}} instance was deployed to test traffic.

    - VPN: The external VPN connectivity for management access was simulated using a S2S VPN Gateway installed in an "onprem-mgmt" {{site.data.keyword.vpc_short}}.
        - A S2S VPN gateway was installed in a "mgmt-vpn" {{site.data.keyword.vpc_short}} to simulate the cloud-based VPN endpoint that the "on-premise" VPN connects to.
        - These two {{site.data.keyword.vpc_short}}s were only connected with each other over the public Internet using the S2S VPN connection (no {{site.data.keyword.tg_short}} connections between these {{site.data.keyword.vpc_short}}s)
        - "TGW Mgmt VPN" that was created to connect the management {{site.data.keyword.vpc_short}} and VPN connection to the Transit {{site.data.keyword.vpc_short}}
        - We utilised the new "dynamic route" based VPN connection type that uses BGP based connectivity (GRE tunnels) into the TGW

* Public Access: An external system was used to test public connectivity over the Internet (laptop without VPN). Public address ranges (PARs) were used in the transit {{site.data.keyword.vpc_short}} to provide the firewall with public IP connectivity.

* Internal access
   - Spoke to spoke (East/West): Traffic test included traffic between spokes that is forced through the firewall for inspection
   - Management to spokes: All traffic from the management {{site.data.keyword.vpc_short}} traversed the firewall
