---

copyright:
  years: 2025
lastupdated: "2026-02-26"

keywords:

subcollection: pattern-transit-vpc-fortigate

---

{{site.data.keyword.attribute-definition-list}}

# Architecture
{: #architecture}

For this deployment guide, we created the following extensive test environment to simulate traffic flow for each of our connectivity use cases. Here is a diagram:

![Image 1](images/image-01.svg){: caption="Image 1" caption-side="bottom"}

## Architecture details:
{: #architecture details}

* Transit VPC

    A Linux VSI was deployed for initial connectivity tests. This Ubuntu VSI was used to simulate basic transparent routing by enabling IP forwarding. Having this simple VSI allowed us to test and trouble-shoot basic connectivity and functionality of all route tables before adding the Fortigate to the setup.

  The Linux VSI was replaced by the pair of Fortigate firewalls after connectivity between all components was validated. After adding the Fortigate we simply changed the "next hop" in the route tables from the Ubuntu IP to the IP of the Fortigate.  

* Two spoke VPCs with a test VSI in each of them

    "Spokes TGW" the TGW used to connect the Spoke VPCs to the transit VPC  

* External Access (North/South):

    - Direct Link: *In order to simulate an on-prem network, a PowerVS workspace in Chennai was used; this PowerVS is connected to the Transit VPC via a Direct Link Connect. However, this architecture is flexible enough to use any on-prem to IBM Cloud topology a Direct Link connectivity*.  
        - The DL was terminated directly in the transit VPC (no TGW), this allows traffic control with an ingress route table that is separate from the TGW ingress route table.  
        - A Linux based PowerVS instance was deployed to test traffic.  

    - VPN: The external VPN connectivity for management access was simulated using a S2S VPN Gateway installed in an "onprem-mgmt" VPC.  
        - A S2S VPN gateway was installed in a "mgmt-vpn" VPC to simulate the cloud-based VPN endpoint that the "on-premise" VPN connects to.  
        - These two VPCs were only connected with each other over the public Internet using the S2S VPN connection (no Transit Gateway connections between these VPCs)  
        - "TGW Mgmt VPN" that was created to connect the management VPC and VPN connection to the Transit VPC  
        - We utilised the new "dynamic route" based VPN connection type that uses BGP based connectivity (GRE tunnels) into the TGW    

* Public Access: An external system was used to test public connectivity over the Internet (laptop without VPN). Public address ranges (PARs) were used in the transit VPC to provide the firewall with public IP connectivity.

* Internal access
  - Spoke to spoke (East/West): Traffic test included traffic between spokes that is forced through the firewall for inspection
  - Management to spokes: All traffic from the management VPC traversed the firewall
