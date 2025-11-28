# Lab - Configure a Site-to-Site VPN Solutions

## Questions and Answers

**Step 3: Configure pre-shared keys**

**Question:** Which IP addresses should you use to configure the IKE peers, given the topology diagram and IP addressing table?

**Answer:**
You should use the public (WAN) IP address of the remote router.
*   On **R1**, the peer address is R3's WAN interface IP: **10.2.2.1**
*   On **R3**, the peer address is R1's WAN interface IP: **10.1.1.1**

---

**Step 4: Configure the IPsec transform set and lifetime**

**Question:** What is the function of the IPsec transform set?

**Answer:**
The IPsec transform set defines the specific combination of security protocols and algorithms (encryption, authentication/hashing) that will be used to protect the data traffic (the IPsec Security Association). During Phase 2 negotiation, peers must agree on a common transform set.

---

**Step 5: Define interesting traffic**

**Question:** Does IPsec evaluate whether the access lists are mirrored as a requirement to negotiate its security association?

**Answer:**
Yes. For the IPsec Phase 2 negotiation to succeed, the "proxy identities" defined by the access lists (ACLs) must be mirrored (symmetrical). The source subnet of one peer must match the destination subnet of the other peer, and vice versa.

---

**Step 9: Display IPsec security associations**

**Question:** Why haven’t any SAs been negotiated?

**Answer:**
No IPsec Security Associations (SAs) have been negotiated because IPsec is triggered by "interesting traffic". At this point in the lab, no traffic matching the IPsec ACL (traffic between 192.168.1.0/24 and 192.168.3.0/24) has been generated to trigger the creation of the tunnel.

---

**Step 10: Generate some uninteresting test traffic and observe the results**

**Question:** Was an SA created for these pings? Explain. (Pings between WAN interfaces and OSPF hellos)

**Answer:**
No. The pings between the WAN interfaces (e.g., 10.1.1.1 to 10.2.2.1) and OSPF hello packets do not match the Access Control List (ACL) 101 defined for interesting traffic. The ACL only permits traffic sourced from the 192.168.1.0/24 network destined to the 192.168.3.0/24 network (and vice versa). Therefore, this traffic is routed normally without triggering IPsec.

**Question:** Was an SA created between R1 and R3? Explain. (After OSPF debug)

**Answer:**
No. OSPF traffic uses multicast (224.0.0.5) or unicast on the directly connected WAN links. This traffic does not match the IPsec ACLs, so it is not encrypted and does not trigger the establishment of an IPsec SA.

---

**Step 11: Generate some interesting test traffic and observe the results**

**Question:** Why was an SA created between R1 and R3 this time?

**Answer:**
An SA was created because the extended ping generated traffic sourced from the R1 LAN (192.168.1.1) destined to the R3 LAN (192.168.3.1). This source/destination pair matches the `permit` statement in ACL 101, which is identified in the crypto map as "interesting traffic". The matching traffic triggered the IKE Phase 1 and Phase 2 negotiations.

**Question:** What are the endpoints of the IPsec VPN tunnel?

**Answer:**
The endpoints are the public WAN interfaces of the gateway routers:
*   **R1:** 10.1.1.1
*   **R3:** 10.2.2.1

**Question:** How many packets have been transformed between R1 and R3?

**Answer:**
(This depends on the specific execution, but theoretically for a 5-packet ping):
Usually, the first packet or two might be dropped while the IPsec tunnel is being established (ARP resolution and IKE negotiation). If the first ping triggers the tunnel, subsequent packets are encapsulated (encrypted) and decapsulated (decrypted). In a successful 5-count ping where the first one is lost to ARP/setup, you might see 4 packets encapsulated and 4 decrypted. If all 5 succeed, you see 5.
In the example output provided in the lab text, it shows 12 packets encapsulated and 8 decapsulated.

**Question:** What other types of traffic would result in an SA forming and tunnel establishment?

**Answer:**
Any IP traffic (TCP, UDP, ICMP, etc.) that matches the ACL criteria—originating from the 192.168.1.0/24 subnet and destined for the 192.168.3.0/24 subnet—would trigger the tunnel. Examples include PC-A accessing a web server on PC-C (HTTP), transferring files (FTP/SMB), or SSH sessions between the hosts.

---

**Reflection**

**Question:** Would traffic on the Gigabit Ethernet link between PC-A and the R1 G0/0 interface be encrypted by the site-to-site IPsec VPN tunnel? Explain.
*(Note: Assuming "R1 G0/0" refers to the interface facing PC-A, based on context of "between PC-A and R1", although the table lists G0/0/1 as the LAN interface. If it refers to the LAN link:)*

**Answer:**
No. The traffic on the LAN link (between PC-A and R1) is **not** encrypted by IPsec. IPsec encryption occurs within the router (R1) before the packet is sent out of the WAN interface (G0/0/0) towards the tunnel peer. The traffic on the local network is standard clear-text Ethernet/IP frames.
