# Secure Network Architecture  
## Network Hardening Best Practices  

**Network Hardening** 
- The process of securing a network by reducing its potential vulnerabilities through configuration changes and taking specific steps. 

**Implicit Deny** 
- A network security concept where anything not explicitly permitted or allowed should be denied. 
  - You can do this through ACO configurations.  
  - This can usually be configured on a firewall, which makes it easier to build secure firewall rules. Instead of requiring you to specifically block all traffic you don't want, you can just create rules for traffic that you need to go through.

Network Analysis Monitoring: 
- Let's you establish a baseline of what your typical network traffic looks like. 
  - This is key because in order to know what unusual or potential attack traffic looks like, you need to know what normal traffic looks like.
- **Analyzing Logs** 
  - The practice of collecting logs from different network and sometimes client devices on your network, then performing an automated analysis on them. 
  - This will highlight potential intrusions, signs of malware infections, or a typical behavior. 
    - Analyze things like firewall logs, authentication server logs, and application logs.
      - Pay close attention to any external facing devices or services, they are subject to more malicious traffic. 

Logs analysis systems are configured using user-defined rules to match interesting or a typical log entries.  
- Normalizing log data is an important step since logs from different devices and systems may not be formatted in a common way.  
  - You might need to convert log components into a common format to make analysis easier for analysts and rule-based detection systems and correlation analysis. 
    - **Correlation Analysis** 
      - The process of taking log data from different systems and matching events across the systems. 
        - EX: If we see a suspicious connection coming from a suspect source address and the firewall logs to our authentication server we might want to correlate that logged connection with the log data of the authentication server. That would show us any authentication attempts made by the suspicious client. 
      - This type of logs analysis is also super important in investigating and recreating the events that happened once a compromise is detected. This is usually called a post fail analysis.
        - **Post Fail analysis**
          - Self explanatory, but it's the investigation of how a compromise happened after the breach is detected.
**Splunk**
- A powerful and popular logs analysis system that is very flexible and extensible log aggregation and search system. 
- Splunk can grab logs data from a wide variety of systems and in large amounts of formats.
- It can be configured to generate alerts and allows for powerful visualization of activity based on log data.

**Flood Guards** 
- Provide protection against DDoS attacks. 
  - Availability is an important tenant of security and is exactly what flood guard protections are designed to help ensure. 
  - This works by identifying common flood attack types like SYN floods or UDP floods. 
    - It then triggers alerts once a configurable threshold of traffic is reached.
  - Another threshold called **Activation Threshold** 
    - When this one is reached, it triggers a pre-configured action. 
      - This will typically block the identified attack traffic for a specific amount of time. 
  - This is usually a feature on enterprise-grade routers or firewalls though it's a general security concept. 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/a92d764c-5eee-43ef-bc3e-951b6aae0101)  

**Fail to Ban**
- Watches for signs of an attack on a system and blocks further attempts from the suspected attack address. 
- It is a popular tool for smaller-scale organizations. 

Network separation or network segmentation is a good security principle for an IT support specialist to implement. 
- It permits more flexible management of the network and provides some security benefits. This is the concept of using V-lans to create virtual networks for different device classes or types. 
  - Think of it as creating dedicated virtual networks for your employees to use, but also having separate networks for your printers to connect to. The idea here is that the printers won't need access to the same network resources than employees do. 

## Network Hardware Hardening  

**DHCP** 
- It's the protocol where devices on a network are assigned critical configuration information for communicating on the network. 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/ce3cf09d-87e3-4dc0-9215-273b9bba223e)  

- If an attacker can manage to deploy a rogue DHCP server on your network, they could hand out DHCP leases with whatever information they want.
  - This include setting a gateway address or DNS server that's actually a machine within their control. This gives them access to your traffic and opens the door for future attacks. 
  - This is called **DHCP Server Attack** 
    - To protect against this rogue DHCP server attack, enterprise switches off a feature called DHCP snooping.
      - **DHCP Snooping** 
        - A switch that has DHCP snooping will monitor DHCP traffic being sent across it. It will also track IP assignments and map them to hosts connected to switch ports.  
          - This basically builds a map of assigned IP addresses to physical switch ports. 
        - DHCP snooping also makes you designate either a trusted DHCP server IP if it's operating as a DHCP helper and forwarding DHCP requests to the server. OR you can enable DHCP snooping trust on the uplinked port, where legitimate DHCP responses would now come from.
        - Now, any DHCP responses coming from either an untrusted IP address or from a downlink switch port would be detected as untrusted and discarded by the switch. 
 
- **Address Resolution Protocol (ARP)**
  - Address Resolution Protocol (ARP) is a protocol or procedure that connects an ever-changing Internet Protocol (IP) address to a fixed physical machine address, also known as a media access control (MAC) address, in a local-area network (LAN). 
  - **Gratuitous ARP Response** 
    - ARP allows for a Layer 2 man-in-the-middle attack because of the unauthenticated nature of ARP. It allows an attacker to forge an ARP response advertising its MAC address as the physical address matching a victim's IP address. 
    - It's effectively answering a query that no one made. 
      - When this happens, all of the clients on the local network segment would cache this ARP entry. Because of the forged ARP entry, they send frames intended for the victim's IP address to the attacker's machine instead. 
      - The attacker could enable IP forwarding, which would let them transparently monitor traffic intended for the victim. They could also manipulate or modify data. 
    - **Dynamic ARP Inspection (DAI)** 
      - Another feature on enterprise switches that prevents this type of attack. It requires the use of DHCP snooping to establish a trusted binding of IP addresses to switch ports. 
      - DAI would detect these forged gratuitous ARP packets and drop them. It does this because it has a table from DHCP snooping that has the authoritative IP address assignments per port.
      - DAI also enforces rate-limiting of ARP packets per port to prevent ARP scanning. An attacker is likely to ARP scan before attempting the ARP attack. 
  - **IP Source Guard (IPSG)** 
    - Can be enabled with DHCP snooping to prevent IP spoofing attack. 
    - It works by using the DHCP snooping table to dynamically create ACL (Access Control List) for each switch port. 
      - **Access Control List (ACL)** 
        - An access control list (ACL) is made up of rules that either allow access to a computer environment or deny it. In a way, an access control list is like a guest list at an exclusive club.
    - This drops packets that don't match the IP address for the port based on a DHCP snooping table. 

**802.1X** 
- This is the IEEE standard for encapsulating EAP or Extensible Authentication Protocol traffic over the 802 networks.
  - This is also called EAP over Lan or **EAPoL**. 
- It was originally designed for Ethernet, but support was added for other network types like Wi-Fi and fiber networks. 
- EAP-TLS 
  - EAP-TLS is an authentication type supported by EAP that uses TLS to provide mutual authentication of both the client and the authenticating server.
  - More common and secure EAP method. 
  - When a client wants to authenticate to a network using 802.1X, there are three parties involved. 
    - Client device: *Supplicant* 
      - It's sometimes also used to refer to the software running on the client machine that handles the authentication process for the user. 
      - The supplicant communicates with the authenticator, which acts as a gatekeeper for the network. It requires clients to successfully authenticate to the network before they're allowed to communicate with the network.
        - It's important to call out that while the supplicant communicates with the authenticator, it's not actually the authenticator that makes the authentication decision. The authenticator acts like a go-between and forwards the authentication request to the authentication server. 
    - Authentication Server 
      - Where the credential verification and authentication occurs.
      - A Radius server 
  - The security of EAP-TLS stems from the inherent security that the TLS protocol and PKI provide. 
    - Most EAP-TLS implementations require client-side certificates. Authentication can be certificate based, which requires a client to present a valid certificate that's signed by the authenticating CA. 
    - Even more secure configuration for EAP-TLS would be to bind the client-side certificates to the client platforms using TPMs. This would prevent theft of the certificates from client machines. 

## Reading on IEEE 802.1X  

**IEEE 802.1X** 
- When clients are trying to communicate on a local network, the devices must have a standard method of communication and authentication. This standard specifies a common architecture, functional elements, and protocols that support authentication between the clients of ports attached to the same Local Area Network (LAN). 

**Authentication**
The three main components in the authentication process are:

- **Supplicant**
  - The client making the request to access the LAN or wireless access point.
- **Authenticator** 
  - Takes the packet from the supplicator and sends it to the authentication server until the session is authenticated. Any other information sent before authentication occurs is dropped.
- **Authentication Server**
  - This provides a database of information required for authentication, and informs the authenticator to deny or permit access to the supplicant. 

Authentication occurs when a client first connects to a network. The client sends a packet of information and the authenticator sends the packet to the authentication server. In some instances, the authenticator and authentication server may be integrated into a single point. The authentication server then verifies the identity or key against the information in its database. If the credentials are valid, the authentication succeeds. Then the server begins processing the connection request. If the credentials are not valid, the authentication fails. The authentication server sends an Access Reject message and the connection request is denied. 

**Authentication Methods** 

When the request is sent to the authentication server there are a couple of methods for authentication. IEEE defines two different link-level authentication methods:

- **Open System:** is when the authentication server has a list of authorized clients to check against when a client requests access. This list is usually in the form of MAC addresses but it varies by network.

- **Shared Key System:** is a shared key or passphrase that is manually set on both the mobile device and the AP/router.
  - Shared Key Authentication Methods: 
    - **Wired Equivalent Privacy (WEP):**
      - This not recommended for a secure WLAN. The main security risk is hackers capturing the encrypted form of an authentication response frame, using widely available software applications, and using the information to crack WEP encryption.
    - **Wi-Fi Protected Access (WPA):** 
      - Complies with the wireless security standard and strongly increases the level of data protection and access control (authentication) for a wireless network. WPA enforces IEEE 802.1X authentication and key-exchange and only works with dynamic encryption keys. 
    - **Wi-Fi Protected Access 2 (WPA2):** 
      - A security enhancement to WPA. Users must ensure the mobile device and AP/router are configured using the same WPA version and pre-shared key (PSK).
    - **Association**
      - Allows the access point or router to record each mobile device so that data is properly delivered. This occurs after authentication is complete. 

## Network Software Hardening  

**Firewalls** 
- They can be deployed as dedicated network infrastructure devices which regulate the flow of traffic for a whole network.
- They can also be host-based as software that runs on a client system providing protection for that one host only.
  - Host-based firewalls provide protection for mobile devices. 
    - EX: Laptop using an unprotected network
  - Host-based firewalls are also useful for protecting other hosts from being compromised by corrupt device on the internal network.
  - All major OS's have it built-in. 


**Proxies**
- Useful to protect client devices and their traffic. They also provide secure remote access without using a VPN.
- A standard web proxy can be configured for clients. 
  - This will prove secure remote access without a VPN. 
  - The devices can be used for logs and traffic analysis and forensic investigation. The proxy server can be configured to block content that might be malicious, dangerous, or just against company policy.
- **Reverse Proxy** 
  - Can be configured to allow secure remote access to web-based services without requiring a VPN. 
  - By configuring a reverse proxy at the edge of your network, connection requests to services inside the network coming from outside are intercepted by the reverse proxy. They are then forwarded onto the internal service with the reverse proxy acting as a relay. 
 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/780f42a5-3612-4e6e-b3fd-6e7716809572)  

This proxy setup can be secured even more by requiring the use of client TLS certificates, along with username and password authentication.
Lots of popular proxy solutions support a reverse proxy configuration like HAProxy, Nginx, and even the Apache web server.

**VPN**
- VPNs are commonly used to provide secure remote access and link two networks securely. 
- EX: Let's say we have two offices, located in buildings that are on opposite sides of town. We want to create one unified network that would let users in each location seamlessly connect to devices and services in either location. We could use a site-to-site VPN to link these two offices to the people in the offices, everything would just work. They'd be able to connect to a service hosted in the other office without any specific configuration. 
  - Using a VPN tunnel, all traffic between the two offices can be secured using encryption. This lets the two remote networks join each other seamlessly. This way, clients on one network can access devices on the other without requiring them to individually connect to a VPN service.   

# Wireless Security  
## WEP Encryption and Why You Shouldn't Use It  

**Wired Equivalent Privacy (WEP)** 
- The first security protocol for WIFI
  - WEP was intended to provide privacy on par with a wired network. That means the information passed over the network should be protected from third parties eavesdropping. 
  - Unlike wire networks, packets could be intercepted by anyone with physical proximity to the access point or client station. Without some form of encryption to protect the packets, wireless traffic would be readable by anyone nearby who wants to listen. 
- It was discounted in 2004 for being very poor at providing confidentiality or security. 
- WEP is OUTDATED and SHOULD not be used anymore. 
  - 