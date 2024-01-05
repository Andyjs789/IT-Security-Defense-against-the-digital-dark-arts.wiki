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
