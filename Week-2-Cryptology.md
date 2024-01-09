# Symmetric Encryption  
## Cryptology  

**Cryptology** 
- Hiding messages from potential enemies. 

**Encryption** 
- The act of taking a message, called plaintext, and applying an operation to it, called a cipher, so that you receive a garbled, unreadable message as the output, called ciphertext. 

**Decryption** 
- The reverse process, taking the garbled output and transforming it back into the readable plaintext.

**Encryption Algorithm** 
- The underlying logic of process that's used to convert the plaintext into ciphertext 
  - These algorithms are usually very complex mathematical operations. 

**Security through Obscurity** 
- If no one knows what algorithm we're using or general security practice, then we're safe from attackers. 

**Kerckhoffs's Principle** 
- This principle states that a cryptosystem:
  - **Cryptosystem** 
    - A collection of algorithms for key generation and encryption and decryption operations that comprise a cryptographic service should remain secure-even if everything about the system is known, except the key. 
      - What this means is that even if your enemy knows the exact encryption algorithm you use to secure your data, they're still unable to recover the plaintext from an intercepted ciphertext. 
      
**Cryptography**
- Overarching discipline that covers the practice of coding and hiding messages from third parties. 
  - The study of this practice is Cryptology.

**Cryptanalysis** 
- Looking for hidden messages or trying to decipher coded messages. 
- **Frequency Analysis**
  - The practice of studying the frequency with which letters appear in a ciphertext. 

**Steganography**
- The practice of hiding information from observers but not encoding it. 
  - Think of it like invisible messages, their not encoded just hidden. 

## Symmetric Cryptography  

**Symmetric Cryptography**
- They use the same key to encrypt and decrypt messages. 

**Substitution Cipher**
- An encryption mechanism that replaces parts of your plaintext with ciphertext. 
  - EX: Hello World: O=Y - Helly Wyrld
- **Caesar Cipher**
  - A substitution Alphabet. 
    - Replacing characters in the alphabet with others, usually by shifting or rotating the alphabet, a set of numbers or characters. 
  - **ROT13**
    - A popular example where the alphabet is rotated 13 places. 
    - Also known to really be a Caesar Cipher that uses a Key of 13. 

**Stream Cipher**
- Takes a stream of input and encrypts the stream one character or one digit at a time, outputting one encrypted character or digit at a time. 
  - There's a one-to-one relationship between data in an encrypted data out.

**Block Cipher**
- The cipher takes data in, places it into a bucket or block of data that's a fixed size, then encodes that entire block as one unit. 
  - If the data to be encrypted isn't big enough to fill the block, the extra space will be padded to ensure the plain text fits into the blocks evenly.

Generally speaking, stream ciphers are faster and less complex to implement, but they can be less secure than block ciphers if the key generation and handling isn't done properly. 
If the same key is used to encrypt data two or more times, it's possible to break the cipher, and to recover the plaintext.
  - To avoid key reuse, initiate vector or IV. 
    - A bit of random data that's integrated into the encryption key, and the resulting combined key is then used to encrypt the data.
      -The idea behind this is, if you have one shared master key, then generate a onetime encryption key. That encryption key is used only once by generating a new key using the master one and the IV.

## Symmetric Encryption Algorithms  

**Data Encryption Standard (DES)** 
- Designed in the 1970s by IBM, with some input from the US National Security Agency. 
  - Was adopted as an official FIPS.
    - **FIPS** 
      - Federal Information Processing Standard
  - This means that DES was adopted as a federal standard for encrypting and securing government data. 

DES is a symmetric block cipher that uses 64 bit key sizes and operates on blocks 64 bits in size.
- Though key size is technically 64 bits in length, eight bits are used only for parity checking. A simple form of error checking. 
  - This means that the real-world key length for DES is only 56 bits.
  - The key is a unique piece that protects your data and the symmetric key must be kept secret to ensure the confidentiality of the data being protected. 
  - The key size defined in bits is the total number of bits or data that comprises the encryption key.
    - You can think of the key size as the upper limit for the total possible keys for a given encryption algorithm.
  - Key length is super-important in cryptography since it essentially defines the maximum potential strength of the system.  
    - EX: Imagine an ideal symmetric encryption algorithm where there are no flaws or weaknesses in the algorithm itself. In this scenario, the only possible way for an adversary to break your encryption would be to attack the key instead of the algorithm. 
      - One way they attack is through guessing the correct key. 
        - Brute Force Attack
        - But you can avoid this normally by having longer key length. 

In 2001 DES was replaced by AES. 
- **Advanced Encryption Standard** 
  - The first and only public cipher that's approved for use with top secret information by the United States National Security Agency. 
  - Symmetric block cipher similar to DES but uses 128 bit blocks, twice the size of DES blocks and supports key lens of 128 bit, 192 bit, or 256-bit. 
Because of the large key size, brute-force attacks on AES are only theoretical right now because the computing power required or time required using modern technology exceeds anything feasible today.

An important thing to keep in mind when considering various encryption algorithms is speed and ease of implementation.
- An algorithm shouldn't be overly difficult to implement because complicated implementation can lead to errors and potential loss of security due to bugs introduced in implementation.
- Speed is important because sometimes data will be encrypted by running the data through the cipher multiple times. 

This is why some platforms implement these cryptographic algorithms and hardware to accelerate the processes and remove some of the burden from the CPU, for example modern CPUs from Intel or AMD have AES instructions built into the CPUs themselves. This allows for far greater computational speed and efficiency when working on cryptographic workloads.

Previous popular algorithm, been proven to be weak and is discouraged from use. 
- **Rivest Cipher 4 (RC4)** 
  - A symmetric stream cipher that gained widespread adoption because of its simplicity and speed. 
  - Supports key sizes from 40 bits to 2048, the brute-force attacks aren't the problem but the cipher itself has inherent weaknesses and vulnerabilities that aren't only theoretically possible. 

The preferred secure configuration is TLS 1.2 with AES GCM, a specific mode of operation for the AES block cipher that essentially turns it into a stream cipher.
GCM or Galois/Counter Mode works by taking randomized seed value, incrementing this, and encrypting the value, creating sequentially numbered blocks of ciphertext. 
- **Seed Value** 
  - A secret value that is used to initialize a process that is generated by software using one or more values. 
The ciphertexts are then incorporated into the plain text to be encrypted.

# Public Key or Asymmetric Encryption  
## Asymmetric Cryptography 

Asymmetric or Public key ciphers. 
When people are trying to have a private communication process, they first must generate a private key and from that private key, a public key is made.
- They both exchange public keys and when they send a message, their message will use be encrypted by the public key which can only be decrypted by the others private key. 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/494181d7-60c0-46a1-b2af-d7fb09ee7087)  

**Public Key Signatures** 
- Composing a message and combining it with the private key to generate a digital signature. When this message that has the digital signature, the public key, and the original message is sent through without any fail, it is safe to say it's from the original user who sent it.
  - If the message was tampered with in anyway, the verification of the digital signature will fail and the message should not be trusted. 

**Three concepts of Asymmetric Crypto System** 
- Confidentiality
  - Granted through the encryption-decryption mechanism, since our encrypted data is kept confidential and secret from unauthorized third parties. 
- Authenticity 
  - Granted by the digital signature mechanism, as the message can be authenticated or verified that it wasn't tampered with.
- Non-repudiation 
  - Means that the author of the message isn't able to dispute the origin of the message. This message is assured to cam from the person that was claiming to have written the message. 

## Symmetric Cryptography, Part Two  

With symmetric encryption, we need some way to securely communicate the shared secret or key with the other party. The symmetric encryption algorithms are faster and more efficient at encrypting large amounts of data. 
While asymmetric encryption works really well in untrusted environments, it's also computationally more expensive and complex. 
Many secure communication schemes do now is take advantage of both. 
- In asymmetric encryption, algorithm is chosen as a key exchange mechanism or cipher. What this means is that, the symmetric encryption key or shared secret, is transmitted securely to the other party using asymmetric encryption to keep the shared secret secure in transit. Once the shared secret is received, data can be sent quickly and efficiently and securely using an asymmetric encryption cipher.  
  - In other words: Use Asymmetric to transmit the Symmetric key securely and the data can be sent quickly and efficiently and securely using an asymmetric encryption cipher. 

**Message Authentication Codes (MAC)** 
- A family of cryptographic functions that is parameterized by a symmetric key. Each of the functions can act on input data (called a “message”) of variable length to produce an output value of a specified length.
- A bit of information that allows authentication of a received message, ensuring that the message came from the alleged sender and not a third party masquerading as them.
- It is similar to digital signatures using public key cryptography. 
  - It differs slightly since the secret key that's used to generate the MAC, is the same one that's used to verify it. 
    - In this sense, it's similar to symmetric encryption system and the secret key must be agreed upon by all communicating parties beforehand or shared in some secure way. 

**Keyed Hash Message Authentication Code (HMAC)** 
- HMAC uses a cryptographic hash function along with a secret key to generate a MAC. 
  - Any cryptographic hash functions can be used like SHA-1 or MD5. The strength or security of the MAC, is dependent upon the underlying security of the cryptographic hash function used. 
    - The MAC is verified by the receiver by performing the same operation on the received message, then comparing the computed MAC with the one received with the message. If the MACs are the same, then the message is authenticated.

**Cipher-Based Message Authentication Codes (CMAC)** 
- Based on symmetric encryption ciphers, either block or stream. 
  - The process is similar to HMAC, but instead of a using a hashing function to produce a digest, a symmetric cipher with a shared key is used to encrypt the message and the resulting output is used as the MAC. 

**Cipher Block Chaining Message Authentication Codes (CBC-MAC)** 
- A mechanism for building MACs using block ciphers. This works by taking a message and encrypting it using a block cipher operating in CBC mode.
  - **CBC mode**
    - An operating mode for block ciphers that incorporates the previously encrypted blocks ciphertext in the next blocks of plain texts so it builds a chain of encrypted blocks that require the full unmodified and chance to decrypt. 

## Asymmetric Encryption Algorithms  

Popular Key exchange Algorithm:
- **Diffie-Hellman (DH)** 
  - EX: First, Suzanne and Darryl agree on the starting number, that would be random and will be a very large integer. This number should be different for every session and doesn't need to be secret. Next, each person chooses another randomized large number, but this one is kept secret. Then, they combine their shared number with their respective secret number and send the resulting mixed to each other. Next, each person combines their secret number with the combined value they received from the previous step. The result is a new value that's the same on both sides without disclosing enough information to any potential eavesdroppers to figure out the shared secret.
  - This algorithm was designed solely for key exchange. 
  - Been used in the PKI System
    -**Public Key Infrastructure System (PKI)** 
      - Refers to tools used to create and manage public keys for encryption, which is a common method of securing data transfers on the internet. PKI is built into all web browsers used today, and it helps secure public internet traffic. 
- **Elliptic Curve Cryptography (ECC)** 
  - A public-key encryption system that uses the algebraic structure of elliptic curves over finite fields to generate secure keys. 
    - Traditional public key systems make use of factoring large prime numbers, whereas ECC makes use of elliptic curves.
  - An elliptic curve is composed of a set of coordinates that fit an equation similar to something like y to the second = x to the third plus ax + b. 
    - Horizontal symmetry, which means that at any point in the curve can be mirrored along the x-axis and still make up the same curve.
      - Any non-vertical line will intersect the curve in three places at most. It's this last property that allows elliptic curves to be used in encryption.
    - The benefit of elliptic curve based encryption systems is that they're able to achieve security similar to traditional public key systems with smaller key sizes. 
      - EX: A 256 bit elliptic curve key would be comparable to a 3072 bit RSA key. This is really beneficial, since it reduces the amount of data needed to be stored and transmitted when dealing with keys.

Both Diffie-Hellman and DSA have elliptic curve variants, referred to as ECDH and ECDSA. 
- The US NIST recommends the use of EC encryption, and the NSA allows its use to protect up to top secret data with 384 bit EC keys. 

# Hashing  
## Hashing  

**Hashing (a hash function)** 
- Hashing is a data security technique used to convert data values into alternate, unique identifiers called hashes for quick and secure access. Hashing can be used for data security because the one-way process prevents access to or tampering with the source data.
- A type of function or operation that takes in an arbitrary data input and maps it to an output of fixed size, called hash or digest. 
  - When you feed in any amount of data into a hash function and the resulting output will always be the same size, but the output should be unique to the input, such that two different inputs should never yield the same output. 
  - Hashing can also be used to identify duplicate datasets and databases or archives to speed up searching of tables or to remove duplicate data to save space. 
- **Cryptographic Hashing** 
  - Distinctly different from encryption because cryptographic hash functions should be one directional. 
    - They're similar in that you can input plain texts into the hash function and get output that's unintelligible, but you can't take the hash output and recover the plaintext.
      - The ideal cryptographic hash function should be deterministic
        - The same input value should always return the same hash value. 
- **Hash Collision** 
  - Two different inputs mapping to the same output. 

**HASH EX:** 

![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/1de40979-d863-4616-a742-1a4892c40c03)  

- The only difference is upper and lower case lettering, but that small difference creates a completely different hash output. 

![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/2b31714b-30b0-46c6-95be-38a32487554e)  

- This uses a real hash function, *md5sum* 

## Hashing Algorithms  

**MD5** 
- Popular and widely used hash function in the early 1990s as a cryptographic hashing function. 
- Operates on a 512 bit block and generates 128 bit hash digest. 

**SHA1** 
- A more secure version of MD5, but because the flaw was not deemed critical MD5 continued. 
- Part of the Secure Hash Algorithm suite of functions designed by the NSA and published in 1995. 
- Operates 512 bit block and generates 160 digest. 
- SHA2 and SHA3 are out.

2004: MD5 was discovered to be susceptible to Hash Collisions. 
2008: Demonstrated the ability to create a fake SSL certificate that validated due to an MD5 hash collision. 
2017: The first full collision of SHA1 was published. Using significant CPU and GPU resources, two unique PDF files were created that result in the same SHA1 hash.

**Message Integrity Check (MIC)** 
- A hash digest in question. 
- Think of it as a checksum for the message, ensuring that the contents of the message weren't modified in transit. 
  - It doesn't use secret keys, which means the message isn't authenticated. There's nothing stopping an attacker from altering the message, recomputing the checksum, and modifying the MIC attached to the message. 
  - Think of MICs as protecting against accidental corruption or loss, but not protecting against tampering or malicious actions.

## Hashing Algorithms (Cont.)  

When you log into your email account, the password you entered is run through the hashing function and then the resulting hash digest is compared against the hash on file. If the hashes match, then we know the password is correct and you're authenticated.
- By only storing password hashes, the worst the attacker would be able to recover would be password hashes, which aren't really useful on their own. 
  - If the attacker wanted to figure out what passwords correspond to the hashes they stole. They would perform a brute force attack against the password hash database. 

A successful brute force attack, against even the most secure system imaginable, is a function of attacker time and resources. 
  - Brute force attacks technically cannot be stopped. If an attacker has unlimited time and or resources, any system can be brute forced. 

Another common method to help raise the computational bar and protect against brute force attacks, is to run the password through the hashing function multiple times. 

**Rainbow Table**
- A pre computed table of all possible password values, and their corresponding hashes.
- A rainbow table is a tool used by hackers to decipher encrypted passwords from a set of hashes. Starting with the last hash in each chain, they work their way back through the rainbow table's hashes until they locate one that matches the target hash.  

![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/d8f9bbac-0509-40b9-9ebe-31e4e17aca47)  

- An attacker can determine what the corresponding password is for a given hash, by just looking up the hash in their rainbow table. This is unlike a brute force attack, where the hash is computed for each guess attempt. 
  - How to protect yourself from rainbow tables? 
    - **Password Salt** 
      - Additional randomized data that's added into the hashing function to generate a hash that's unique to the password and salt combination. 
        - How it works: A randomly chosen large salt is concatenated or attacked onto the end of the password. The combination of salt and password is then run through the hashing function to generate the hash, which is then stored alongside the salt. What this means now for an attacker, is that they'd have to compute a rainbow table for each possible salt value. If a large salt is used, the computational and storage requirements to generate useful rainbow tables becomes almost infeasible. 
          - Early UNIX systems used 12 bit salt which was a total of 4096 salts. 
          - Modern systems have 128bit salts so there is 2^1l28 power possible salts, an attack would take way too much resources. 

# Cryptography Applications 
## Public Key Infrastructure  

**Public Key Infrastructure (PKI)** 
- A system that defines the creation, storage and distribution of digital certificates. 
  - **Digital Certificates** 
    - A file that proves that an entity owns a certain public key.
      - A certificate contains information about the public key, the entity it belongs to, and a digital signature from another party that has verified this information. 

**Certificate Authority (CA)** 
- The entity that is responsible for storing, issuing, and signing certificates. 

**Registration Authority (RA)** 
- Responsible for verifying the identities of any entities requesting certificates to be signed and stored with the CA. 

This role is usually lumped together with the CA. A central repository is needed to securely store and index keys, and a certificate management system of some sort, makes managing access to storage certificates and issuance of certificates easier. 
There are different types of certificates that have different applications.
- Most familiar would be SSL or TLS
  - SSL/TLS stands for secure sockets layer and transport layer security. It is a protocol or communication rule that allows computer systems to talk to each other on the internet safely. SSL/TLS certificates allow web browsers to identify and establish encrypted network connections to web sites using the SSL/TLS protocol. 
  - Client: Web browser, verifies that the subject of the certificate matches the host name of the server the client is trying to connect to. The client also verifies that the certificate is signed by a certificate authority that the client trusts. 
  - It is possible for a certificate to be valid for multiple host names. 
    - **Wildcard Certificate** 
      - Where the host name is replaced with an asterix denoting validity for all host names within a domain. 
    - **Self Signed Certificate**
      - Basically be signed your own public key using your private key. Unless you already trusted this key, this certificate would fail to verify. 
    - **SSL/TLS Client Certificate** 
      - Optional component of SSL/TLS connections and less commonly seen that server certificates. 
      - These are certificates that are bound to clients and are used to authenticate the client to the server, allowing access control to an SSL/TLS service. 
  
These are different from server certificates, in that the client certificates aren't issued by a public CA. Usually, the service operator would have their own internal CA which issues and manages client certificates for their service. 

    - **Code Signing Certificates** 
      - Used for signing executable programs. This allows users of the signed applications to verify the signatures and ensure that the application was not tampered with. It also lets them verify that the application came from the software author and is not a malicious twin. 

Certificate Authority Trust: 
- PKI is dependent on trust relationships between entities and clients. 
  - This trust starts with **Root Certificate Authority** 
    - These are self-signed because they are the start and there is no higher authority that can sign on the behalf. 
    - This root certificate authority can now use the self-signed certificate and the associated private key to begin signing other public keys and issuing certificates. It builds a tree structure with the root private key at the top of the structure. 
    - If the root CA signs a certificate and sets a field in the certificate called CA to true, this marks a certificate as an intermediary or subordinate CA. 
      - This means that the entity that this certificate was issued to can now sign other certificates, and this CA has the same trust as the root CA. 
      - **Intermediary CA**
        - Can also assign other intermediate CAs. 
A certificate that has no authority as a CA is known as an end-entity or leaf certificate. 
In order to bootstrap this chain of trust, you have to trust a root CA certificate, otherwise, the whole chain is untrusted. This is done by distributing root CA certificates via alternative channels. Each major OS vendor ships a large number of trusted root CA certificates with their OS. 

## Certificates  

The X.509 standard is what defines the format of digital certificates. Used in 1988 and now currently the standard is Version 3. 
- Also defines a certificate revocation list.
  - **Certificate Revocation List (CRL)** 
    - A means to distribute a list of certificates that are no longer valid. 
- The fields defined in an X.509
  - **Version** 
    - What version of the X.509 standard the certificate adheres to. 
  - **Serial Number** 
    - A unique identifier for the certificate assigned by the CA, which allows the CA to manage and identify individual certificates. 
  - **Certificate Signature Algorithm** 
    - This field indicates what public key algorithm is used for the public key and what hashing algorithm is used to sign the certificate. 
  - **Issuer Name** 
    - This field contains information about the authority that signed the certificate. 
  - **Validity**
    - Has two sub fields, *Not Before* and *Not After*
    - Defines the dates when the certificate is valid for. 
  - **Subject** 
    - Contains identifying information about the entity the certificate was issued to. 
  - **Subject Public Key Info** 
    - These two subfields define the algorithm of the public key along with the public key itself. 
    - **Certificate Signature Algorithm** 
      - Same as the subject public key and field, these two fields **MUST** match. 
  - **Certificate Signature Value** 
    - The digital signature data itself. 
  - **Certificate Fingerprints** 
    - These are not in the fields in the certificate itself, but are computed by clients when validated or inspecting certificates.  

Alternative to the centralized PKI model of establishing trust and binding identities is what's called the web of trust.
**Web of Trust**
- Individuals sign public keys instead of CA. 
  - Before an individual signs a key, they should first verify the person's identity through an agreed upon mechanism, usually by checking some form of identification, driver's license, passport, etc. 
    - Once they've determined the person is who they claim to be, signing their public key is basically vouching for this person. 
      - This is reciprocal, both parties sign each others keys.  
- **Key Signing Parties** 
  - Where participants perform the same verification and signing. At the end of the party, everyone's public keys should have been signed by every other participant, establishing a web of trust. 

## Cryptography in Action  

HTTPS is the secure version of HTTP, the hypertext transport protocol. 
- HTTPS can also be called HTTP over SSL or TLS since it's essentially encapsulating the HTTP traffic over an encrypted secured channel utilizing SSL or TLS.

**TLS**
- It's important to call out that TLS is actually independent of HTTPS, and is actually a generic protocol to permit secure communications and authentication over a network. 
  - TLS is also used to secure other communications aside from web browsing like VoIP calls, such as Skype or Hangouts, email, instant messaging, and even WIFI network security. 
- TLS grants us three things: 
  - A secure communication line
    - Data being transmitted is protected from potential eavesdroppers. 
  - The ability to authenticate both parties communicating, through typically only the server is authenticated by the client. 
  - The integrity of communications
    - There are checks to ensure that messages aren't lost or altered in transit. 
- TLS essentially provides a secure channel for an application to communicate with the service. 
  - The mechanism to establish this channel is referred to as a TLS handshake.
    - **TLS Handshake** 
      - The handshake process kicks off with a client establishing a connection with a TLS enabled service referred to in the protocol as ClientHello. 
        - This includes information about the client, like the version of the TLS that the client supports, a list of cipher suites that it supports, and maybe some additional TLS options.
      - The server then responds with a ServerHello message in which it selects the highest protocol version in common with the client and chooses a cipher suite from the list to use. 
      - It also transmits its digital certificate and a final ServerHelloDone message.
      - The client would then validate the certificate that the server sent over to ensure that it's trusted and it's for the appropriate host name. Assuming the certificate checks out, the client then sends a ClientKeyExchange message. 
        - The client chooses a key exchange mechanism to securely establish a shared secret with the server which will be used with a symmetric encryption cipher to encrypt all further communications. 
        - The client also sends a ChangeCipherSpec message indicating that it's switching to secure communications now that it has all the information needed to begin communicating over the secure channel. 
      - Followed by an encrypted Finished message which also serves to verify that the handshake completed successfully.
      - The server replies with a ChangeCpherSpec and an encrypted Finished message, once the shared secret is received. 
      - Once complete, application data can begin to flow over the now secured channel 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/e93b5015-cfd1-4d2d-bb0b-73183f51ce20)  

  - **Session Key** 
    - The shared symmetric encryption key used in TLS sessions to encrypt data being sent back and forth. 
    - This key is derived from a public private key, if the private key is compromised then an attacker could decode all messages that were encoded with that key. 
      - To defend against this there is Forward Secrecy
        - **Forward Secrecy** 
          - This is a property of a cryptographic system so that even in the event that the private key is compromised, the session keys are still safe.
        - **SSH** 
          - A secure network protocol that uses encryption to allow access to a network service over unsecured networks.
> It's very important that remote login and Shell protocols use encryption. Otherwise, these services will be transmitting user names and passwords along with keystrokes and terminal output in plain text.
          - SSH uses public key cryptography to authenticate the remote machine that the client is connecting to and has provisions to allow user authentication via client certificates if desired. 
          - SSH is very flexible and supports:
            - Variety of different key exchange mechanisms like DH
            - Variety of symmetric encryption ciphers
            - Variety of authentication methods 
> When using public key authentication, a key pier is generated by the user who wants to authenticate. They then must distribute those public keys to all systems that they want to authenticate to using the key pair. 

**Pretty Good Privacy (PGP)** 
- An encryption application that allows authentication of data, along with privacy from third parties, relying upon asymmetric encryption to achieve this.
  - It's most commonly used for encrypted email communication, but it's also available as a full disk encryption solution or for encrypting arbitrary files, documents or folders. 
- PGP is widely regarded as very secure, with no known mechanisms to break the encryption via cryptographic or computational means 

## Securing Network Traffic  

**Virtual Private Network (VPN)** 
- A mechanism that allows you to remotely connect a host or network to an internal private network, passing the data over a public channel, like the internet. 
  - VPN Solutions:
    - **Internet Protocol Security (IPsec)** 
      - A VPN protocol that was designed in conjunction with IPV6. 
      - IPsec works by encrypting an IP packet and encapsulating the encrypted packet inside an IPsec packet. 
        - This encrypted packet then gets routed to the VPN end-point where the packet is de-encapsulated and decrypted then sent to the final destination. 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/c28f9bc5-74ae-42cb-ae18-09e5b746170a)  
      - IPsec supports two modes of operations:
        - Transport Mode  
          - When transport mode is used, only the payload of the IP packet is encrypted, leaving the IP headers untouched. 
            - Authentication headers are also used, header values are hashed and verified along with the transport and application layers. This would prevent the use of anything that would modify these values like NAT or PET.
        - Tunnel Mode 
          - In tunnel mode, the entire IP packet, header payload and all, is encrypted and encapsulated inside a new IP packet with new headers.  
While not a VPN solution itself, L2TP or layer two tunneling protocol is typically used to support VPNs. 
- **L2TP**
  - Doesn't provide encryption itself, it's a simple tunneling protocol that allows encapsulation of different protocols or traffic over a network that may not support the type of traffic being sent.
  - L2TP can also just segregate and manage the traffic.
  - ISPs will use L2TP to deliver network access to a customer's end point. 
    - Combination of L2TP and IPsec is L2TP IPsec. 
      - The establishment of an L2TP IPsec connection works by first negotiating an IPsec security association which negotiates the details of the secure connection including key exchange if used. 
        - It can also share secrets, public keys and a number of other mechanisms. 
      - Secure communication is established using encapsulating security payload. It's a part of the IPsec suite of protocols which encapsulates IP packets providing confidentiality, integrity and authentication of the packets. 
      - Once secure encapsulation has been established, negotiation and establishment of the L2TP tunnel can proceed.
      - L2TP packets are now encapsulated by IPsec protecting information about the private intern network. 
        - An important distinction to make in this setup is the difference between the tunnel and the secure channel.
          - **Tunnel** 
            - The tunnel is provided by L2TP which permits the passing of unmodified packets from one network to another.
          - **Secure Channel** 
            - The secure channel, on the other hand, is provided by IPsec which provides confidentiality, integrity and authentication of data being passed. 

SSL, TLS is also used in some VPN implementations to secure network traffic as opposed to individual sessions or connections.
  - An example of this is OpenVPN
    - Uses the open SSL library to handle key exchange and encryption of data along with control channels. 
      - This enables OpenVPN to make use of all the ciphers implemented by the open SSL library. 
    - Authentication methods supported our pre-shared secrets, certificate-based and user name password. 
      - Certified-Base
        - Certificate-based authentication would be the most secure option, but it requires more support and management overhead since every client must have a certificate.
      - Username Password
        - User name password authentication can be used in conjunction with certificate authentication, providing additional layers of security. 
      - OpenVPN can operate over either TCP or UDP, typically over ports 1194.
      - It supports pushing network configuration options from the server to a client and it supports two interfaces for networking.
      - It can either rely on a layer 3 IP tunnel or a layer 2 ethernet tap. 
        - The ethernet tap is more flexible, allowing it to carry a wider range of traffic. 

## Cryptographic Hardware  

**TPM** 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/9cc4d932-fcde-4eb5-a41f-b58db90b3e09)  
- This is a hardware device that's typically integrated into the hardware of a computer that's a dedicated crypto processor.
- TPMs offer secure generation of: 
  - Secure generation of keys
    - A TPM has unique secret RSA key burned into the hardware at the time of manufacturer, which allows the TPM to perform things like hardware authentication.
    - This can detect unauthorized hardware changes to a system.   
  - Random number generation
  - Remote attestation
    - The idea of a system authenticating its software and hardware configuration to a remote system. 
      - This enables the remote system to determine the integrity of the remote system. 
        - This can be done using a TPM by generating a secure hash of the system configuration using the unique RSA key embedded in the TPM itself.
  - Data binding and sealing 
    - It involves using the secret key to derive a unique key that's then used for encryption of data. 
      - This binds the encrypted data to the TPM and by extension the system the TPM is installed in, since only the key stored in hardware in the TPM will be able to decrypt the data. 
    - Data sealing is similar to binding since data is encrypted using the hardware backed encryption key. But, in order for the data to be decrypted, the TPM must be in a specified state.
> The most secure implementation is the discrete chip since these chip packages also incorporate physical tamper resistance to prevent physical attacks on the chip. 
- On Mobile devices they have secure element.
  - **Secure Element** 
    - Similar to a TPM, it's a tamper resistant chip often embedded in the microprocessor or integrated into the mainboard of a mobile device.  
      -It supplies secure storage of cryptographic keys and provides a secure environment for applications. 
- The evolution of Secure Element was TEE. 
  - **Trusted Execution Environment (TEE)** 
    - It provides a full-blown isolated execution environment that runs alongside the main OS.  
      - This provides isolation of the applications from the main OS and other applications installed there.
    - It also isolates secure processes from each other when running in the TEE. 
TPMs are most commonly used to ensure platform integrity, preventing unauthorized changes to the system either in software hardware and full disk encryption, utilizing the TPM to protect the entire contents of the disc. 

**Full Disk Encryption (FTE)** 
- The practice of encrypting the entire drive of the system, not just sensitive files in the system. 
  - Options for FTE
    - PGP
      - Commercial Product 
    - Bitlocker 
      - Microsoft product that integrates well with TPM.
    - Filevault 2
      - Apple Product
    - dm-crypt 
      - Open source software which provides encryption for Linux systems. 
- An FTE D configuration will have one partition or logical partition that holds the data to be encrypted, typically, the root volume, where the OS is installed. 
  - In order for the volume to be booted, it must first be unlocked at boot time. 
    - Because the volume is encrypted, the BIOS can't access data on this volume for boot purposes. 
      - This is why FTE configurations will have a small unencrypted boot partition that contains elements like the kernel, bootloader and a NRD.
    - At boot time, these elements are loaded which then prompts the user to enter a pass phrase to unlock the disk and continue the boot process.
- FTE can also incorporate the TPM, utilizing the TPM encryption keys to protect the disk. And, it has platform integrity to prevent unlocking of the disk if the system configuration has changed. 

Random or Random numbers. 
- This is a very important concept in encryption. Because if your number selection process isn't truly random, then there can be some kind of pattern that an adversary could discover through close observation and analysis of encrypted messages over time. 
  - **Pseudorandom** 
    - Something that is not truly random. 
  - **Entropy Pool** 
    - A source of random data to help seed random number generators. 
  - There's also dedicated random number generators and pseudorandom number generators, that can be incorporated into a security appliance or server. 

# Module 2 Glossary  

- **Advanced Encryption Standard (AES):** The first and only public cipher that's approved for use with top secret information by the United States National Security Agency

- **Asymmetric encryption:** Systems where different keys are used to encrypt and decrypt

- **Authentication:** A crucial application for cryptographic hash functions

- **Block ciphers:** The cipher takes data in, places that into a bucket or block of data that's a fixed size, then encodes that entire block as one unit

- **CA (Certificate authority):** It's the entity that's responsible for storing, issuing, and signing certificates. It's a crucial component of the PKI system

- **Caesar cipher:** A substitution alphabet, where you replace characters in the alphabet with others usually by shifting or rotating the alphabet, a set of numbers or characters

- **CBC-MAC (Cipher block chaining message authentication codes):** A mechanism for building MACs using block ciphers

- **Central repository:** It is needed to securely store and index keys and a certificate management system of some sort makes managing access to storage certificates and issuance of certificates easier

- **Certificate fingerprints:** These are just hash digests of the whole certificate, and aren't actually fields in the certificate itself, but are computed by clients when validating or inspecting certificates

- **Certificate Revocation List (CRL):** A means to distribute a list of certificates that are no longer valid

- **Certificate Signature Algorithm:** This field indicates what public key algorithm is used for the public key and what hashing algorithm is used to sign the certificate

- **Certificate-based authentication:** It is the most secure option, but it requires more support and management overhead since every client must have a certificate

- **Certificate Signature Value:** The digital signature data itself

- **CMACs (Cipher-based Message Authentication Codes):** The process is similar to HMAC, but instead of using a hashing function to produce a digest, a symmetric cipher with a shared keys used to encrypt the message and the resulting output is used as the MAC

- **Code signing certificates:** It is used for signing executable programs and allows users of these signed applications to verify the signatures and ensure that the application was not tampered with

- **Cryptanalysis:** Looking for hidden messages or trying to decipher coded message

- **Cryptography:** The overarching discipline that covers the practice of coding and hiding messages from third parties

- **Cryptology:** The study of cryptography

- **Cryptosystem:** A collection of algorithms for key generation and encryption and decryption operations that comprise a cryptographic service 

- **Cryptographic hashing:** It is distinctly different from encryption because cryptographic hash functions should be one directional

- **Data binding and sealing:** It involves using the secret key to derive a unique key that's then used for encryption of data

- **Decryption:** The reverse process from encryption; taking the garbled output and transforming it back into the readable plain text

- **DES (Data Encryption Standard):** One of the earliest encryption standards 

- **Deterministic:** It means that the same input value should always return the same hash value

- **DH (Diffie-Hellman):** A popular key exchange algorithm, named for its co-inventors

- **DSA (Digital Signature Algorithm):** It is another example of an asymmetric encryption system, though its used for signing and verifying data

- **ECDH & ECDSA:** Elliptic curve variants of Diffie-Hellman and DSA, respectively

- **Eliptic curve cryptography (ECC):** A public key encryption system that uses the algebraic structure of elliptic curves over finite fields to generate secure keys

- **Encapsulating security payload:** It's a part of the IPsec suite of protocols, which encapsulates IP packets, providing confidentiality, integrity, and authentication of the packets

- **Encryption:** The act of taking a message (plaintext), and applying an operation to it (cipher), so that you receive a garbled, unreadable message as the output (ciphertext)

- **Encryption algorithm:** The underlying logic or process that's used to convert the plaintext into ciphertext

- **End-entity (leaf certificate):** A certificate that has no authority as a CA

- **Entropy pool:** A source of random data to help seed random number generators

- **FIPS (Federal Information Processing Standard):** The DES that was adopted as a federal standard for encrypting and securing government data

- **Forward secrecy:** This is a property of a cryptographic system so that even in the event that the private key is compromised, the session keys are still safe

- **Frequency analysis:** The practice of studying the frequency with which letters appear in ciphertext

- **Full disk encryption (FDE):** It is the practice of encrypting the entire drive in the system

- **Hash collisions:** Two different inputs mapping to the same output

- **Hashing (Hash function):** A type of function or operation that takes in an arbitrary data input and maps it to an output of a fixed size, called a hash or a digest

- **HMAC (Keyed-Hash Message Authentication Codes):** It uses a cryptographic hash function along with a secret key to generate a MAC

- **HTTPS:** Hypertext Transfer Protocol Secure is a secure version of HTTP that ensures the communication your web browser has with the website is secured through encryption

- **Intermediary (subordinate) CA:** It means that the entity that this certificate was issued to can now sign other certificates

- **IPsec (Internet Protocol security):** A VPN protocol that was designed in conjunction with IPv6

- **Issuer Name:** This field contains information about the authority that signed the certificate

- **Kerckhoff's principle:** A principle that states that a cryptosystem, or a collection of algorithms for key generation and encryption and decryption operations that comprise a cryptographic service should remain secure, even if everything about the system is known except for the key

- **Key:** A crucial component of a cipher, which introduces something unique into your cipher

- **Key length:** It defines the maximum potential strength of the system

- **Key signing parties:** Organized by people who are interested in establishing a web of trust, and participants perform the same verification and signing

- **Key size:** It is the total number of bits or data that comprises the encryption key

- **L2TP (Layer 2 Tunneling Protocol):** It is typically used to support VPNs

- **MACs (Message Authentication Codes):** A bit of information that allows authentication of a received message, ensuring that the message came from the alleged sender and not a third party masquerading as them

- **MD5:** A popular and widely used hash function designed in the early 1990s as a cryptographic hashing function

- **MIC (Message Integrity Check):** It is essentially a hash digest of the message in question

- **NIST:** National Institute of Standards and Technology 

- **Password salt:** Additional randomized data that's added into the hashing function to generate the hash that's unique to the password and salt combination

- **PGP (Pretty Good Privacy) encryption:** An encryption application that allows authentication of data along with privacy from third parties relying upon asymmetric encryption to achieve this

- **PKI system:** A system that defines the creation, storage and distribution of digital certificates

- **Pseudo-random:** Something that isn't truly random

- **Public key authentication:** A key pair is generated by the user who wants to authenticate

- **Public key signatures:** Digital signature generated by composing the message and combining it with the private key

- **RA (Registration Authority):** It is responsible for verifying the identities of any entities requesting certificates to be signed and stored with the CA

- **Rainbow table attacks:** To trade computational power for disk space by pre-computing the hashes and storing them in a table

- **Rainbow tables:** A pre-computed table of all possible password values and their corresponding hashes

- **Random numbers:** A very important concept in encryption because it avoids some kind of pattern that an adversary can discover through close observation and analysis of encrypted messages over time

- **RC4 (Rivest Cipher 4):** Asymmetric stream cipher that gained widespread adoption because of its simplicity and speed

- **Remote attestation:** The idea of a system authenticating its software and hardware configuration to a remote system

- **Root certificate authority:** They are self signed because they are the start of the chain of trust, so there's no higher authority that can sign on their behalf

- **RSA:** One of the first practical asymmetric cryptography systems to be developed, named for the initials of the three co-inventors: Ron Rivest, Adi Shamir and Leonard Adleman

- **Secure channel:** It is provided by IPsec, which provides confidentiality, integrity, and authentication of data being passed

- **Secure element:** It's a tamper resistant chip often embedded in the microprocessor or integrated into the mainboard of a mobile device

- **Secure Shell (SSH):** A secure network protocol that uses encryption to allow access to a network service over unsecured networks

- **Security through obscurity:** The principle that if no one knows what algorithm is being used or general security practices, then one is safe from attackers

- **Self-signed certificate:** This certificate has been signed by the same entity that issued the certificate

- **Serial number:** A unique identifier for their certificate assigned by the CA which allows the CA to manage and identify individual certificates

- **Session key:** The shared symmetric encryption key using TLS sessions to encrypt data being sent back and forth

- **SHA1:** It is part of the secure hash algorithm suite of functions, designed by the NSA and published in 1995

- **Shannon's maxim:** It states that the system should remain secure, even if your adversary knows exactly what kind of encryption systems you're employing, as long as your keys remain secure

- **SSL 3.0:** The latest revision of SSL that was deprecated in 2015

- **SSL/TLS Client Certificate:** Certificates that are bound to clients and are used to authenticate the client to the server, allowing access control to a SSL/TLS service

- **SSL/TLS Server Certificate:** A certificate that a web server presents to a client as part of the initial secure setup of an SSL, TLS connection

- **Steganography:** The practice of hiding information from observers, but not encoding it

- **Stream ciphers:** It takes a stream of input and encrypts the stream one character or one digit at a time, outputting one encrypted character or digit at a time

- **Subject:** This field contains identifying information about the entity the certificate was issued to

- **Subject Public Key Info:** These two subfields define the algorithm of the public key along with the public key itself

- **Substitution cipher:** An encryption mechanism that replaces parts of your plaintext with ciphertext

- **Symmetric key algorithm:** Encryption algorithms that use the same key to encrypt and decrypt messages

- **TLS 1.2:** The current recommended revision of SSL

- **TLS 1.2 with AES GCM:** A specific mode of operation for the AES block cipher that essentially turns it into a stream cipher

- **TLS Handshake:** A mechanism to initially establish a channel for an application to communicate with a service 

- **TPM (Trusted Platform Module):** This is a hardware device that's typically integrated into the hardware of a computer, that's a dedicated crypto processor

- **Transport mode:** One of the two modes of operations supported by IPsec. When used, only the payload of the IP packet is encrypted, leaving the IP headers untouched

- **Trusted execution environment (TEE):** It provides a full-blown isolated execution environment that runs alongside the main OS

- **Tunnel:** It is provided by L2TP, which permits the passing of unmodified packets from one network to another

- **Tunnel mode:** One of the two modes of operations supported by IPsec. When used, the entire IP packet, header, payload, and all, is encrypted and encapsulated inside a new IP packet with new headers

- **Username and password authentication:** Can be used in conjunction with certificate authentication, providing additional layers of security

- **Validity:** This field contains two subfields, Not Before and Not After, which define the dates when the certificate is valid for

- **Version:** What version of the X.509 standard certificate adheres to

- **VPN (Virtual Private Network):** A secure method of connecting a device to a private network over the internet

- **Web of trust:** It is where individuals instead of certificate authorities sign other individuals' public keys

- **X.509 standard:** It is what defines the format of digital certificates, as well as a certificate revocation list or CRL 