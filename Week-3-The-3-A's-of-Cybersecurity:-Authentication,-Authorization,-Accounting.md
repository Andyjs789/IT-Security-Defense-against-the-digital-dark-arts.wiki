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
