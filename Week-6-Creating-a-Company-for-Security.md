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
      - An example of the requirement to protect that the payment information isn't stored beyond the time it's required. 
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

## Data Destruction  

Data destruction is removing or destroying data stored on electronic devices  so that an operating system or application cannot read it. Data destruction is required when a company no longer needs a device, when there are unused or multiple copies of data, or you are required to destroy specific data. 
There are three categories of data destruction methods: recycling, physical destruction, and third-party destruction. 
- **Recycling** 
  - Recycling includes methods that allow for device reuse after data destruction. This option is recommended if you hope to reuse devices internally, sell surplus equipment, or your devices are on loan and are due to be returned. 
  - Standard Methods:
    - **Erasing/Wiping**
      - Cleans all data off a device's hard drive by overwriting it. 
        - This method is practical when you only have a few devices that need data destroyed, as it takes a long time. Note that it may take multiple passes to wipe highly sensitive data completely. 
    - **Low-level formatting**
      - Erases all data written on the hard drive by replacing it with zeros. 
    - **Standard Formatting** 
      - Erases the path to the data and not the data itself. Both PCs and Macs have internal tools that can do this: Disk Management for PC and Disk Utility for Macs. 
- **Physical Destruction** 
  - Physical destruction includes any method that physically destroys a device to make it difficult to retrieve data from it. You should only use physical destruction if you do not need to reuse the device. However, only completely destroying the device ensures the destruction of all data with physical methods.
    - Drilling holes directly into the device wipes data out on the sections where there are holes. However, individuals can recover data from the areas that are still intact.
    - Shredding includes the physical shredding of hard drives, memory cards, CDs, DVDs, and other electronic storage devices. Shredding reduces the potential for recovery. Shredding requires special equipment or outsourcing to another facility. 
    - Degaussing uses a high-powered magnet which destroys the data on the device. This method effectively destroys large data storage devices and renders the hard drive unusable. As electronic technology changes, this method may become obsolete
    - Incinerating destroys data by burning the device. Most companies do not have an incinerator on-site. Devices need to be transported to a facility for incineration. Due to this, devices can be lost or stolen in transit. 
- **Outsourcing**
  - Outsourcing means using a third-party specializing in data destruction to complete the physical or recycling process. This option appeals to companies that do not have the staff or knowledge to complete the destruction themselves. 
  - The certificate of destruction serves as a statement of completed destruction of data on electronics, hard drives, or other devices. The certificate includes the client’s contact information, date of service, vendor company name, manifest, signature, method of destruction, and legal statement. However, exercise caution as the certificate does not indicate a level of training, auditing, or any other verification that a vendor is knowledgeable about data destruction. 

# Users  
## User Habits  

You should never upload confidential information onto a third-party service that hasn't been evaluated by your company.
A long and complex password requirement is designed to protect against brute force attacks, either against authentication systems or if a hashed password database is stolen. 
- Granted, if you force a 20 character password on employees, they have a chance to write it down to not forget it and that would compromise security. This is why it's important to know your users, it may be the best option to have that long password, but if the users aren't aware and careful then it wouldn't matter. 
- Since direct brute-force attacks against authentication infrastructure should be easily detected and blocked by intrusion prevention systems, they can be considered pretty low-risk, but the theft of a password database would be a super serious breach 
There are a lot of layers and measures to avoid such a critical compromise. 
- The two attacks that complex passwords are primarily designed to protect against are fairly low-risk.
- We can even adjust the mandatory password rotation time period. Password reuse is another common user behavior. 
- The passwords in that database will find their way into password files used for cracking passwords and brute force attacks.
  - The chances of a bad actor being able to use the password are too high. That's why it's important to make sure employees use new and unique passwords and don't reuse them from other services. 
  - It's also important to have a password change system check against old passwords. This will prevent users from changing their password back to a previously used potentially compromised password.
A Greater risk in the workplace that users should be educated on is credential theft from phishing emails. 
- Phishing emails are pretty effective. They take advantage of people's inclination to open emails without looking at them too closely. 
- If an email that seems authentic actually leads to a fake login page, users can blindly enter their credentials into the fake site and disclose their credentials to an attacker 

## Third-Party Security  

When you contract services from a third party, you're trusting them to protect your data and any credentials involved. 
- If they have subpar security, you're undermining your security defenses by potentially opening a new avenue of attack.

You also need to manage the engagements in a controlled way. 
- This involves conducting a vendor risk review or security assessment. 
  - In typical vendor security assessments, you ask vendors to complete a questionnaire that covers different aspects of their security policies, procedures and defenses.
  - The questionnaire is designed to determine whether or not they've implemented good security designs in their organization.
    - While the questionnaire model is a quick way to assess a third party, it's not ideal.
    - It relies on the company answering honestly to work with you. 
      - Its best to verify by requesting for a third-party security assessment report. 
        - Some of the information on the questionnaire can be verified like third party security audit results and penetration testing reports.
    - Google made their questionnaire assessment for free. 

For software services or hardware vendors, you might also ask to test the software hardware. 
- That way you can evaluate it for potential security vulnerabilities or concerns before deciding to contract their services 
- In the case of third party software, you might be able to conduct some basic vulnerability assessments and tests to ensure the product has some reasonable security.

## Security Training  

Helping others keep security in mind will help decrease the security burdens you'll have as an IT support specialist.
Creating a culture that makes security a priority isn't easy. You have to reinforce and reward behaviors that boost the security of your organization.
- Think of the small things we do every day when we use our computers, just entering your password to log in or locking your screen when you walk away from your computer is helpful.
You also need to justify why these are good behaviors to adopt.
Making employees retake the training every once a year or so ensures that everyone is up to date on their training.
- This type of training should cover the most common attack types and how to avoid falling victim to them. This includes things like phishing emails and best practices around password use. 

# Incident Handling  
## Incident Reporting and Analysis  

