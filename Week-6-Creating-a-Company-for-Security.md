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

The very first step of handling an incident is to detect it in the first place. 
- It's the hope that intrusion detection systems caught the incident. 

The next step is to analyze it and determine the effects and scope of damage. 
- Was it a data leak or information disclosure? If so, what information got out? How bad is it, where systems compromised? What systems and what level of access did they manage to get? Is it a malware infection? What systems were infected? 
  - Some attacks are really obvious with very clear signs of an intrusion, like a defaced web page or unusual processes consuming all resources in the system. 
  - Others may be way more subtle and almost impossible to detect. Like a small change to a single system configuration file. 
    - This is why having good monitoring in place is so important along with understanding your baseline.
      - Once you figure out what normal traffic looks like on your network and what services you expect to see, outliers will be easier to detect.
        - This is important because every false lead that the incident response team has to investigate means time and resources wasted. This has the potential to allow real intrusions to go undetected and uninvestigated longer.
- During detection and scoping correlating data from different systems can reveal a much bigger picture of what's happened. It might show how an intruder gained access.
  - EX: You could see a connection event logged by the firewall from a suspicious IP address. Searching for other events related to this IP address may reveal login attempts in the authentication logs for a system. 
    - This would provide insight into where the attacker is coming from and what they attempted to do on the network.
    - The authentication logs would also indicate whether or not they were able to successfully log into an account.

The next step is to contain the breach to prevent further damage.
- For system compromises and malware infection, this is a time sensitive step. 
  - You don't want the malware or attacker to use one compromised machine to pivot to other machines inside your network.
- Containment strategies will vary depending on the nature of the incident.
  - If an account was compromised, change the password immediately. If the owner is unable to change the password right away, then lock the account, also revoke any long live authentication tokens.
  - If it's a malware infection, can our anti malware software quarantine or remove the infection.
    - If not, the infected machine needs to be removed from the network as soon as possible to prevent lateral movement around the network
      - To do this, you can adjust network based firewall rules to effectively quarantine the machine. You can also move the machine to a separate V Land used for security quarantining purposes. 
        - This would be a V-land with strict restrictions and filtering applied to prevent further infection of other systems and networks.
- Attackers will usually try to cover their tracks by modifying logs and deleting files, especially when they suspect they've been caught. They'll take measures to make sure they keep their access to compromised systems. 
  - This could involve installing a backdoor or some kind of remote access malware.
  - Another step to watch out for is creating a new user account that they can use to authenticate with in the future. 
    - With effective logging, configurations and systems in place. These activities would show up in audit logs. So this type of access should be detected during an incident investigation. 

Another part of incident analysis is determining severity, impact and recovery ability of the incident.
- Severity includes factors like what and how many systems were compromised and how the breach affects business functions.
  - The impact of an incident is also an important issue to consider.
    - If the organization only had one web server and it was compromised, it might be considered a much higher severity breach than if one server was compromised in an organization where they had hundreds of servers. 
- **Data Exfiltration**
  - The unauthorized transfer of data from a computer. 

Hackers may try to steal data for a number of reasons. 
- They may want to steal account information to provide access later. 
- They may target business data to publish online to cause financial loss or damage to the organization's reputation. 
- The attacker may just want to cause damage and destruction which might involve the leading or corrupting data.

**Recoverability** 
- How complicated and time-consuming the recovery effort will be.  

## Incident Response Reading  

**Incident Response** 
- When you’ve had a data breach, you may need forensic analysis to analyze the attack. This analysis usually involves extensive evidence gathering. 

**Regulated Data** 
- Many types of data are subject to government regulations that require you to take extra care when handling it. 
  - **Protected Health Information**
    - This information is regulated by the Health Insurance Portability and Accountability Act (HIPAA). It is personally identifiable health information that relates to:
      - Past, present, or future physical or mental health or condition of an individual

      - Administration of health care to the individual by a covered provider (for example, a hospital or doctor)

      - Past, present, or future payment for the provision of health care to the individual 
  - **Credit card or Payment Card Industry (PCI) Information** 
    - This is information related to credit, debit, or other payment cards. PCI data is governed by the Payment Card Industry Data Security Standard (PCI DSS), a global information security standard designed to prevent fraud through increased control of credit card data. 
  - **Personally Identifiable Information (PII)** 
    - PII is a category of sensitive information associated with a person. Examples include addresses, Social Security Numbers, or similar personal ID numbers. 
  - **Federal Information Security Management Act (FISMA) Compliance** 
    - FISMA requires federal agencies and those providing services on their behalf to develop, document, and implement specific IT security programs and to store data on U.S. soil. 
      - For example, organizations like NASA, the National Institutes of Health, the Department of Veteran Affairs—and any contractors processing or storing data for them—need to comply with FISMA. 
  - **Export Administration Regulation (EAR) Compliance** 
    - EAR is a set of U.S. government regulations administered by the U.S. Department of Commerce’s Bureau of Industry and Security (BIS). These regulations govern the export and re-export of commercial and dual-use goods, software, and technology.
      - Dual-use goods are items that can be used both for civilian and military applications. 

**Digital Rights Management (DRM)** 
- Digital Rights Management (DRM) technologies can help ensure data regulations compliance. DRM technology comes in the form of either software or hardware solutions. 
  - Both options allow content creators to prevent deliberate piracy and unauthorized usage. 
- DRM often involves using codes that prohibit content copying or limit the number of devices that can access a product. Content creators can also use DRM applications to restrict what users can do with their material. They can encrypt digital media so only someone with the decryption key can access it. This gives content creators and copyright holders a way to:
  - Restrict users from editing, saving, sharing, printing, or taking screenshots of content or products
  - Set expiration dates on media to prevent access beyond that date or limit the number of times users can access the media
  - Limit access to specific devices, Internet Protocol (IP) addresses, or location, such as limiting content to people in a specific country.  
- Organizations can use these DRM capabilities to protect sensitive data. DRM enables organizations to track who has viewed files, control access, and manage how people use the files. It also prevents files from being altered, duplicated, saved, or printed. DRM can help organizations comply with data protection regulations 
**End User License Agreement (EULA)** 
- End User Licensing Agreements (EULAs) are similar to DRM in specifying certain rights and restrictions that apply to the software. You often encounter EULA statements when installing a software package, accessing a website, sharing a file, or downloading content. 
- A EULA is usually considered a legally binding agreement between the owner of a product (e.g., a software publisher) and the product's end-user. The EULA specifies the rights and restrictions that apply to the software, and it’s usually presented to users during installation or setup of the software. You can’t complete an installation (or access, share, or download data) until you agree to the terms written in the EULA statement. 

Unlike DRM restrictions, EULAs are only valid if you agree to it (i.e., you check a box or click the ‘I Agree’ button). DRM restrictions don’t require your agreement—or rely on you to keep that agreement. DRMs are built into the product they protect, making it easier for content creators to ensure users do not violate restrictions.

**Chain of Custody** 
- “Chain of custody” refers to a process that tracks evidence movement through its collection, safeguarding, and analysis lifecycle. Maintaining the chain of custody makes it difficult for someone to argue that the evidence was tampered with or mishandled. 
- Your chain of custody documentation should answer the following questions. Documentation for these questions must be maintained and filed in a secure location for current and future reference.
  - Who collected the evidence? Evidence can include the afflicted or used devices, media, and associated peripherals.

  - How was the evidence collected, and where was it located?

  - Who seized and possessed the evidence?

  - How was the evidence stored and protected in storage? The procedures involved in storing and protecting evidence are called evidence-custodian procedures. 

  - Who took the evidence out of storage and why? Ongoing documentation of the names of individuals who check out evidence and why must be kept. 

When a data breach occurs, forensic analysis usually involves taking an image of the disk. This makes a virtual copy of the hard drive. The copy lets an investigator analyze the disk’s contents without modifying or altering the original files. An alteration compromises the integrity of the evidence. This kind of compromised integrity is what you want to avoid when performing forensic investigations. 

## Incident Response and Recovery  

Take care when removing malware from systems, because some malware is designed to be very persistent, which means it's resistant to being removed.
But before we can start the recovery, we have to contain the incident. This might involve shutting down affected systems to prevent further damage or spread of an infection. 
- The containment strategy varies depending on the nature of the affected system.
  - Let's say a critical piece of networking infrastructure was compromised. A quick shutdown may not work since it would impact other business operations. 
  - Removing networking access might trigger fail safes and attack software or malware.  
  - Let's say a piece of malware is designed to periodically check into a command and control server. Severing network communications with the infected host might cause the malware to trigger a self-destruct function in an attempt to destroy evidence. 
- Forensic analysis may need to be done to analyze the attack. 
  - Affected machines might be investigated very closely to determine exactly what the attacker did. This is usually done by taking an image of the disk, essentially making a virtual copy of the hard drive.  
  - This lets the investigator analyze the contents of the disk without the risk of modifying or altering the original files.
  - Forensic evidence is super useful for providing details of the attack to the security community. 
    - It allows other security teams to be aware of new threats and lets them better defend themselves.
    - Because an incident can have legal implications for the company, a lawyer should be available to consult and advise on the legal aspects of the investigation. It's crucial in order to avoid complications or issues of liability.
  
We'll need to use information from the analysis to prevent any further intrusions or infections
- First, we determine the entry point to figure out how the attacker got in or what vulnerability the malware exploited.
  - This needs to be done at the same time as the cleanup. If you remove the malware infection without also addressing the underlying vulnerability, systems could become re-infected right after you clean them up. 
- Postmortems can be a great way to document incidents.
- If a critical system has been compromised, remediation can be complicated because of downtime during remediation and recovery,
  - The logs have to be audited to determine exactly what the attacker did while they had access to the system. 

When all traces of the attack have been removed and discovered and the known vulnerabilities have been closed, you can move on to the last step.
That's when systems need to be thoroughly tested to make sure proper functionality has been restored.
- This is to watch for any additional signs of an intrusion in case something was missed during the cleanup. 
- It's also possible that the attacker will attempt to attack the same target again and there's a very high chance that they use the same or similar attack methodology on other targets in your network. 

Update firewall rules and ACLs if an exposure was discovered in the course of the investigation. 
Create new definitions and rules for intrusion detection systems that can watch for the signs of the same attack again.
Stay vigilant and prepared to protect your system from attacks.

## Mobile Security and Privacy 

Mobile devices travel with us and they aren't protected by the same level of physical security as a server in a data center.
- One of the most basic protections you can enable on a smartphone or tablet is a **Screen Lock**
  - You might enter a pin or password, you might draw a pattern on screen or you might use biometric data like a fingerprint or even your face to unlock the device.
- What if someone steals the device and reboots it or takes it apart to get the storage directly? 
  - To help protect against this, enable storage encryption on your mobile devices.
- What about protecting the data on your device from an app that's installed on your device? 
  - End users should be able to control which apps on their mobile device have access to what data.
  - Mobile operating systems have defined permissions that control which app has access to which systems or data.
    - Each OS has a list of permissions and the app requests access to the specific permissions that it needs.
      - Mobile apps will request permission either when they are first installed or when they first try to use the permission.
      - At times an end user might deny an app access to a permission that it needs, making that app unable to function properly.

## BYOD 

**Bring Your Own Device (BYOD)**

Organizations can reduce IT costs by limiting the number of company-owned mobile devices issued to employees. Instead, businesses are passing on the costs of mobile devices and cellular services to employees by allowing employees to bring their own devices for business use. 

**BYOD Threats** 

  - **Loss or theft** could result in an organization’s data being stolen or the lost device being used to gain unauthorized access to a company’s network.

  - **Data loss**, including:

    - **Data leakage** losses can happen when a computing device is lost or compromised; when an employee accidentally saves or sends confidential information to the wrong destination; when a disgruntled employee exposes data maliciously; or when viruses, malware, phishing attacks, etc. penetrate organizations’ networks.   

    - **Data portability** losses can occur when former employees take company data with them on their BYOD when they resign or are fired by the organization. 

  - **Security vulnerabilities** are any type of weakness in the security of a device or network that provides access for a threat to penetrate the system.

  - **Meddler in the middle attacks (MITM)** occur when an attacker monitors the data transfers between two sources with the intent to copy and/or interfere with that information. One of the most common opportunities for an MITM attack arises  when a mobile device accesses important information through a public Wi-Fi connection, such as at a hotel or restaurant. 

  - **Malware** is malicious software that can be used to steal, modify, or delete data. It can also be used to gain unauthorized access to a device or network.

  - **Jailbreaking** happens when a manufacturer’s protective restrictions are removed on a mobile device. Without these restrictions, a device becomes vulnerable to the risk of the user unknowingly installing malicious software.

**Solutions** 

  - **Develop a bring your own device (BYOD) policy:** IT departments and organizations can create written policies that detail the minimum technology requirements for permitted BYODs, provide instructions for employees on how to properly secure their devices, and list the rules for safe data access and storage. 

  - **Use Mobile Device Management (MDM) software:** MDM software can be used to enforce BYOD policy requirements for mobile devices to help secure company data and networks. IT departments can use MDM software to: 

     - Automatically install apps and updates, including antivirus and anti-malware software

     - Configure secure connections to an organization’s wireless networks 

     - Encrypt storage on devices

     - Require a lock screen and password

     - Remote wipe a mobile device that is lost or stolen

     - Block the execution of certain apps

     - Meet compliance standards

     - Prevent data being shared or stored in unauthorized locations

     - Manage devices remotely

  - **Use an Enterprise Mobile Management (EMM) system:** MDM policies are specific to mobile operating systems. In order to distribute MDM policies across Android, iOS, and other mobile operating systems, the BYODs can be enrolled through an Enterprise Mobility Management (EMM) system.

  - **Require the use of multi-factor authentication (MFA):** Users can be authenticated by presenting more than one method of identification. Some common identification factors include:

     - **Something you know:** a password or pin number

     - **Something you have:** a physical token, like an ATM or bank card, USB device, key fob, or OTP (one-time password)

     - **Something you are:** biometric data, like a fingerprint, voice signature, facial recognition, or retina scan 

     - **Somewhere you are:** location-dependent access, like a Global Positioning System (GPS) location

     - **Something you do:** gestures, like swipe patterns; Turing tests, like CAPTCHA; or normal patterns of behavior, like regular login and logout times 

  - **Set an acceptable use policy (AUP):** Organizations could create policies that set a code of conduct for use of the companies’ data, systems, network, and other resources. 

  - **Use non-disclosure agreements (NDA):** Organizations can create legally binding contracts with employees to assert the confidentiality and security policies for the companies’ data and intellectual property. 

  - **Restrict data access:** IT departments should protect company data by limiting access to only those employees who need access to perform their jobs.  

  - **Educate staff about data security:** Organizations can provide training manuals and seminars to inform employees about network security risks and to instruct on how to secure their BYODs.

  - **Back up device data:** IT departments need to create backup policies for all important data. This should include a schedule for frequency of backups, storage space for the back-up copies, how long back-ups should be stored, and disaster recovery plans. 

  - **Data leakage prevention (DLP):** IT departments can implement DLP software solutions to help manage and protect confidential information. 
 
# Module 6 Glossary  

- **Data exfiltration:**
  - The unauthorized transfer of data from a computer. It's also a very important concern when a security incident happens

- **Data handling policies:**
  -  Should cover the details of how different data is classified

- **Entry point:**
  -  The act to determine the entry point to figure out how the attacker got in, or what vulnerability the malware exploited

- **High value data:**
  -  Usually includes account information, like usernames and passwords. Typically, any kind of user data is considered high value, especially if payment processing is involved

- **Impact:**
  -  The impact of an incident is also an important issue to consider

- **PCI DSS:**
  -  Payment Card Industry Data Security Standard

- **Penetration testing:**
  -  The practice of attempting to break into a system or network to verify the systems in place

- **Principle of least privilege:**
  -  Helps to ensure that sensitive data is only accessed by people who are authorized to access it

- **Privacy policies:**
  -  Oversees the access and use of sensitive data

- **Recoverability:**
  -  How complicated and time-consuming the recovery effort will be

- **Screen lock:**
  -  A security feature that helps prevent unwanted access by creating an action you have to do to gain entry

- **Security:**
  -  It's all about determining risks or exposure understanding the likelihood of attacks; and designing defenses around these risks to minimize the impact of an attack

- **Severity:**
  -  Includes factors like what and how many systems were compromised and how the breach affects business functions

- **Threats & password policies:**
  -  Protects Data & IP, Data Protection, Infrastructure Defense, Identity Management, and users

- **Vendor risk review:**
  -  Questionnaire that covers different aspects of their security policies procedures and defenses

- **Vulnerability scanner:**
  -  Detect lots of things, ranging from misconfigured services that represent potential risks, to detecting the presence of back doors and systems