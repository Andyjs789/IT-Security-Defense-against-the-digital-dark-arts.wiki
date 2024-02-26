# Risk in the Work Place
## Security Goals  

If your company handles credit card payments, then you have to follow the PCI DSS (Payment Card Industry Data Security Standard depending on local laws). 
- **PCI DSS Objectives**
  - Build and maintain a secure network and systems. 
    - This includes the requirements to install and maintain a firewall configuration to protect cardholder data, and to not use vendor supplied defaults for system passwords and other security parameters. 
      - It provides more specific guidance around what a firewall configuration should control.
        - For example, a secure firewall configuration should restrict connections between untrusted networks and any systems in the cardholder data environment. 
  - Protect Card Holder Data
    - The first thing is to protect stored cardholder data
    - The second is to encrypt the transmission of cardholder data across open public networks. 
    - This is a broad objective; to protect sensitive data that's stored in systems within our control. 
    - The requirements give us specific guidelines on how to get this done. The specifics of these requirements help clarify some of the points, like what constitutes an open network. 
      - An example of the requirement to protect <
that the payment information isn't stored beyond the time it's required. 
        - Once the payment is authorized, authentication data shouldn't be needed anymore and it should be deleted. 
        - This highlights the fact that good security defenses aren't just technical in nature. They are also procedural and policy-based
  - Maintain a Vulnerability Management Program: means that any sensitive data should be directed to data access policies to make sure that customer data isn't misused. 
    - The first requirement is to protect all systems against malware and regularly update antivirus software or programs.
    - The second is to develop and maintain secure systems and applications. 
    - More detailed procedures: 
      - Anti-virus software installed and making sure the software is kept up-to-date. They also require that scans are run regularly and logs are maintained. There are also requirements for ensuring systems and software are protected against known vulnerabilities by applying security patches at least one month from the release of a security patch. 
  - Implement Strong Access Control Measures 
    - This objective has three requirements
      - Restrict Access to Cardholder data by business need to know
        - Means that any sensitive data should be directed to data access policies to make sure that customer data isn't misused. 
          - Part of this requirement is to enforce password authentication for system access and two-factor authentication for remote access.    
      - Identify and authenticate access to system components
      - Restrict physical access to cardholder data
        - This is a critical security aspect to keep in mind since we need to protect systems and data from both physical theft and virtual attacks.
  - Regularly Monitor and Test Network. 
    - The first requirement is to track and monitor all access to network resources and cardholder data. 
    - The second is to regularly test security systems and processes. 
    - This refers to things like setting up and configuring intrusion detection systems and conducting vulnerability scans of the network
    - Testing defenses is another important part of this. It ensures that the alerting systems are functional. 
  - Maintain an Information Security Policy
    - It only has one requirement to maintain a policy that addresses information security for all personnel.
      - This requirement addresses why we need to have well-established security policies. They help govern and regulate user behavior when it comes to information security aspects.
      - It's important to call out that this requirement mentions that the policies should be for all personnel. The responsibility of information security isn't only on the security teams. Every member of an organization is responsible for information security. 

## Measuring and Assessing Risk  

Security is all about determining risks or exposure, understanding the likelihood of attacks, and designing defenses around these risks to minimize the impact of an attack.

Security risk assessment starts with **Threat Modeling**.
- We identify likely threats to our systems, then we assign them priorities that correspond to severity and probability. 
  - We do this by brainstorming from the perspective of an outside attacker, putting ourselves in a hacker shoes. It helps to start by figuring out what high-value targets an attacker may want to go after. 
  - From there, you can start to look at possible attack vectors that could be used to gain access to high-value assets. 
  - High-value data usually includes account information like usernames and passwords 
    - Any kind of user data is considered high-value, especially if payment processing is involved. 

Part of risk management is to find out what vulnerabilities are on your system and network.
**Vulnerability Scanning** 
- A computer program designed to assess computers, computer systems, networks, or applications for weaknesses. 
  - They can be configured to perform scheduled automated scans of designated systems or networks to look for vulnerabilities, then they generate a report.
  - Nessus, OpenVAS, and Qualys are some tools. 
- What *Vulnerability Scanning* does: 
  - Vulnerability scanners are services that run on your system within your control that conduct periodic scans of configured networks. The service then conducts scans to find and discover hosts on the network.
  - Once hosts are found, either through a ping sweep or port scanning, more detailed scans are run against discovered hosts.
    - A port scan of either common ports or all possible valid ports is conducted against discovered hosts to determine what services are listening.
      - These services are then probed to try to discover more info about the type of service and what version is listening on the relevant port.
      - This information can then be checked against databases of known vulnerabilities. If a vulnerable version of a service is discovered, the scanner will add it to its report.
        - Once the scan is finished, the discovered vulnerabilities and hosts are compiled in a report. That way an analyst can quickly and easily see where the problem areas are on the network. 
      - Found vulnerabilities are prioritized according to severity and other categorization.
        - Severity takes into account a number of things like how likely the vulnerability is to be exploited. It also considers the type of access the vulnerability would provide to an attacker and whether or not it can be exploited remotely or not. 
      - Vulnerabilities and the report will have links too detailed and disclose information about the vulnerability. 
  - Vulnerability scanners will detect lots of things ranging from misconfigured services that represent potential risks, to detecting the presence of backdoors in systems.
  - Vulnerability scanning can only detect known and disclosed vulnerabilities and insecure configurations. That's why it's important for you to have an automated vulnerability scan conducted regularly. 
    - The data base also needs to be up-to-date so that the new vulnerabilities can be detected quickly. 

**Penetration Tests** 
- The practice of attempting to break into a system or network to verify the system in place. 
  - It's intended to make you think like an attacker and use the same tools and techniques they would use. This way you can test your systems to make sure they protect you like they're supposed to. 

## Privacy Policy  

**Privacy Policies** 
- Oversee the access and use of sensitive data. They also define what appropriate and authorized use is, and what provisions or restrictions are in place when it comes to how the data is used. 

Having defined and well established privacy policies is good, but we need a way to enforce it.
- Periodic audits on cases where sensitive data was accessed is a good start.
  - Auditing data access logs can help ensure that sensitive data is being accessed by those who are authorized to it and using it for the right reasons. 
- It's good practice to apply the principle of least privilege. 
  - By not allowing access to this kind of sensitive information by default and if they want access, what they want it for. 
- We can also correlate requests with usage. Any access that doesn't have a corresponding request should be flagged as a high priority potential breach that needs to be investigated as soon as possible.

Policies will range from sensitive data handling to public communications.
- Data handling policies should cover the details of how different data is classified.
  - What makes some data sensitive as opposed to non-sensitive? What's considered confidential data?
  - Once different data classes are defined, guidelines should be created around how to handle these different types of data. 
    - If something is considered sensitive or confidential, you'd probably have stipulations that this data shouldn't be stored on media that's easily lost or stolen, like USB sticks or portable hard drives. 

