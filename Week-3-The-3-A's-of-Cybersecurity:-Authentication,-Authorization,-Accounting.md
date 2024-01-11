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