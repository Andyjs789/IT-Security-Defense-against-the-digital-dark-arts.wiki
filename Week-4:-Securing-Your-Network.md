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
  - WEP use the RC4 symmetric stream cipher for encryption. It used either a 40-bit or 104-bit shared key, where the encryption key for individual packets was derived.
    - The actual encryption key for each packet was computed by taking the user-supplied shared key and then joining a 24-bit initialization vector, or IV for short.
      - It's a randomized bit of data to avoid reusing the same key. 
    - Since these bits of data are concatenated or joined, a 40-bit shared key scheme uses a 64-bit key for encryption, and the 104-bit scheme uses 128-bit key. 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/0792ccd0-5633-496e-85c8-734a09590d73)
  
    - The shared key was entered as either 10 hexadecimal characters for 40-bit WEP or 26 hex characters for 104-bit WEP. 
    - The key could also be specified by supplying five ASCII characters, or 13, each ASCII character representing eight bits.
      - But this actually reduces the available key space to only valid ASCII characters instead of all possible hex values. Since this is a component of the actual key, the shared key must be exactly as many characters as appropriate for the encryption scheme. 
  - WEP authentication originally supported two different modes: 
    - **Open System Authentication** 
      - Doesn't require clients to supply credentials, instead, they were allowed to authenticate and associate with the access point.
      - The access point would begin communicating with the client encrypting data frames with the pre-shared WEP key.
        - If the client didn't have the key or had an incorrect key, it wouldn't be able to decrypt the frames coming from the access point or AP.
        - It also wouldn't be able to communicate back to the AP.
    - **Shared Key Authentication** 
      - Worked by requiring clients to authenticate through a four-step challenge response process. This basically has the AP asking the client to prove that they have the correct key.
        - The client sends an authentication request to the AP.
        - The AP replies with a clear text challenge a bit of randomized data that the client is supposed to encrypt using the shared WEP key.
        - The client replies to the AP with the resulting ciphertexts from encrypting this challenge text.
        - The AP verifies this by decrypting the response and checking it against the plain text challenge text. If they match, a positive response is sent back. 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/f74bdfc4-a380-4cb5-b244-1d9851fff734)  

      - We're transmitting both the plaintext and the ciphertext in a way that exposes both of these messages to potential eavesdroppers. This opens the possibility for the encryption key to be recovered by the attacker.
        - A general concept in security and encryption is to never send the plaintext and cipher text together, so that attackers can't work out the key used for encryption. 

WEP's true weakness wasn't related to the authentication schemes. Its use of the RC4 stream cipher and how the IVs were used to generate encryption keys led to WEP's ultimate downfall.
- The primary purpose of an IV is to introduce more random elements into the encryption key to avoid reusing the same one. 
- When using a stream cipher like RC4, it's super important than an encryption key doesn't get reused. This would allow an attacker to compare two messages encrypted using the same key and recover information.
  - But the encryption key in WEP is just made up of the shared key, which doesn't change frequently. It had 24 bits of randomized data, including the IV tacked onto the end of it. This results in only a 24-bit pool where unique encryption keys will be pulled from unused.
- It's also important to call out that the IV is transmitted in plain text. If it were encrypted, the receiver would not be able to decrypt it.
  - This means an attacker just has to keep track of IVs and watch for repeated ones. 
- The actual attack that lets an attacker recover the WEP key relies on weaknesses in some IVs and how the RC4 cipher generates a key-stream used for encrypting the data payloads. 
  - This lets the attacker reconstruct this key-stream using packets encrypted using the weak IVs.

You can also take a look at open source tools that demonstrate this attack in action, like Aircrack-ng or AirSnort. They can recover a WEP key in a matter of minutes. It's terrifying to think about. 

## Let's Get Rid of WEP!  

**Wi-Fi Protected Access (WPA)** 
- Designed as a short-term replacement that would be compatible with older WEP-enabled hardware with a simple firmware update. 
  - This helped with user adoption because it didn't require the purchase of new Wi-Fi hardware.

**Temporal Key Integrity Protocol** 
- Implemented 3 new features that made it more secure than WEP. 
  - First, a more secure key derivation method was used to more securely incorporate the IV into the per packet encryption key. 
  - Second, a sequence counter was implemented to prevent replay attacks by rejecting out-of-order packets.
  - Third, a 64-bit MIC or message integrity check was introduced to prevent forging, tampering, or corruption of packets. 
- TKIP still use the RC4 cipher as the underlying encryption algorithm, but it addressed the key generation weaknesses of WEP by using a key mixing function to generate unique encryption keys per packet.
- It also utilizes 256-bit long keys. This key mixing function incorporates the long-lived Wi-Fi passphrase with the IV. 
- Under WPA, the pre-shared key is the Wi-Fi password you share with people when they come over and want to use your wireless network. 
  - This is not directly used to encrypt traffic. It's used as a factor to derive the encryption key. 
  - The passphrase is fed into the PBKDF2 or Password-Based Key Derivation Function 2 along with the Wi-Fi network's SSID as a salt. 
HMAC-SHA1 function 4,096 times to generate a unique encryption key.
  - The SSID salt is incorporated to help defend against rainbow table attacks. The 4,096 rounds of HMAC-SHA1 increase the computational power required for a brute force attack. 
    - Pre-shared key can be entered through two different methods: 
      - A 64-character hexadecimal value can be entered or the 64-character value is used as the key, which is 64 hexadecimal characters times 4 bits, which is 256 bits.
      - Use PBKDF2 function, but only if entering ASCII characters as a passphrase. 
        - If that's the case, the passphrase can be anywhere 8-63 characters long. You might encounter WPS in a small IT shop that uses commercial SOHO routers. It can be useful in these smaller environments to make it easier to join wireless clients to the wireless network securely, but there are security implications to having enabled that you should be aware of. 
 
The Wi-Fi Alliance introduced WPS in 2006. It provides several different methods that allow our wireless client to securely join a wireless network without having to directly enter the pre-shared key. 
WPS simplifies this by allowing for secure exchange of the SSID and pre-shared key. This is done after authenticating or exchanging data using one of the four supported methods.
- PIN entry authentication
  - The PIN authentication mechanism supports two modes.
    - In one mode, the client generates a pin, which is then entered into the AP.
    - In the other mode, the AP has a pin typically hard-coded into the firmware, which is entered into the client.
      - The PIN authentication method uses pins that are eight digits long, but the last digit is a checksum that's computed from the first seven digits. This makes the total number of possible pins 10^7 or around 10 million possibilities.
      - But the pin is authenticated by the AP in halves. This means the client will send the first four digits of the AP, wait for a positive or negative response, and then send the second half of the pin if the first half was correct.
        - We're actually reducing the total possible valid pins even more and making it even easier to guess what the correct pin is. The first half of the pin, being four digits, has about 10,000 possibilities. The second half, only three digits because of the checksum value, has a maximum of only 1,000 possibilities.
- NFC or USB
  - The NFC and USB methods just provide a different channel to transmit the details to join the network.
- Push-button authentication 
  - The push button mechanism works by requiring a button to be pressed on both the AP side and the client side. 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/e28ff8aa-5b35-4065-85ea-1ef96be666a1)  

## WPA2  

**Counter Mode CBC-MAC Protocol (CCMP)** 
- It's based on the AES cipher finally getting away from the insecure RC4 cipher.
- A particular mode of operation for block ciphers. It allows for authenticated encryption, meaning data is kept confidential and is authenticated.
- This is accomplished using an authenticate then encrypt mechanism. The CBC MAC Digest is computed first, then the resulting authentication code is encrypted along with the message using a block cipher.
The key derivation process didn't change from WPA and the pre-shared key requirements are the same. 

WPA2 improved WPA security by implementing: 
- **Counter Mode CBC-MAC Protocol (CCMP)** 
  - It's based on the AES cipher, getting away from the insecure RC4. 
  - The key derivation process didn't change from WPA and the pre-shared key requirements are the same.
  - Counter with CBC MAC is a particular mode of operation for block ciphers. It allows for authenticated encryption, meaning data is kept confidential and is authenticated.
    - This is accomplished using an authenticate then encrypt mechanism.
    - The CBC MAC Digest is computed first, then the resulting authentication code is encrypted along with the message using a block cipher. 
    - This turns a block cipher into a stream cipher by using a random seed value along with an incremental counter to create a key stream to encrypt data with. 
      - Four way handshake process to authenticate clients:   
        - It'll help understand how WPA2 can be broken. This process also generates the temporary encryption key that will be used to encrypt data for this client. It's designed to allow an AP to confirm that the client has the correct pairwise master key or pre-shared key in a WPA-PSK setup without disclosing the PMK.
          - ** Pairwise Master key** 
            - A PMK is a cryptographic key which is used to derive lower level keys. Networks based on technologies such as UMTS and WiMAX use PMK as part of their relative security procedures. 
            - So an encryption key is derived from the PMK that's used for actual encryption and decryption of traffic between a client and AP. 
              - This key is called PTK.
                - **Pairwise Transient Key (PTK)** 
                  - The PTK is generated using the PMK, AP nonce, Client nonce, AP MAC address, and Client MAC address. 
                   - The MAC addresses of each party would be known through the packet headers already and both parties should already have the correct PMK. With this information, the PTK can be generated. This is different for every client to allow for confidentiality between clients.
                   - PTK has 5 individual keys: 
                    - Two keys are used for encryption and confirmation of EAPoL packets, and the encapsulating protocol carries these messages. 
                    - Two keys are used for sending and receiving message integrity codes. 
                    - Temporal key to use encrypt data
                    - AP will also transmit GTK
                      - **GroupWise Transient Key (GTK)** 
                        - It's encrypted using the EAPoL encryption key contained in the PTK, which is used to encrypt multicast or broadcast traffic. 
                        - Since this type of traffic must be readable by all clients connected to an AP, this GTK is shared between all clients. It's updated and re-transmitted periodically when a client disassociates the AP. 
         - The AP which sends ANonce to the client.
         - The client sends its ANonce to the AP.
         - The AP sends the GTK 
         - Client replies with an ACK. 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/b29045cb-c701-4d37-b140-1106b06c477c) 

The WPA and WPA2 Standard, also introduced in 802.1X authentication to Wi-Fi networks. 
- WPA2-Enterprise
- The non-802.1X config are called either WPA2-Personal or WPA2-PSK. 
  - The only thing different is that the AP acts as the authenticator in this case. 
  - The back end radius is still the authentication server and the PMK is generated using components of the EAP method chosenWPA2really robust security protocol. 

WPA2 is a really robust security protocol. It's built using best-in-class mechanisms to prevent attacks and ensure the confidentiality of the data it's protecting even so it's susceptible to some forms of attack.
- It's built using best-in-class mechanisms to prevent attacks and ensure the confidentiality of the data it's protecting even so it's susceptible to some forms of attack. 
  - The four-way authentication handshake that we covered earlier is actually susceptible to an offline brute-force attack.
    - If an attacker can manage to capture the four-way handshake process, just four packets, they can begin guessing the pre-shared key or PMK.
    - They can take the nonces and MAC addresses from the four-way handshake packets and computing PTKs. Since the message authentication code secret keys are included as part of the PTK, the correct PMK guess would yield a PTK that successfully validates a MIC 

Because of the bulk of the computations involving computing the PMK by incorporating the password guesses with the SSIDs, it's possible to pre-compute PMKs in bulk for common SSIDs and password combinations. This reduces the computational requirements to deriving the PTK from the unique session elements. These pre-computed sets are referred to as rainbow tables, and exactly this has been done. Rainbow tables are available for download for the top 1000 most commonly seen SSIDs, and one million passwords.

## Wireless Hardening  

802.1X with EAP-TLS; it offers arguably the best security available, assuming proper and secure handling of the PKI aspects of it. But this option also requires a ton of added complexity and overhead. 
- This is because it requires the use of a radius server and an additional authentication back-end at a minimum. 
  - If EAP-TLS is implemented, then all the public key infrastructure components will also be necessary.
    - This adds even more complexity and management overhead. Not only do you have to securely deploy PKI on the back-end first certificate management, but a system must be in place to sign the client certificates.
  -  You also have to distribute them to each client that would be authenticating to the network.
- This is usually more overhead than many companies are willing to take on because of the security versus convenience trade-off involved. 

If companies deem 802.1X is too complicated for a company, they will use WAP2 with AES/CCMP mode. 
- To protect against brute force or rainbow table attacks, we should take some steps to raise the computational bar. 
- A long and complex passphrase that wouldn't be found in a dictionary would increase the amount of time and resources and attacker would need to break the passphrase.
- Changing the SSID to something uncommon and unique would also make rainbow tables attack less likely. 

When using a long and complex Wi-Fi password, you might be tempted to use WPS to join clients to the network. But we saw earlier that this might not be a good idea from a security perspective.

If your company values security over convenience, you should make sure that WPS isn't enabled on your APs.
You might want to also verify the feature is actually disabled using a tool like Wash, which scans and enumerates APs that have WPS enabled. 

# Network Monitoring  
## Sniffing the Network  

**Packet Sniffing (Packet Capture)** 
- The process of intercepting network packets in their entirety for analysis. 

By default network interfaces and the networking software stack on an OS are going to behave like a well mannered interface.
- It will only be accepting and processing packets that are addressed to its specific interface address usually identified by a mac address.
  - If a packet with a different destination address is encountered the interface will drop the packet. 
- If we wanted to capture all packets that an interface is able to see, such as when we're monitoring all network traffic on a network segment, this behavior would be very painful for us. 
- To override this, we can place the interface into promiscuous mode. 
  - **Promiscuous Mode** 
    - This is a special mode for ethernet network interfaces that basically says give me all the packets. Instead of only accepting and handling packets destined for its address, it will now accept and process any packet that it sees. 
      - For this to be possible, an admin or root privileges are needed to place an interface into promiscuous mode. 

Another super important thing to consider when you perform packet captures is whether you have access to the traffic you like to capture and monitor. 

EX: Let's say you wanted to analyze all traffic between hosts connected to a switch and your machine is also connected to a port on this switch. What traffic would you be able to see in this case? 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/497845cf-d5fb-4869-aa55-078032b4cbdc)  

- Because this is a switch the only traffic you'd be able to capture would be traffic from your host or destined for your host. 
- If the packets aren't going to be sent to your interface in the first place, promiscuous mode won't help you see them.
- But if your machine was inserted between the uplink port of the switch and the uplink device further upstream now you'd have access to all packets in and out of that local network segment. 
- **Port Mirroring** 
  - Allows the switch to take all packets from a specified port, port range or the entire VLAN and mirror the packets to a specified switch port.
  - This lets you gain access to all packets passing on a switch in a more convenient and secure way. 
- You can insert a hub into the topology with the device or devices you'd like to monitor traffic on connected to the hub and our monitoring machine.
  - Hubs are a quick and dirty way of getting packets mirrored to your capture interface. 
  - They have drawbacks though like reduced throughput and the potential for introducing collisions. 


If you capture packets from a wireless network, the process is slightly different. Promiscuous mode applied to a wireless device would allow the wireless client to process and receive packets from the network it's associated with destined for other clients. 
- But if we wanted to capture and analyze all wireless traffic that we're able to receive in the immediate area, we can place our wireless interface into a mode called monitor mode. 
  - **Monitor Mode** 
    - Allows us to scan across channels to see all wireless traffic being sent by APs and clients. 
      - It doesn't matter what networks they're intended for and it wouldn't require the client device to be associated or connected to any wireless network.
  - To capture wireless traffic all you need is an interface placed into monitor mode. Just like enabling promiscuous mode this can be done with a simple command, but usually the tools used for wireless packet captures can handle the enabling and disabling of the mode for you. 
  - You need to be near enough to the AP and client to receive a signal, and then you can begin capturing traffic right out of the air. 

## Wireshark and tcpdump   

**Tcpdump** 
- A lightweight command line-based utility that you can use to capture and analyze packets.
- Uses the open-source libpcap library
- Tcpdump also supports writing packet captures to a file for later analysis, sharing or replaying traffic; supports reading packet captures back from a file. 
- It converts key information from layers 3 and up into human-readable formats.
- Then it prints information about each packet to standard out or directly into your terminal. 
- It does things like converting the source and destination IP addresses into the dotted quad format we're most used to and it shows the port numbers being used by the communications.  

![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/ad6d196e-d956-4376-be38-e2c94af635ec)  
- It's a timestamp that represents when the packet on this line was processed by the kernel in local time. 
- The Layer 3 protocol is identified. In this case, it's IPV4. 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/d4f2fb18-7ca5-4a18-8e1b-71265d70ac0c)  
- After this, the connection quad is shown. This is the source address, source port, destination address, and destination port.
- Next the TCP flags and the TCP sequence number are set on the packet, if there are any.
- This is followed by the act number, TCP window size, then TCP options if there are any set. 
- Lastly, we have payload size and bytes. 

Tcpdump by default will attempt to resolve host addresses to host names. It will also replace port numbers with commonly associated services that use these ports.
- You can override this behavior with the -n flag. 

It's also possible to view the actual raw data that makes up the packet.
- -x

Remember that packets are just collections of data or groupings of ones and zeros. They represent information depending on the values of this data and where they appear in the data stream.

**Wireshark** 
- A network protocol analyzer, or an application that captures packets from a network connection, such as from your computer to your home office or the internet. A lot more powerful than Tcpdump. 
- Can decode encrypted payloads if the encryption key is known, it can identify and extract data payloads from file transfers through protocols like SMB or HTTP.  
- Can decode encrypted payloads if the encryption key is known, it can identify and extract data payloads from file transfers through protocols like SMB or HTTP. 
- Wireshark's understanding of application level protocols even extends to its filter strings. This allows filter rules like finding HTTP requests with specific strings in the URL, which would look like: http.request.uri matches q=wireshark. 
  - That filter string would locate packets in our capture and that contain a URL request that has the specified string within it.
    - In this case, it would match a query perimeter from a URL searching for Wireshark. While this could be done using Tcpdump, it's much easier using Wireshark. 
- Wireshark Interface: 

![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/5506463f-9c5d-4e37-849a-731e4cb6c296)  
- Separated into 3 parts 
  - List of packets up top
  - Layered representation of a selected packet from the list in the middle
  - The X and ASCII representation of the selected packet are at the bottom. 
  - The packet list view is color-coded to distinguish between different types of traffic in the capture. The color-coded is user configurable.
    - Green is for TCP packets
    - Light Blue for UDP traffic
    - Dark Blue for DNS traffic
    - Black also highlights problematic TCP packets
      - Out-of-order or repeated packets. 
  - Above the packet list pane is a display filter box which allows complex filtration of packets to be shown.
    - This is different from capture filters which follows the libpcap standard along with Tcpdump. Wireshark's understanding of protocols allows filtering by protocols along with their specific fields. 
      - Over 2,000 protocols supported by Wireshark
  - Can follow TCP stream or sessions. 
    - This lets you quickly reassemble and view both sides of the TCP session so you can easily view the full two-way exchange of information between parties. 
  - Other neat features of Wireshark is:
    - Its ability to decode WPA and WEP encrypted wireless packets if the passphrase is known.
    - It's able to view Bluetooth traffic with the right hardware, along with USB traffic in other protocols like Zigbee. 
    - It also supports file carving or extracting data payloads from files transferred over unencrypted protocols like HTTP file transfers or FTP.
    - It's able to extract audio streams from unencrypted VOIP traffic. 

Like logs analysis, traffic analysis is also an important part of network security. 
- Traffic analysis is done using packet captures and packet analysis. 
- Traffic on a network is basically a flow of packets. Now being able to capture and inspect those packets is important to understanding what type of traffic is flowing on our networks that we'd like to protect. 

## Intrusion Detection/Prevention Systems  

**Intrusion Detection and Prevention Systems (IDS/IPS)** 
- IDS or IPS systems operate by monitoring network traffic and analyzing it.
- They look for matching behavior or characteristics that would indicate malicious traffic. 
- The difference between IDS and IPS
  - IDS is only a detection system. 
    - It won't take action to block or prevent an attack when one is detected, it only logs and alerts. 
  - IPS can adjust firewall rules on the fly to block or drop the malicious traffic when it's detected. 
- IPS and IDS systems can either be host-based or network-based 
  - For Network Intrusion: 
    - **Network Intrusion Detection System (NIDS)** 
      - The detection system would be deployed somewhere on a network where it can monitor traffic for a network segment or subnet.
      - NID systems are meant to detect and alert on potential malicious activity coming from within the network.
      - NID systems resemble firewalls in a lot of ways. 
        - But a firewall is designed to prevent intrusions by blocking potentially malicious traffic coming from outside and enforce Ackles between networks. 
          - Firewalls only have visibility of traffic flowing between networks they're set up to protect. They generally wouldn't have visibility of traffic between hosts inside the network.
  - For Host-Based Intrusion: 
    - A host-based intrusion detection system would be a software deployed on a host that monitors traffic to and from that host only.  
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/e5e96f0e-06ea-448f-bece-770b1ea6c717)  

      - The location of the NIDS must be considered carefully When you deploy a system. 
        - It needs to be located in the network topology in a way that it has access to the traffic we'd like to monitor 
        - A good way that you can get access to network traffic is using the port mirroring functionality found in many enterprise switches. 
          - This allows all packets on a port, port range or entire VLAN to be mirrored to another port where our NIDS hosts would be connected.
            - With this configuration, our NIDS machine would be able to see all packets flowing in and out of hosts on the switch segment.
              - This lets us monitor host-to-host communications and traffic from hosts to external networks like the Internet. 
              - The NIDS host would analyze this traffic by enabling promiscuous mode on the analysis port. 
                - This is the network interface that's connected to the mirror port on a switch. 
            - Since this interface is used for receiving mirrored packets from the network we'd like to monitor, a NIDS host must have at least two network interfaces.
              - One for monitoring and analysis
              - One for connecting to our network for management and administrative purposes. 
      - Placement of a NIP system or network intrusion prevention system, would differ from a NID system. 
        - **Network Intrusion Prevention System (NIP)** 
          - NIPS is inline (between the firewall and rest of the network) and takes proactive action based on the set of rules provided to it. 
          - Placement of a NIP system or network intrusion prevention system, would differ from a NID system. This is because of a prevention system being able to take action against a suspected malicious traffic.
            - In order for a NIPS device to block or job traffic from a detected threat, it must be placed in line with the traffic being monitored. This means that the traffic that's being monitored must pass through the NIPS device. 
              - If it wasn't the case, the NIPS host wouldn't be able to take action on suspected traffic. 

A NIDS device is a passive observer that only watches the traffic and sends an alert if it sees something. This is unlike a NIPS device, which not only monitors traffic, but can take action on the traffic it's monitoring usually by blocking or dropping the traffic.

The detection of threats or malicious traffic is usually handled through signature-based detection. Similar to how antivirus software detects malware.
- **Signature**
  - Unique characteristics of known malicious traffic.
  - They might be specific sequences of packets or packets with certain values encoded in the specific header field.
  - But similar to antivirus, less common or targeted attacks might not be detected by a signature-based system, since there might not be signatures developed for these cases.
  - It's also possible to create custom rules to match traffic that might be considered suspicious but not necessarily malicious. 
    - If the traffic is found to be malicious, a signature can be developed from the traffic and incorporated into the system. 
  - NID detecting something malicious?
    - The NID system would log the detection event along with a full packet capture of the malicious traffic.
    - An alert would also usually be triggered to notify the investigating team to look into the detected traffic.
  
## Reading: Unified Threat Management (UTM)  

**Unified Threat Management (UTM)** 
- Refers to when multiple security features or services are combined into a single device within your network. Using UTM, your network's users are protected with several different features, including antivirus, content filtering, email and web filtering, anti-spam, and more.
- UTM simplifies the configuration and enforcement of security controls and policies, saving time and resources. Security event logs and reporting are also centralized and simplified to provide a holistic view of network security events.
- **UTM hardware and software options:**
  - Stand-alone UTM network appliance
  - Set of UTM networked appliances or devices
  - UTM server software application(s)
- **Extent of UTM protection options:** 
  - Single host
  - Entire network
- **UTM security service and tool options can include:** 
  - **Firewall:** Can be the first line of defense in catching phishing attacks, spam, viruses, malware, and other potential threats that attempt to access an organization’s network. Firewalls can be hardware devices or software applications. Firewalls filter and inspect packets of data attempting to enter and exit a managed network. Rules can be configured to permit or prevent certain types of packets from entering the network. 
  - **Intrusion detection system (IDS):** Passively monitors packets of data and network traffic for unusual patterns that could indicate an attack. IDS devices can monitor entire networks (NIDS) or just a single host (HIDS). IDS identifies, logs, and alerts IT Support about suspicious traffic. However, IDS does not prevent an attack from occurring. This system gives IT Support professionals the opportunity to inspect flagged events to determine how to handle the threat on a case by case basis.   
  - **Intrusion prevention system (IPS):** Actively monitors packets and network traffic for potential malicious attacks. IPS systems can be configured to automatically block attacks or to allow manual interventions. IPS devices can monitor entire networks (NIPS) or just a single host (HIPS).
  - **Antivirus software:** Uses a signature database to obtain the profiles of malicious files, such as spyware, Trojans, malware, worms, and more. The antivirus software monitors the organization’s network and systems for these virus signatures. Once identified, the software will block, quarantine, or destroy them.
  - **Anti-malware software:** Scans information streams for known malicious malware signatures and blocks threats. Additionally, anti-malware software can use heuristic analysis to detect novel malware threats by identifying key behaviors and characteristics. The software can also use sandboxing to isolate suspicious files. 
  - **Spam gateway:** Filters, identifies, and quarantines spam email. Spam gateways are network servers that use Domain Name Server (DNS) management tools to protect against spam.
  - **Web and content filters:** Block user access to risky and malicious websites. When a user attempts to access an unauthorized or suspicious website using a browser, the UTM web filter can prevent the website from loading. The filter can also be customized to block certain types of websites or specific URLs, like social media or other websites that might be a distraction in the workplace. 
  - **Data leak/loss prevention (DLP):** Monitors outgoing network traffic for personal, sensitive, and confidential data. DLP includes a verification system to determine if the external data transfer is authorized or malicious, and can block unauthorized attempts.  
  - **Virtual Private Network (VPN):** Encrypts data and creates a private “tunnel” to safely transmit the data through a public network. 
- **Stream-based vs. proxy-based UTM inspections**
  - UTM solutions offers two methods for inspecting packets in UTM firewalls, IPS, IDS, and VPNs:
    - **Stream-based inspection (flow-based inspection):**
      - UTM devices inspects data samples from packets for malicious content and threats as the packets flow through the device in a stream of data. This process minimizes the duration of the security inspection, which keeps network data flowing at a faster rate than a proxy-based inspection.  
    - **Proxy-based inspection:**
      - A UTM network appliance works as a proxy server for the flow of network traffic. The UTM appliance intercepts packets and uses them to reconstruct files. Then the UTM device will analyze the file for threats before allowing the file to continue on to its intended destination. Although this security screening process is more thorough than the stream-based inspection technique, proxy-based inspections are slower in the transmission of data.
**Benefits of using UTM** 
- UTM can be cost-effective: Reduces the time and resources needed to manage multiple stand-alone security tools. Purchasing a suite of integrated tools may also be less expensive than buying each tool separately. 
- UTM is flexible and adaptable: Offers flexible solutions and options for security management. The security services and tools in a UTM can be implemented in any combination that is appropriate for each network environment.
- UTM offers integrated and centralized management: Consolidates multiple security tools into a central management console. This simplifies monitoring and addressing security threats, as well as streamlines the management of  updates to the UTM components. The central management feature also helps IT Support staff identify and stop the full extent of an attack across an entire network. 
**Risks of using UTM**
- UTM can become a single point of failure in a network security attack: If an attack disables an entire UTM solution, there would be no other backup security services or tools to stop that attack. One of the core principles of information systems management is to design and implement redundant, backup, and failover systems. When one element of an IT system is attacked or experiences a failure, there should always be a backup or parallel system to replace it. 
- UTM might be a waste of resources for small businesses: Small businesses may not need a robust security solution like UTM. The time and money needed to purchase, implement, and manage a complex UTM system may not provide a significant return on security benefits for a smaller network. Cybercriminals are more likely to attack larger targets.

## Home Network Security  

**Common Security Vulnerabilities** 
- **Meddler in the middle attacks:** 
  - The meddler gets between two communication devices or applications. They then reply as the sender and receiver without either knowing, these attacks allow the meddler to obtain login credentials and other information. 
- **Data Theft:** 
  - When data within the network is stolen, copied, sent, or viewed by someone who should not have access. 
- **Ransomware:** 
  - Uses malware to keep users from accessing files on their network. Hackers will grant access to the files after receiving a ransom payment. 

**Keeping Home Network Secure** 
- Change the default name and password using the same password guidelines as your company. 

- Limit access to the home network by not sharing access credentials outside of trusted individuals. 

- Create a guest network that allows guests to connect to the internet but not your other devices.

- Turn on WiFi network encryption requiring a password before a device can access the internet. 

- Turn on the router’s firewall to prevent unwanted traffic from entering or leaving your wireless network without your knowledge. Regularly update your router firmware.

- Update to the newest WiFi standard which is the most secure standard for home WiFi. 

##  Module 4 Glossary  

- **Activation threshold:** Triggers a pre-configured action when it is reached and will typically block the identified attack traffic for a specific amount of time

- **Analyzing logs:** The practice of collecting logs from different network and sometimes client devices on your network, then performing an automated analysis on them

- **CCMP (counter mode CBC-MAC protocol):** A mode of operation for block ciphers that allows for authenticated encryption

- **Correlation analysis:** The process of taking log data from different systems, and matching events across the systems

- **Dynamic ARP inspection (DAI):** A feature on enterprise switches that prevents certain types of attacks

- **EAP-TLS:** One of the more common and secure EAP methods

- **Extensible authentication protocol (EAP over LAN, or EAPOL):** A standard authentication protocol

- **Fail to ban:** A common open source flood guard protection tool

- **Flood guards:** Provide protection against DoS or Denial of Service Attacks

- **Four-Way Handshake:** It is designed to allow an AP to confirm that the client has the correct pairwise master key in a WPA-PSK setup without disclosing the PMK

- **GTK (Groupwise Transient Key):** A temporal key, which is actually used to encrypt data

- **Hubs:** Devices that serve as a central location through which data travels through; a quick and dirty way of getting packets mirrored to your capture interface

- **Implicit deny:** A network security concept where anything not explicitly permitted or allowed should be denied 

- **Intrusion detection and intrusion protection systems (IDS/IPS):** Operates by monitoring network traffic and analyzing it

- **IP source guard (IPSG):** It can be enabled on enterprise switches along with DHCP snooping

- **Logs analysis systems:** They are configured using user-defined rules to match interesting or atypical log entries 

- **Monitor mode:** It allows to scan across channels to see all wireless traffic being sent by APs and clients

- **Network hardening:** Is the process of securing a network by reducing its potential vulnerabilities through configuration changes, and taking specific steps

- **Network separation (network segmentation):** A good security principle for an IT support specialists to implement. It permits more flexible management of the network, and provides some security benefits. This is the concept of using VLANs to create virtual networks for different device classes or types

- **Network software hardening:** Includes things like firewalls, proxies, and VPNs

- **OES (Operating Encounter Mode):** It turns a block cipher into a stream cipher by using a random seed value along with an incrementing counter to create a key stream to encrypt data with

- **Packet sniffing (packet capture):** the process of intercepting network packets in their entirety for analysis

- **Pairwise Transient Key (PTK):** It is generated using the PMK, AP nonce, Client nonce, AP MAC address, and Client MAC address

- **PBKDF2 (Password Based Key Derivation Function 2):** Password Based Key Derivation Function 2

- **PIN authentication method:** It uses PINs that are eight-digits long, but the last digit is a checksum that's computed from the first seven digits

- **Port mirroring:** Allows the switch to take all packets from a specified port, port range, or the entire VLAN and mirror the packets to a specified switch port

- **Post-fail analysis:** Investigating how a compromise happened after the breach is detected

- **Pre-shared key:** It's the Wi-Fi password you share with people when they come over and want to use your wireless network

- **Promiscuous mode:** A type of computer networking operational mode in which all network data packets can be accessed and viewed by all network adapters operating in this mode

- **Proxy:** Can be useful to protect client devices and their traffic. They also provide secure remote access without using a VPN

- **Rainbow tables:** A pre-computed table of all possible password values and their corresponding hashes

- **Reverse proxy:** A service that might appear to be a single server to external clients, but actually represents many servers living behind it

- **Rogue DHCP server attack:** An attacker can hand out DHCP leases with whatever information they want by deploying a rogue DHCP server on your network, setting a gateway address or DNS server, that's actually a machine within their control

- **Tcpdump:** It's a super popular, lightweight command-line based utility that you can use to capture and analyze packets

- **TKIP (Temporal Key Integrity Protocol):** To address the shortcomings of WEP security

- **VPNs:** Commonly used to provide secure remote access, and link two networks securely

- **WEP (Wired Equivalent Privacy):** First security protocol introduced for Wi-FI networks

- **Wireshark:** It's another packet capture and analysis tool that you can use, but it's way more powerful when it comes to application and packet analysis, compared to tcpdump

- **WPA (Wi-fi protected access):** Designed as a short-term replacement that would be compatible with older WEP-enabled hardware with a simple firmware update

- **WPA2 Enterprise:** It's an 802.1x authentication to Wi-Fi networks

- **WPS (Wifi Protected Setup):** It's a convenience feature designed to make it easier for clients to join a WPA-PSK protected network

- **802.1x:** It is the IEEE standard for encapsulating EAP or Extensible Authentication Protocol traffic over the 802 networks

- **802.1X with EAP-TLS:** Offers arguably the best security available, assuming proper and secure handling of the PKI aspects of it