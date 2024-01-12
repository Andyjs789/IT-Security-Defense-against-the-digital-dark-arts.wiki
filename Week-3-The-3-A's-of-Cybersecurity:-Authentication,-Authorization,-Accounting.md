# Authentication  
## Best Practice for Authentication  

The 3 A's are Authentication, Authorization Accounting

**Authentication**
- By extension, identification. 
  - **Identification** 
    - The idea of describing an entity uniquely. 
      - EX: Your email address is your identity and how you prove you are that person is the authentication. 
- Distinctly different from Authorization which pertains to the resources an identity has access to. 
  - Both have terms to distinguish themselves
    - Authentication = authn
    - Authorization = authz 
- A good password policy system would enforce
  - Length requirements
  - Character Complexity
  - Dictionary Words 

## Multifactor Authentication  

**Multifactor Authentication** 
- A system where users are authenticated by presenting multiple pieces of information or objects. 
  - Factors can be categorized into 3 types (Most use 2 of these):
    - Something you know
      - Password/Pin
    - Something you have
      - ATM/Bank Card
    - Something you are
      - Fingerprint/Face scan
The premise of multifactor authentication is to make it more difficult for attackers. 
- Especially when it's a physical object which can take different forms
  - Common ones like a USB device with a secret token on it. A standalone device which generates a token, or even a simple key used with a traditional lock. 
  - A physical token that's commonly used generates a short-lived token, typically a number that's entered along with a username and password. 
    - This number is commonly called *One Time Password (OTP)*
      - This is because it is short lived. 
  - **Time-based Token (TOTP)** 
    - Operates by having a secret seed or randomly generated value on the token that's registered with the authentication server. 
      - This seed value is used in conjunction with the current time to generate a onetime password. 
    - Requires the time between the authenticator token and the authentication server to be relatively synchronized. 
      - This is achieved by Network Time Protocol (NTP)
  - **Counter-based Tokens** 
    - Use a secret seed value along with a secret counter value that's incremented every time a onetime password is generated on the device. The value is then incremented on the server upon successful authentication. 
    - This is more secure than Time-based tokens for two reasons:
      - The attacker will need to recover the seed value and the counter value.
      - The counter value is also incrementing when it's being used.
        - A clone token would only be useful for a short period of time before the counter value changes too much and the clone token becomes unsynchronized from the real token and the server. 

- Onetime passwords on Mobile
The problem with relying on SMS to transmit an additional authentication factor is that you're dependent on the security processes of the mobile carrier. SMS isn't encrypted, nor is it private. It's possible for SMS to be intercepted by a well-funded attacker. 

## Multifactor Authentication Options  

**Biometric Authentication** 
- The process of using unique physiological characteristics of an individual too identify them. 
  - A very common one is fingerprint scanners. 
    - They are very difficult if they are changed or compromised. 
      - So instead of storing the fingerprint data directly, the data is run through a hashing algorithm, and the resulting unique hash is stored.
    - Advantage: 
      - That it's more reliable to identifying individual for authentication since biometric features aren't usually shareable. 
  - Other systems:
    - Iris Scans
    - Facial recognition
    - Gate Detection
    - Voice recognition
- Microsoft developed the biometric authentication system for Windows 10 called *Windows Hello* 
  - It uses two cameras, one for color and one for infrared, which allows for depth detection.
    - This way it's not possible to trick the system using a print out of an authorized user's face. 

**Universal Second Factor (U2F)** 
- An evolution of physical tokens, it's a standard developed jointly by Google, Yubico, and NXP Semiconductors. The finalized standard for U2F are being hosted by the FIDO Alliance.
- U2F incorporates a challenge response mechanism along with public key cryptography to implement a more secure and more convenient second factor authentication solution. 
- U2F tokens are referred to as security keys and are available from a range of manufacturers. 
  - Security keys are essentially small embedded crypto processors that have secure storage of asymmetric keys, and additional slots to run embedded code. 
  - Security keys are also resistant to cloning or forgery because they have unique embedded secrets on them and are protected from tampering.
    - EX: The first step is registration, since the security key must be registered with a site or service. 
    - At registration time, the security key generates a private public key pair unique to that site and submits the public key to the site for registration, it also binds the identity of the site with the key pair. 
      - The reason for unique key pairs for each site is for privacy reason. if a site is compromised, this prevents cross referencing registered public keys and discovering commonalities between sites based on registration data. 
    - Once registered with the site, the next time you're prompted to authenticate, you'll be prompted for your user name and password as usual.
    - But afterwards you'll be prompted to tap your security key. When you physically tap the security key, it's a small check for user presence to ensure malware can't authenticate on your behalf without your knowledge.
    - This tap will unlock the private keys stored in the security key which is used to authenticate. The authentication happens as a challenge response process which protects against replay attacks. 
      - This is because the authentication session can't be used again later by an eavesdropper, because the challenge and resulting response will be different with every authentication session.
        - What happens is the site generates a challenge, essentially some randomized data, and sends this to the client that's attempting to authenticate. The client will then select the private key matching this site, and use this key to sign the challenge, and send the signed data back.
        - The site can now verify the signature using the public key that was registered earlier, if the signature checks out, the user is authenticated. 

From a security perspective, this is a much more secure design than OTPs. This is because the authentication flow is protected from phishing attacks given the interactive nature of the process.

## Certificates, Part Two

TLS Server certificates are what we covered, but there can also be client certificates. 
**Client Certificates** 
- These operate very similarly to server certificates but are presented by clients and allow servers to authenticate and verify clients. 
  - In order to issue client certificates, an organization must setup and maintain CA infrastructure to issue and sign certificates. 
  - Part of certificate authentication also involves the client authenticating the server, giving us mutual authentication. This is a positive sense, the client can verify that it's talking to the real authentication server and not an impersonator. 
    - In this case, all clients that are using certificate authentication would also need to have the CA certificate in their certificate trust store. This establishes trust with the CA and allows the client to verify it's talking to the real server when trying to authenticate.
- The certificates have two dates that need to be verified 
  - Not valid before 
    - Checking if the certificate is valid yet, since it's possible to have certificates issued for future use.
  - Not after
    - A straightforward expiration date. 
- The certificate will also be checked against the CRL. 
  - **Certificate Revocation List (CRL)**
    - This is a signed list published by the CA, which defines certificates that have been explicitly revoked.
- The certificate must prove possession of the corresponding private key, since the certificate has a signed public key. 
  - Possession of the private key is verified through a challenge response mechanism. This is where the server request a randomized bit of data to be signed, using the private key corresponding to the public key presented for authentication. 

## RADIUS  

- **Remote Authentication Dial-in User Service (RADIUS)** 
  - A protocol that proves AAA services for users on a network. 
  - Used to manage access to internal networks, WIFI networks, email services and VPN services. 
  - Originally designed to transport authentication information for remote dial up users. 

It's evolved to carry a wide variety of standard authentication protocols EAP or extensible authentication protocol

  - What the role of RADIUS in authentication. 
    - Clients who want to authenticate to a RADIUS server don't directly interact with it. Instead, when a client wants to access a resource that's protected, the client will present authentication credentials to an NAS (Network Access Server). 
      - Or network access server which will relay the credentials to the RADIUS server. 
    - The RADIUS server will then verify the credentials using a configured authentication scheme.
    - ADIUS servers can verify user authentication information stored in a flat file or can plug into external sources like sequel databases, Eld app, Kerberos or active directory. 
    - Once the RADIUS server has evaluated the user authentication request, replies with one of three messages:
      - Access Reject
      - Access Challenge
      - Access Accept 

## Kerberos  

**Kerberos** 
- A network authentication protocol that uses tickets to allow entities to prove their identity over potentially insecure channels to provide mutual authentication. 
  -  It also uses symmetric encryption to protect protocol messages from eavesdropping and replay attacks. 
- Kerberos supports AES encryption and implements check sums to ensure data integrity and confidentiality. 
- When joined to a Windows Domain 2000 and higher, Kerberos is the default Authentication Protocol. 
- Microsoft implemented their own Kerberos service, with some modifications to the open protocol.
  - Addition of RC4 stream cipher 

The authentication tickets let users authenticate two services without requiring user name and password authentication, for every service individually.  
A ticket will expire after some time, but has provisions for automatic transparent renewal of the ticket.

How Kerberos Operates
- Enter the user name and password on their client machine. 
  - Kerberos client software will take the password and create a symmetric encryption key.
- The client sends a plain text message to the Kerberos authentication server (AS) which includes the user ID of the authenticating user. 
  - The AS uses the user ID to check if there's an account in the authentication database, like an active directory server. 
    - If so the AS will generate the secret key using the hashed passwords stored in the key distribution center server. 
  - The AS will then use the secret key to encrypt and send a message containing the client TGS session key. 
    - This is a secret key used for encrypting communications, with the ticket granting service (TGS), which is already known by the authentication server. 
  - The AS also sends a second message, with a ticket granting ticket (TGT), which is encrypted using the TGS secret key
    - TGT has information of the client ID, Ticket validity period and the client ticket granting service session key. 
- The first message can be decrypted using the shared secret key derived from the user password. It then provides the secret key, that can decrypt the second message giving the client a valid ticket granting ticket.
- The client has enough information to authenticate with the ticket granting server. Since the client has authenticated and received a valid ticket granting ticket, it can use the ticket granting ticket, to request access to services from within the Kerberos realm. 
  - This is done by sending a message to the TGS with encrypted TGT received from the AS earlier. 
- The client also sends a message, containing an authenticator which has the client ID and a time stamp, that's encrypted with the client ticket granting ticket session key from the AS.
- The ticket granting service decrypt the ticket granting ticket, using the ticket granting service secret key. Which provides the ticket granting service, with the client ticket granting service session key.
- The client will check if the ID of these two messages match, if they do it sends two messages back to the client.
  - The first one: 
    - Contains the server ticket which is comprised of the client ID, client address, validity period and the client server session key, encrypted using the service Secret key. 
  - The second one:
    - Contains the client server session key itself and is encrypted using the client ticket granted service session key.
- The client has enough information to authenticate itself to the service server or SS. 
  - The client sends two messages to the SS
    - The first:
      - The encrypted client to server ticket
        - Received from the TGS 
    - The second: 
      - New authenticator with the client ID and timestamp encrypted using the client server session key. 
- The SS decrypt the first message, using its secret key which provides it with the client server session key. The key is then used to decrypt the second message and it compares the client ID in the authenticator to the one included in the client to server ticket. 
  - If these match then the SS sends a message containing the timestamp from the client supplied authenticator. 
- The client then decrypt this message and checks at the timestamp is correct authenticating the server. 
- If everything succeeds, then access is granted. 

It's a single monolithic service. This creates a single point of failure danger, if the Kerberos service goes down, new users won't be able to authenticate and log in. 
  - If the Kerberos servers were compromised, attackers could impersonate any user by generating valid Kerberos tickets. 

Kerberos enforces strict time requirements, requiring the client and server clocks to be relatively closely synchronized, otherwise authentication will fail. 
  - Usually uses NTP to keep both parties synchronized using an NTP server. 

The trust model of Kerberos is also problematic, since it requires clients and services to have an established trust and the Kerberos server in order to authenticate using Kerberos. 
- This means it's not possible for users to authenticate using Kerberos, from unknown or untrusted clients. 
  - Such as BYOD, these would be incompatible or at least very challenging. 

## TACACS+

**Terminal Access Controller Access-Control System Plus** 
- It's a Cisco developed AAA protocol that was released as an open standard in 1993. 
- TACACS plus is primarily used for device administration, authentication, authorization, and accounting
  - As opposed to RADIUS, which is mostly used for network access, AAA.
- Though the differences are primarily related to the authorization and accounting portions, more so than authentication.
- TACACS plus is mainly used as an authentication system for network infrastructure devices, which tend to be high-value targets for attackers.  

TACACS+ separates Authentication, Authorization, and Accounting. It allows granular access control. Packet Encryption. RADIUS encrypts only the password in the access request packet. TACACS+ encrypts the entire packet content, ensuring a higher level of security.

## Single Sign-On  

**Single Sign-On (SSO)** 
- An authentication concept that allows users to authenticate once to be granted access to a lot of different services and applications. 
- SSO is accomplished by authenticating to a central authentication server, like an LDAP server.
  - Then provides a cookie or token that can be used to get access to applications configured to use SSO. 
    - Kerberos is a good EX:
      - The user would authenticate against the Kerberos service once, which would then grant them a ticket-granting ticket.
      - This can then be presented to the ticket-granting service in place of traditional credentials. The user can enter credentials once and gain access to a variety of services. 
  - It allows users to have one set of credentials that grant access to lots of services, making it less likely that passwords will be written down or stored insecurely.
  - This should also reduce the overhead for password assistance support and removes time spent re-authenticating. 
- Downside:
  - An attacker that manages to compromise the account has access to all applications and services that the account is permitted to ask. 
- Theft of SSO session cookies or tokens
    - Instead of targeting the credentials directly, they can try to steal the tokens directly since that token gives full access without requiring full authentication until the token expires.
An Example of an SSO system is the **OpenID decentralized authentication system**
- This is an open standard that allows participating sites known as relying parties to allow authentication of users utilizing a third-party authentication service. 
  - This allows sites to permit authentication without requiring the site itself to have authentication infrastructure, which can be tricky to implement and maintain.
- It also lets users access a site without requiring them to create a new account, simplifying access management across a wide variety of sites. 
- To ask for authentication:
  - The relying party looks up the OpenID provider, then establishes a shared secret with the provider if one doesn't already exist. 
    - The shared secret will be used to validate the OpenID provider messages. 
  - Then the user will be redirected or asked to authenticate in a new window through the identities providers login flow. 
  - Once authenticated, the user will be prompted to confirm if they trust the relying party or not. 
  - Once confirmed, credentials are relayed to the relying party, typically in the form of a token, not actual user credentials, which indicates the user is now authenticated to the service. 

# Authorization  
## Authorization and Access Control Methods  

**Authorization** 
- Pertains to describing what the user account has access to or does not have access too. 

If they're not permitted or authorized to access to service, the request would be denied by the ticket granting service. If the user is authorized, the ticket granting service, would return a ticket, which authorized the user to access the service. One very popular open standard for authorization and access delegation is OAuth, used by companies like Google, Facebook, and Microsoft.

## Mobile Security Methods  

-**Phishing:** Phishing attacks can use SMS messaging, email accounts, messages via numerous social media applications, or malicious links in browsers to target your mobile devices.

-**Malicious applications (malware):** Malware can take the form of apps designed to collect and transmit personal and corporate information to third parties.

-**Insecure Wi-Fi and “meddler in the middle” attacks:** An attacker places themself in the middle of two hosts that think they're communicating directly. The attacker may monitor the information from these hosts and potentially modify it in transit. Open or "free" Wi-Fi hotspots are especially susceptible to meddler in the middle and similar attacks.

-**Poor update habits for devices and apps:** An example is failure to install security patches regularly deployed through software and firmware updates. Unpatched devices and applications often contain exploits and vulnerabilities that attackers may use to collect sensitive data. 

## Access Control  

**OAuth** 
- An open standard that allows users to grant third-party websites and applications access to their information without sharing account credentials. 
  - Typically, this prompt will specifically list which pieces of information or access are being requested. 
  - Once confirmed, the identity provider will supply the third party with a token that gives them access to the user's information.
  - This token can then be used by the third party to access data or services offered by the identity provider directly on behalf of the user.  
> EX: Games wants access to your Facebook profile to put onto their leaderboard.  
  - The access token would have a scope which says that it can only be used to access email, not other services associated with the account. 
- OAuth permissions can be used in phishing style attacks to gain access to accounts without requiring credentials to be compromised. 
  - This works by sending phishing emails to potential victims that look like legitimate OAuth authorization requests. Which asked the user to grant access to some aspects of their account through OAuth.
  - Once the user grants access, the attacker has access to the account through the OAuth authorization token.  
- It's important to distinguish between OAuth and open ID. 
  - OAuth is specifically an authorization system and open ID is an authentication system though they're usually used together.
  - Open ID connect is an authentication layer built on top of OAuth point designed to improve upon open ID, and build better integration with OAuth authorizations.  
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/adefb380-f80d-483f-87c9-3ff639a85f7b)
  
TACACS+ is a part of AAA System. 
- It handles authorization along with authentication. 
  - This is done once a user is authenticated by allowing or disallowing access for the user account to run certain commands or access certain devices. 
  - This not only allows admin access for users that administer devices while still allowing less privileged access to other users when necessary. 
  - EX: since your networking teams are responsible for configuring and maintaining your network switches. Routers and other infrastructure, you'd give them admin access to your network and equipment. Meanwhile, you can have limited read only access to your support team since they don't need to be able to make changes to switch configurations in their jobs. Read only access is enough for them to troubleshoot problems. The rest of the user accounts would have no access at all and wouldn't be permitted to connect to the networking infrastructure. 

RADIUS also allows you to authorize network access. 
- You may want to permit some users to have WiFi and VPN access while others may not need this. 
- When they authenticate to the radius server, if the authentication succeeds, the radius server returns configuration information to the network access server. This includes authorizations, which specifies what network services the user is permitted to access. 

## Access Control List 

**Access Control List (ACL)**
- A way of defining permissions or authorizations for objects. 
  - The most common would be with file system permissions. 
    - A file system would have an ACL which is a table or database, with a list of entries specifying access rights for individuals or groups for various objects on the file system like folders, files, or programs. 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/44de2dee-2384-4bd1-b2d2-31baca62afef)
  
    - These individual access permissions per object are called access control entries and they make up the ACL. 
    - Individual entries can define permissions controlling whether or not a user or group can read, write or execute objects. 
- ACLs are also used extensively in network security, applying access controls to routers, switches, and firewalls. 
  - Network ACLs are used for restricting and controlling access to host their services running on hosts within your network.  
  - Network ACLs can be defined for incoming and outgoing traffic. They can also be used to restrict external access to systems and limit outgoing traffic to enforce policies or to prevent unauthorized outbound data transfers. 

# Accounting  
## Tracking Usage and Access  

**Accounting** 
- Keeping records of what resources and services your users access or what they did when they were using your systems. 
- TACACS+ is a device access AAA system that manages who has access to your network devices and what they do on them.
- Cisco's AAA system supports accounting of individual commands executed connection to and from network devices, commands executed in privileged mode and network services and system details like configuration reloads or reboots. 
- Radius would track details like session duration, client location and bandwidth or other resources used during the session. This is because radius is a network access AAA system so it tracks details about network access and usage. 
  - Radius accounting kicks off with the network access server sending an accounting request packet to the accounting server that contains an event record to be logged. 
  - This starts the accounting session on the server. The server replies with an accounting response indicating that the message was received.
  - The NAS will continue sending periodic accounting messages with statistics of the session until an accounting stop packet is received. 
    - Radius accounting can be used for billing purposes by ISPs. Because it records the length of a session and the amount of data sent and received by the user.
    - This data can also be used to enforce data or time quotas, limiting the duration of sessions or restricting the amount of data that can be sent or received.  

# Module 3 Glossary  

-**Access Control Entries:** The individual access permissions per object that make up the ACL

-**Access Control List (ACL):** It is a way of defining permissions or authorizations for objects

-**Accounting:** Keeping records of what resources and services your users access or what they did when they were using your systems

-**Auditing:** It involves reviewing records to ensure that nothing is out of the ordinary

-**Authentication:** A crucial application for cryptographic hash functions

-**Authentication server (AS):** It includes the user ID of the authenticating user

-**Authorization:** It pertains to describing what the user account has access to or doesn't have access to

-**Bind:** It is how clients authenticate to the server

-**Biometric authentication:** Authentication that uses Biometric data 

-**Certificate Revocation List (CRL):** A means to distribute a list of certificates that are no longer valid

-**Client certificates:** They operate very similarly to server certificates but are presented by clients and allow servers to authenticate and verify clients

-**Counter-based tokens:** They use a secret seed value along with the secret counter value that's incremented every time a one-time password is generated on the device

-**Data information tree:** A structure where objects will have one parent and can have one or more children that belong to the parent object

-**Distinguished name (DN):** A unique identifier for each entry in the directory 

-**Extensible authentication protocol (EAP over LAN, or EAPOL):** A standard authentication protocol

-**Identification:** The idea of describing an entity uniquely

-**Kerberos:** A network authentication protocol that uses tickets to allow entities to prove their identity over potentially insecure channels to provide mutual authentication

-**Lightweight Directory Access Protocol (LDAP):** An open industry-standard protocol for accessing and maintaining directory services; the most popular open-source alternative to the DAP

-**Multifactor authentication (MFA):** A system where users are authenticated by presenting multiple pieces of information or objects

-**Network time protocol (NTP):** A network protocol used to synchronize the time between the authenticator token and the authentication server

-**OAuth:** An open standard that allows users to grant third-party websites and applications access to their information without sharing account credentials

-**One-time password (OTP):** A short-lived token, typically a number that's entered along with a username and password

-**One-time password (OTP) tokens:** Another very common method for handling multifactor

-**OpenID:** An open standard that allows participating sites known as Relying Parties to allow authentication of users utilizing a third party authentication service

-**Organizational units (OUs):** Folders that let us group related objects into units like people or groups to distinguish between individual user accounts and groups that accounts can belong to

-**Physical tokens:** They take a few different forms, such as a USB device with a secret token on it, a standalone device which generates a token, or even a simple key used with a traditional lock

-**Remote Authentication Dial-in User Service (RADIUS):** A protocol that provides AAA services for users on a network

-**Risk mitigation:** Understanding the risks your systems face, take measures to reduce those risks, and monitor them

-**Security keys:** Small embedded cryptoprocessors, that have secure storage of asymmetric keys and additional slots to run embedded code

-**Single Sign-on (SSO):** An authentication concept that allows users to authenticate once to be granted access to a lot of different services and applications

-**StartTLS:** It permits a client to communicate using LDAP v3 over TLS

-**TACACS+:** It is a device access AAA system that manages who has access to your network devices and what they do on them

-**Ticket granting service (TGS):** It decrypts the Ticket Granting Ticket using the Ticket Granting Service secret key, which provides the Ticket Granting Service with the client Ticket Granting Service session key

-**Time-based token (TOTP):** A One-Time-Password that's rotated periodically

-**U2F (Universal 2nd Factor):** It's a standard developed jointly by Google, Yubico and NXP Semiconductors that incorporates a challenge-response mechanism, along with public key cryptography to implement a more secure and more convenient second-factor authentication solution

-**Unbind:** It closes the connection to the LDAP server

-**XTACACS:** It stands for Extended TACACS, which was a Cisco proprietary extension on top of TACACS