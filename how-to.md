---

copyright:
  years: 2026
lastupdated: "2026-02-26"

keywords:

subcollection: pattern-transit-vpc-fortigate

---

{{site.data.keyword.attribute-definition-list}}

# Deployment
{: #deployment}


## FortiGate Deployment (HA Single Zone)
{: #fortigate-deployment-ha-single-zone}

In order to deploy the FortiGate appliance in HA mode (Active/Passive), select this offering in the catalog.

![Image 2](images/image-02.png){: caption="Image 2" caption-side="bottom"}

You'll be presented with a set of parameters that you must specify to correctly deploy and configure the appliances. An {{site.data.keyword.bplong}} workspace will be created automatically to run a Terraform script.

Here is the list of the parameters:

| Variable | Description | Value |
|----------|-------------|-------|
| CLUSTER_NAME | Name of the cluster (must be lowercase) | fortigate-transit-vpc |
| FGT1_STATIC_IP_PORT1 | The static IP address to be assigned to Port 1 of the Primary (ACTIVE) FortiGate | 10.0.0.10 |
| FGT1_STATIC_IP_PORT2 | The static IP address to be assigned to Port 2 of the Primary (ACTIVE) FortiGate | 10.0.1.10 |
| FGT1_STATIC_IP_PORT3 | The static IP address to be assigned to Port 3 of the Primary (ACTIVE) FortiGate | 10.0.2.10 |
| FGT1_STATIC_IP_PORT4 | The static IP address to be assigned to Port 4 of the Primary (ACTIVE) FortiGate | 10.0.3.10 |
| FGT2_STATIC_IP_PORT1 | The static IP address to be assigned to Port 1 of the Secondary (PASSIVE) FortiGate | 10.0.0.20 |
| FGT2_STATIC_IP_PORT2 | The static IP address to be assigned to Port 2 of the Secondary (PASSIVE) FortiGate | 10.0.1.20 |
| FGT2_STATIC_IP_PORT3 | The static IP address to be assigned to Port 3 of the Secondary (PASSIVE) FortiGate | 10.0.2.20 |
| FGT2_STATIC_IP_PORT4 | The static IP address to be assigned to Port 4 of the Secondary (PASSIVE) FortiGate | 10.0.3.20 |
| FGT1_PORT4_MGMT_GATEWAY | The gateway IP address for Port 4 (HA management port) on the primary (ACTIVE) | 10.0.3.1 |
| IBMCLOUD_API_KEY | The {{site.data.keyword.cloud_notm}} API Key to be used for the SDN Connector on FortiGate | |
| NETMASK | The subnet mask for the static IP address and NIC of each FortiGate (for all the interfaces) | 255.255.255.0 |
| PROFILE | The {{site.data.keyword.cloud_notm}} {{site.data.keyword.vsi_is_short}} profile for the FortiGate appliances; default is cx2-2x4 | cx2-2x4 |
| REGION | The {{site.data.keyword.cloud_notm}} region for the deployment | eu-de |
| RESOURCE_GRP | The Resource Group Name to attach to the FortiGate instances | andygroth-rg |
| SECURITY_GROUP | The Security Group to attach to all the FortiGate instance Network Interfaces | chatting-vast-exclude-posted |
| SSH_PUBLIC_KEY | The name of the SSH public key to be used (previously created) | andy-key |
| SUBNET_1 | The ID of the subnet used for port1 on the FortiGate | 02b7-50aacd19-111e-4dbb-af40-e9414856326b |
| SUBNET_2 | The ID of the subnet used for port2 on the FortiGate | 02b7-6a452ae6-6dbd-4e4f-b168-447a13335feb |
| SUBNET_3 | The ID of the subnet used for port3 on the FortiGate | 02b7-e3a8d46c-06ed-452d-aefd-82994e545d87 |
| SUBNET_4 | The ID of the subnet used for port4 on the FortiGate | 02b7-aceb9532-007a-4835-8d14-fbc48f8d51e9 |
| VPC | The name of the VPC you want to deploy a FortiGate into | transit-vpc |
| ZONE | The {{site.data.keyword.cloud_notm}} zone in the region where to deploy the FortiGate | eu-de-1 |
{: caption="Deployment parameters" caption-side="bottom"}

See below the set of parameters as presented in the UI for the {{site.data.keyword.bpshort}} workspace.

![Image 3](images/image-03.png){: caption="Image 3" caption-side="bottom"}

![Image 4](images/image-04.png){: caption="Image 4" caption-side="bottom"}


## Fortigate appliances description
{: #fortigate-appliances-description}

Once the deployment of the FortiGate appliances is complete, you can see two new {{site.data.keyword.vsi_is_short}}s deployed into the {{site.data.keyword.vpc_short}} where the first one is the active and the second one the passive. You should see something like this

![Image 5](images/image-05.png){: caption="Image 5" caption-side="bottom"}

In the Networking tab you should see the list of the VNIs that have been created for each Fortigate. Each of these VNIs corresponds to a “physical” interface on Fortigate.

![Image 6](images/image-06.png){: caption="Image 6" caption-side="bottom"}

Port 1 is the management port, not used for any kind of traffic inspection. A {{site.data.keyword.fip_is_short}} address is assigned so the Fortigate can be reached via internet (this can be deleted in a later stage)

Port 2 is for the internal traffic. The IP address of this VNI will be the IP address of the next hop configured on the {{site.data.keyword.vpc_short}} routes

Port 3 is a dedicated port for Heartbeat for the High Availability. See the Fortinet documentation: https://docs.fortinet.com/document/fortigate/7.6.5/administration-guide/849059/ha-heartbeat-interface

Port 4 is dedicated to the HA Reserved Management Interface. This interface allows direct management access to each unit in the cluster using separate IP addresses by reserving a specific management port within the HA configuration. For more details, refer to the Fortinet documentation: https://community.fortinet.com/t5/FortiGate/Technical-Tip-HA-Reserved-Management-Interface/ta-p/190132

*The two interfaces with assigned public IP addresses should be protected by leveraging either {{site.data.keyword.vpc_short}} Security Groups or the vFSA trusthost capability to enforce access controls (see: https://docs.fortinet.com/document/fortigate/6.4.0/hardening-your-fortigate/582009/system-administrator-best-practices)*


It should be considered that each {{site.data.keyword.vsi_is_short}} in {{site.data.keyword.cloud_notm}} {{site.data.keyword.vpc_short}} supports a maximum of five virtual network interfaces (VNIs). Moreover, the instance's aggregate network throughput is evenly apportioned across all attached VNIs; consequently, dedicating interfaces to management and HA heartbeat traffic, both typically low bandwidth, can reduce the effective headroom available to data plane interfaces. Both constraints can be solved by selecting {{site.data.keyword.vpc_short}} Gen 4 profiles, which provide enhanced networking characteristics (see: https://cloud.ibm.com/docs/vpc?topic=vpc-general-purpose-vsi-profiles-gen4-intel&interface=ui).


See here the configuration for the High Availability:

![Image 7](images/image-07.png){: caption="Image 7" caption-side="bottom"}

Initiate the Fortigate

Open the VNC Console on each of the Fortigate {{site.data.keyword.vsi_is_short}} and login as admin. The password to login the first time is the {{site.data.keyword.vsi_is_short}} ID as shown in the screenshot.

![Image 8](images/image-08.png){: caption="Image 8" caption-side="bottom"}

Configure a static IP address on the management interface and setup a default static route to access the Fortigate. See the FortiGate documentation: https://docs.fortinet.com/document/fortigate-private-cloud/7.6.0/vmware-esxi-administration-guide/615472/configuring-port-1

In our case we have (on the active instance):
```text
edit port1
set mode static
set ip 10.0.0.10 255.255.255.0
next
end

config router static
edit 1
set device port1
set gateway 10.0.0.1
next
end
```
{: codeblock}

This should be configured on both the active and passive Fortigate.

Access FortiGate through the public IP address (the {{site.data.keyword.fip_is_short}} address for the Management port).

At the very first login, you are asked to apply for the license; please follow the procedure as described in the Fortinet documentation (you’ll be requested to reboot the two appliances during the process)

https://docs.fortinet.com/document/fortigate-private-cloud/7.6.0/vmware-esxi-administration-guide/299485/uploading-the-fortigate-vm-license

Once the license is applied, you can check the High Availability is already configured, you should see something like this in the UI:

![Image 9](images/image-09.png){: caption="Image 9" caption-side="bottom"}


## Add a dedicated interface for public connectivity
{: #add-a-dedicated-interface-for-public-connectivity}

To access the workloads on {{site.data.keyword.vpc_short}}s via internet (via the Public Address Range), we have created a dedicated interface for it, the port 5. We need to assign an IP address in the subnet transit-eu1-public both on the VNI like in this screenshot (in our case the IP is 10.0.4.10):

![Image 10](images/image-10.png){: caption="Image 10" caption-side="bottom"}

And on the interface (port5) in Fortigate, like this

![Image 11](images/image-11.png){: caption="Image 11" caption-side="bottom"}

Please note this should be done for both the Active and Passive appliances.


## Create a Public Address Range subnet and route the public traffic
{: #create-a-public-address-range-subnet-and-route-the-public-traffic}

A Public Address Range (PAR) is a contiguous set of public IPs that you can reserve and bind to a {{site.data.keyword.vpc_short}} in an availability zone.

These IPs can be routed through FortiGate by simply configuring a public ingress routing to send the destination IP range to a FortiGate next-hop (in our case the IP of the port 5 on Fortigate). Response traffic from the target retains the original source IP as it exits the {{site.data.keyword.vpc_short}}, ensuring that return traffic isn't dropped.

Here the creation of the Public Address Range, to be bound to the transit-vpc in the zone eu-de-1

![Image 12](images/image-12.png){: caption="Image 12" caption-side="bottom"}

![Image 13](images/image-13.png){: caption="Image 13" caption-side="bottom"}

As the PAR creation is completed, you should see something like this:

![Image 14](images/image-14.png){: caption="Image 14" caption-side="bottom"}


We need to create the route for this VPC:

Go to the Route, select the {{site.data.keyword.vpc_short}} transit-vpc and create a new Route

![Image 15](images/image-15.png){: caption="Image 15" caption-side="bottom"}

Select Public Internet as Traffic Source

![Image 16](images/image-16.png){: caption="Image 16" caption-side="bottom"}

And finally configure the route by specifying as Destination CIDR the PAR just created and has Next-hop the IP address of the interface on Fortigate dedicated to the public access (port 5)

![Image 17](images/image-17.png){: caption="Image 17" caption-side="bottom"}

As everything is completed you should see something like this

![Image 18](images/image-18.png){: caption="Image 18" caption-side="bottom"}

Moreover, in order to allow outbound connectivity from the spoke {{site.data.keyword.vsi_is_short}}s to internet, we have to add a new route into the route table for the {{site.data.keyword.tg_short}}.

Select the route table that has the {{site.data.keyword.tg_short}} as Traffic source

![Image 19](images/image-19.png){: caption="Image 19" caption-side="bottom"}

And configure the default route like this

![Image 20](images/image-20.png){: caption="Image 20" caption-side="bottom"}

You should see these routes in your routing table:

![Image 21](images/image-21.png){: caption="Image 21" caption-side="bottom"}

You can check that this route has been advertised into the {{site.data.keyword.tg_short}} (run a new Generate report):

![Image 22](images/image-22.png){: caption="Image 22" caption-side="bottom"}

The last step is to configure the route for the routing table for the traffic having source the {{site.data.keyword.dl_short}}.

![Image 23](images/image-23.png){: caption="Image 23" caption-side="bottom"}

Once selected, setup the route for the Spoke {{site.data.keyword.vpc_short}}s to be routed through the Port 2 on the FortiGate (IP 10.0.1.10). You should see something like this:

![Image 24](images/image-24.png){: caption="Image 24" caption-side="bottom"}


## Enabling spoofing
{: #enabling-spoofing}

If {{site.data.keyword.vpc_short}} routes are configured to use a FortiGate interface as the next hop, IP spoofing needs to be enabled on that interface so that it can forward traffic correctly.

In our case it should be enabled on port 2 and port 5; see this example.

![Image 25](images/image-25.png){: caption="Image 25" caption-side="bottom"}


### Configure the static routes on Fortigate
{: #configure-the-static-routes-on-fortigate}

In order to allow traffic inside and outside the Transit {{site.data.keyword.vpc_short}}, we have to configure the static routes for the internal traffic (port 2) where the gateway is the gateway of the subnet for the IP of the "traffic" port (port2). In our case the gateway IP is 10.0.1.1.

The Destination subnets are all the subnets to be connected inside the Cloud and to subnets connected via VPN and {{site.data.keyword.dl_short}}.

We also need to setup the default route for the port 5, where the traffic from/to internet to the internal network should happen.

![Image 26](images/image-26.png){: caption="Image 26" caption-side="bottom"}


## Configure the firewall policy
{: #configure-the-firewall-policy}

As very first configuration, we create a firewall policy that allows any traffic that has as source and destination the port 2, for the internal traffic. You should have something like this.

Notice the Implicit Deny policy is created by default once the FortiGate is deployed.

![Image 27](images/image-27.png){: caption="Image 27" caption-side="bottom"}


## Tutorial, testing connectivity
{: #tutorial-testing-connectivity}

This section describes the connectivity test to validate the various use cases.


### From server connected via the VPN to Spokes and vice versa
{: #from-server-connected-via-the-vpn-to-spokes-and-vice-versa}

In order to test the connectivity between the {{site.data.keyword.vsi_is_short}}s into the Spoke {{site.data.keyword.vpc_short}}s and the remote servers connected via the VPN tunnel, login into this server and ping the {{site.data.keyword.vsi_is_short}}. You should see the ping is successful like this.

![Image 28](images/image-28.png){: caption="Image 28" caption-side="bottom"}

The outbound connectivity can be tested by pinging the remote server from the {{site.data.keyword.vsi_is_short}} in one of the spoke {{site.data.keyword.vpc_short}}s. You should see the ping is successful like this:

![Image 29](images/image-29.png){: caption="Image 29" caption-side="bottom"}


### From Power (DL) to Spokes and vice versa
{: #from-power-dl-to-spokes-and-vice-versa}

In order to test the connectivity between the {{site.data.keyword.vsi_is_short}}s into the spoke {{site.data.keyword.vpc_short}}s and the remote servers connected via the {{site.data.keyword.dl_short}}, login into the {{site.data.keyword.powerSys_notm}} {{site.data.keyword.vsi_is_short}} and ping the {{site.data.keyword.vsi_is_short}}. You should see the ping is successful like this.



Please note that, if the {{site.data.keyword.powerSys_notm}} is connected to a public network with a second interface, its default route is configured to use this interface. This means that we need to add a static route in the {{site.data.keyword.powerSys_notm}} to route the traffic to the {{site.data.keyword.vpc_short}} Spoke {{site.data.keyword.vsi_is_short}}s through the private network. You should see something like this:

![Image 31](images/image-31.png){: caption="Image 31" caption-side="bottom"}

Where all the 10.0.0.0/8 subnet (that includes all the subnets in the Spoke {{site.data.keyword.vpc_short}}s) is routed via the gateway on the private interface env3.

We can test also we can ping the {{site.data.keyword.powerSys_notm}} {{site.data.keyword.vsi_is_short}} from one of the {{site.data.keyword.vsi_is_short}}s in the Spoke {{site.data.keyword.vpc_short}}s.

![Image 32](images/image-32.png){: caption="Image 32" caption-side="bottom"}


### From Spoke 1 to Spoke 2
{: #from-spoke-1-to-spoke-2}

In order to test the connectivity between the {{site.data.keyword.vsi_is_short}}s into the spoke {{site.data.keyword.vpc_short}}s, login into the {{site.data.keyword.vsi_is_short}} in one spoke {{site.data.keyword.vpc_short}} and ping the other spoke {{site.data.keyword.vpc_short}} . You should see the ping is successful.

![Image 33](images/image-33.png){: caption="Image 33" caption-side="bottom"}

![Image 34](images/image-34.png){: caption="Image 34" caption-side="bottom"}


### From Internet to Spoke {{site.data.keyword.vsi_is_short}}s and from Spoke {{site.data.keyword.vsi_is_short}}s to internet
{: #from-internet-to-spoke-vsis-and-from-spoke-vsis-to-internet}

In order to enable access to one of the {{site.data.keyword.vsi_is_short}} into the spoke {{site.data.keyword.vpc_short}}s from internet and also to allow the {{site.data.keyword.vsi_is_short}} to access some services on internet, we have to do some additional configuration in FortiGate.

Here are the steps to allow inbound connectivity:

Create a Virtual IP that maps one of the IP addresses in the Public Address Range to the private IP address of the {{site.data.keyword.vsi_is_short}}. The interface where the "translation" happens is the interface dedicated to the public traffic (port 5)

![Image 35](images/image-35.png){: caption="Image 35" caption-side="bottom"}

Create a Firewall Policy that allows traffic from port 5 to port 2. The destination must be the Virtual IP just created. Moreover, the NAT option must be disabled.

![Image 36](images/image-36.png){: caption="Image 36" caption-side="bottom"}

![Image 37](images/image-37.png){: caption="Image 37" caption-side="bottom"}

Try to ping the {{site.data.keyword.vsi_is_short}} from internet, by using the public IP address. The {{site.data.keyword.vsi_is_short}} should be reachable.

![Image 38](images/image-38.png){: caption="Image 38" caption-side="bottom"}

Here are the steps to allow outbound connectivity (from the {{site.data.keyword.vsi_is_short}} to internet):

Create a Firewall Policy that allows traffic from the internal interface (port 2) to the public interface (port 5). In this case the NAT option must be selected.

![Image 39](images/image-39.png){: caption="Image 39" caption-side="bottom"}


### Testing the High Availability failover
{: #testing-the-high-availability-failover}

As the setup on the Fortigate and on the {{site.data.keyword.cloud_notm}} is complete, we can test a scenario where the primary Fortigate goes down.

The Secondary Fortigate should take over and the SDN Connector, already configured on the Fortigate at deployment time, should allow the reconfiguration of all the routes in the {{site.data.keyword.cloud_notm}} {{site.data.keyword.vpc_short}}.

You should see the {{site.data.keyword.cloud_notm}} Connector already deployed and configured in your FortiGate, like this

![Image 40](images/image-40.png){: caption="Image 40" caption-side="bottom"}

Shutdown the primary FortiGate (you can use the Cloud UI for example) while pinging one of the {{site.data.keyword.vsi_is_short}}s in the Spoke {{site.data.keyword.vpc_short}}s (from any of your {{site.data.keyword.vsi_is_short}}s simulating the on-premises connectivity).

As the primary FortiGate shutdown, you'll see the ping to fail for few seconds but then working again. The secondary FortiGate took over.

You should prove the {{site.data.keyword.cloud_notm}} SDN Connector worked by simply verify that all the routes in {{site.data.keyword.cloud_notm}} have been modified to use, as next hop, the IP address of the interfaces of the secondary FortiGate (10.0.1.20 where the primary FortiGate was 10.0.1.10 for the private traffic).

Routes on the {{site.data.keyword.dl_short}} route table.

![Image 41](images/image-41.png){: caption="Image 41" caption-side="bottom"}

Routes on the Ingress route on the {{site.data.keyword.tg_short}} route table.

![Image 42](images/image-42.png){: caption="Image 42" caption-side="bottom"}

You can verify that also the next hop for the public network route table has been dynamically changed from 10.0.4.10 to 10.0.4.20, from the {{site.data.keyword.cloud_notm}} SDN Connector.

![Image 43](images/image-43.png){: caption="Image 43" caption-side="bottom"}
