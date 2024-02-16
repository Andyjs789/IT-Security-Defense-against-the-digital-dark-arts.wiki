# System Hardening  
## Disabling Unnecessary Components  

Two Important Terms about security risks: 
- **Attack Vector**
  - The method or mechanism by which an attacker or malware gains access to a network or system. 
    - Some attack vectors are email attachments, network protocols or services, network interfaces and user input.
- **Attack Surfaces** 
  - The sum of all the different attack vectors in a given system. 
    - Think of this as the combination of all possible ways an attacker could interact with our system regardless of known vulnerabilities. 
      - It's not possible to know of all vulnerabilities in the system; make sure to think of all avenues that an outside actor could interact with our systems as a potential attack surface.

Main factor is to keep the attack surface as small as possible. 
- There are lots of approaches you can use as an IT support specialist to reduce attack surfaces, all of them boiled down to simplifying systems and services. 
  - The less complex something is, the less likely there will be undetected flaws. 
    - Make sure to disable any extra services or protocols, if they're not totally necessary. They are just extra avenues for an attacker to get through. 

Another way to keep things simple is to reduce your software deployments.
-  Instead of having five different software solutions to accomplish five separate tasks, replace them with one unified solution. 
  - That one solution should require less complex code which reduces the number of potential vulnerabilities. 
- You're not only reducing the number of ways an attacker can get in, but you're also minimizing the amount of code that's active. 

Lots of consumer operating systems ship a bunch of default services and software enabled right out of the box, that you probably won't be using in an enterprise network or environment. 

## Host-Based Firewall  

**Host-Based Firewall** 
- They protect individual hosts from being compromised when they're used in untrusted, and potentially malicious environments. 
- Our network-based firewall has a duty to protect our internal network by filtering traffic in and out of it. 
  - While the host-based firewall on each individual host, protects that one machine. 
- A host-based firewall plays a big part in reducing what's accessible to an outside attacker.
  - It provides flexibility while only permitting connections to selective services on a given host from specific networks or IP ranges.
    - This ability to restrict connections from certain origins, is usually used to implement a highly secure host to network.
    - From there, access to critical or sensitive systems or infrastructure is permitted. 
  - **Bastion Host**
    - A bastion host is a server used to manage access to an internal or private network from an external network - sometimes called a jump box or jump server. Because bastion hosts often sit on the Internet, they typically run a minimum amount of services in order to reduce their attack surface. 
    - They can also be used as a gateway or access portal into more sensitive services like core authentication servers or domain controllers. 
    - Applications that are allowed to be installed and run on these hosts, would also be restricted to those that are strictly necessary since these machines have one specific purpose.
- There's an important thing for you to consider when it comes to host-based firewalls, especially for clients systems like laptops.
  - If the users of the system have administrative rights than they have the ability to change firewall rules and configurations.

## Logging and Auditing  

- Authentication server would log every authentication attempt whether it's successful or not.
- A firewall would log traffic that matches rules with details like source and destination addresses and ports being used.

**Security Information and Event Management Systems (SIEMS)** 
- A centralized log server
- A SIEM system gets logs from a bunch of other systems. It consolidates the logs from all different places and places it in one centralized location. 
  - **Normalization** 
    - This is the process of taking log data in different formats and converting it into a standardized format that's consistent with a defined log structure. 
- There are lots of important fields to capture and log entries like timestamp, the event or error code, the service or application being logged. The user or system account associated with the event and the devices involved in the event. 
  - **Timestamps:** 
    -  Important to understand when an event occurred. 
  - **Source and Destination Addresses** 
    - Will tell us who was talking to whom
  - **Application Logs**
    - Can get useful information from the logged in user associated with the vent and from what client they used. 
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/57bc0802-c8f9-400d-821b-e5b18d360b8e)  

- **Security Benefits** 
  - Logs are usually targeted by attackers after a breach so that they can cover their tracks.
    - By having critical systems send logs to remote logging server that's locked down, the details of a breach should still be logged. A forensics team will be able to reconstruct the events that led to the compromise.
  - Once logs are centralized and standardized you can write automated alerting based on rules.
    - Maybe you'll want to define an alert rule for repeated unsuccessful attempts to authenticate to a critical authentication server. Lots of SIEM solutions also offer handy dashboards to help analysts visualize this data. 
  - Now it doesn't matter if you're using a SIEM solution or writing your own. It can be useful to break down things like commonly used protocols in the network. Quickly see the top talkers in the network and view reported errors over time to reveal patterns.
  - Your log storage needs will vary based on the amount of systems being logged, the amount of detail logs and the rate at which logs are created; how long you want or need to keep logs around will also really influence the storage requirements for a log server. 
    - Some examples of logging servers and SIEM solutions are the open source, rsyslog, Splunk Enterprise Security, IBM Security Qradar and RSA Security Analytics.

## Windows Defender Guide  

**Microsoft Defender Services** 

Defender provides enterprise-wide security through an integrated suite of tools. It offers tools to prevent attacks, detect threats, investigate security breaches, and coordinate effective response strategies. The Defender portal also offers an action center for monitoring incidents and alerts, as well as for threat hunting and analytics. 
- **Defender for Endpoint:** 
  - Protects network endpoints including servers, workstations, mobile devices, and IoT devices. Provides preventative safeguards, breach detections, automated analyses, and threat response services. 
- **Defender Vulnerability Management:** 
  - Protects assets including, hardware, software, licenses, networks, and data. Provides asset inventory, vulnerability discovery, configuration assessment, risk-based prioritization, and remediation tools.
- **Defender for Office 365:** 
  - Protects Microsoft 365 (formerly Office 365), including Exchange, Outlook, files, and attachments. Guards against malicious threats entering from email messages, links (URLs), and collaboration tools.
- **Defender for Identity:** 
  - Protects user identities and credentials. Detects, identifies, and investigates advanced threats, compromised identities, and malicious actions performed using stolen user identities or by internal threats. 
- **Azure Active Directory Identity Protection:** 
  - Protects cloud-based identities in Azure by automating detection and resolutions for identity risks.
- **Defender for Cloud Apps:** 
  - Protects cloud applications by providing deep visibility searches, robust data controls, and advanced threat protection. 

**Using Microsoft Defender** 

- **Identities:** 
  - Monitor user identities for suspicious or risky behaviors. 
- **Data:** 
  - Track user activity that is risky to data security.
- **Devices:** 
  - See alerts, breach activity, and other threats on devices connected to the organization’s network.
- **Apps:**
  - Observe how cloud apps are being used in your organization.
- **Incidents:** 
  - Review attacks through compiled comprehensive incident data.
- **Alerts:** 
  - View alerts compiled from across the Microsoft 365 suite.
- **Advanced hunting:** 
  - Scan for suspicious files, malware, and risky activities.
- **Threat Analytics:** 
  - View information about current cybersecurity threats.
- **Secure score:**   
  - Get a calculated score for your security configuration and recommendations on how to improve your score.
- **Learning hub:** 
  - Easily access Microsoft 365 security tutorials and other learning materials.
- **Reports:** 
  - Obtain information to help you better protect your organization. 

**Microsoft Defender in Action** 

- **phishing attempt enters through email:**    
  - An employee in an organization receives an email from a business that appears to be legitimate, like a bank. The email might claim that there is a problem with the employee’s account and that they must click on a given link to resolve the problem. However, the phishing email actually contains a link to a malicious website that a cybercriminal disguised to look like a real bank. If the employee clicks on the link to view the website, the site requests that the user enter their account credentials or other sensitive information. This information is then transmitted to the cybercriminal. 
  - **Microsoft Defender for Office 365:**    
    - Detects the emailed phishing scam by monitoring Exchange and Outlook. Both the employee and the IT Support team are alerted about this attempted phishing attack.
- **Malware enters through social media:**    
  - An employee clicks on an enticing link posted on their favorite social media app. The link triggers an automatic download of a malware file to the employee’s laptop.
  - **Microsoft Defender for Endpoint:**   
    - Monitors the employee’s laptop for suspicious malware signatures. Upon detecting the malware, Defender for Endpoint alerts the employee and the organization’s IT Support team about the malware and discloses its endpoint location.
- **A cybercriminal intercepts an employee’s work login credentials:**    
  - An employee accesses their work account using their laptop and an open Wi-Fi access point in a busy coffee shop. A cybercriminal is in the same coffee shop to intercept and collect unprotected information flowing through the open Wi-Fi access point. The cybercriminal obtains the employee’s user account credentials and uses them to hijack the employee’s work account. The cybercriminal then begins a malicious attack on the employer’s network.  
  - **Microsoft Defender for Identity**    
    - Can detect the sudden change in activity on the employee’s user account. Defender for Identity alerts the employee and the IT Support team about the compromised user identity.
- **A virus enters a cloud drive through a file upload:**    
  - An employee unknowingly uploads an file that is infected with a virus to their work cloud storage drive. When the employee opens the file from the cloud drive, the virus is activated and begins changing the security settings on the other files in the employees cloud drive. 
  - **Microsoft Defender for Cloud Apps**    
    - Detects the unusual pattern of activity and alerts the employee and IT Support team of the suspicious activity in the cloud account. 

**User Account Control (UAC)** 
- User Account Control (UAC) allows IT administrators to create standard user accounts with limited access rights and privileges for end users.
  - This configuration can prevent users from installing unauthorized programs, changing system settings, tampering with firewalls, and more. 
- In order to perform these types of tasks, administrator credentials must be provided. 
  - For less restrictive controls, UAC provides the option to grant end users local administrative privileges for approved activities that require administrative privileges. 
- For more restrictive controls, UAC can require global administrator credentials be entered for each and every administrative change the user attempts to make.

## Antimalware Protection  

Lots of unprotected systems would be compromised in a matter of minutes if directly connected to the Internet without any safeguards or protections in place.

Antivirus software is signature-based.
- This means that it has a database of signatures that identify known malware like the unique file hash of a malicious binary or the file associated with an infection. 
- Or it could be the network traffic characteristics that malware uses to communicate with a command and control server. 
- Antivirus software will monitor and analyze things like new files being created or being modified on the system in order to watch for any behavior that matches a known malware signature.
- Some signatures might only be able to detect the malware after the infection has occurred. In that case, it may attempt to quarantine the infected files. If that's not possible, it'll just log and alert the detection event at a high level. 
- Two issues with antivirus software: 
  - They depend on antivirus signatures distributed by the antivirus software vendor.
  - They depend on the antivirus vendor discovering new malware and writing new signatures for newly discovered threats. 
    - Until they write new signatures, your information is at risk from new emerging malware. 
- Antivirus is designed to protect the system, but they are an additional attack surface as well. 
  - It takes arbitrary and potentially malicious binaries as input and performs various operations on them. Because of this, there are a lot of complex code where very serious bugs could exist. 
How to protect yourself from the future?
- **Binary Whitelisting** 
  - Operates off a white list. 
  - It's a list of known good and trusted software and only things that are on the list are permitted to run. 
    - Therefore, you only run what you have already permitted to be safe and nothing else. 
  - This only applies to executable binaries, not arbitrary files like PDF documents or Text files. 

## Disk Encryption  

**Full-Disk Encryption (FDE)**  
- Works by automatically converting data on a hard drive into a form that cannot be understood by anyone who doesn't have the key to "undo" the conversation. 
- Systems with their entire hard drive's encrypted are resilient against data theft. They'll prevent an attacker from stealing potentially confidential information from a hard drive that's been stolen or lost. 
  - Without also knowing the encryption password or having access to the encryption key the data on the hard drive is meaningless and useless.
    - This is a very important security mechanism to deploy for more mobile devices like laptops, cell phones and tablets. But it's also recommended for desktops and servers to since disk encryption not only provides confidentiality but also integrity. 
      - This means that an attacker with physical access to a system can't replace system files with malicious ones or install malware. Having the disk fully encrypted protects from data theft and unauthorized tampering even if an attacker has physical access to the disk.
![image](https://github.com/Andyjs789/IT-Security-Defense-against-the-digital-dark-arts/assets/123623728/567c9d54-dc98-43f1-bc65-98111a8afffc)  

In order for the system to boot up if it has an FDE, there are critical files that must be available before the primary disk can be unlocked. Because of this all FDE setups have an unencrypted partition on the disk which holds these critical boot files. 
- Examples: Kernel and Bootloader 
  - These files are vulnerable but to access them would take a lot of time and resources. 
    - To protect against this attack there is Secure booting protocol 
      - **Secure Boot** 
        - Uses public key cryptography to secure these encrypted elements of the boot process. It does this by integrated code signing and verification of the boot files. 
        - Secure boot is configured with **Platform Key** 
          - The public key corresponding to the private key used to sign the boot files. This platform key is written to firmware and is used at boot time to verify the signature of the boot files. 
        - This way a secure boot protects against physical tampering with the unencrypted boot partition. 
        - There are first party full disk encryption solutions from *Microsoft and Apple*
          - Bit Locker and FileVault Two
        - *Linux* 
          - DM Crypt Package 

Full disk encryption schemes rely on a secret key for actual encryption and decryption operations. 
- They password protect access to this key and in some cases the actual encryption key is used to derive a user key which is then used to encrypt the master key. 
  - If the encryption key needs to be changed, the user key can be swapped out without requiring a full decryption and re-encryption of the data being protected.
- Password protecting the key works by requiring the user entry pass phrase to unlock the encryption key. 
  - When you implement a full disk encryption solution at scale, it's super important to think about how to handle cases where passwords are forgotten.  
  - If the pass phrase is forgotten then it becomes unrecoverable. 
    - This is why lots of enterprise disk encryption solutions have a key escrow functionality.
      - **Key Escrow Functionality** 
        - Allows the encryption key to be securely stored for later retrieval by an authorized party. 
          - Usually a separate key or pass phrase 

**File-Based Encryption or Home Directory Encryption**
- Where ONLY SOME files or folders are encrypted and not the entire disk. While file based encryption is a little more convenient, it's less protected against physical attacks.- Only guarantees confidentiality and integrity of files protected by encryption. 
- When the whole disk isn't encrypted, it's possible to remotely reboot a machine without being locked out.
- If you reboot a full disk encrypted machine, the disk unlock password must be entered before the machine finishes booting and is reachable over the network again. 

# Application Hardening  
## Software Patch Management  

Solutions like Microsoft SCCM or Puppet labs, Puppet and factor tools allow administrators to get an overview of what software is installed across their fleet of managed systems. 

Patching isn't just necessary for software, but also operating systems and firmware that run on infrastructure devices. Every device has code running on it that might have software bugs that could lead to security vulnerabilities from routers, switches, phones, even printers.

## Browser Hardening  

**Identifying trusted vs untrusted sources** 
- Lots of cybercriminals monitor SEO search terms for popular software downloads. They'll use any trickery; stolen logos, fake ads, even designing pages where you get infected upon visiting. 
  - **Ways to defend:** 
    - **Use antivirus and anti-malware software and browser extensions.**
      - Run antivirus and anti-malware scans regularly and scan downloaded files. Ensure antivirus and anti-malware browser extensions are enabled when surfing the web.  
    - **Check for SSL certificates.**
      - See the “Secure connections and sites” section below. 
    - **Ensure the URL displayed in the address bar shows the correct domain name.**
      - For example, Google websites use the Google.com domain name.
    - **Search for negative reviews of the website from trusted sources.**
      - Be wary of websites that have few to no reviews. They may not have been active long enough to build a bad reputation. Cybercriminals will create new websites when they get too many negative reviews on their older sites. 
    - **Don’t automatically trust website links provided by people or organizations you trust.**
      - They may not be aware that they are passing along links to malicious websites and files. 
    - **Use hashing algorithms for downloaded files.** 
      - Compare the developer-provided hash value of the original file to the hash value of the downloaded copy to ensure the two values match.

**Secure Connections and Sites** 
Secure Socket Layer (SSL) certificates are issued by trusted certificate authorities (CA), such as DigiCert. An SSL certificate indicates that any data submitted through a website will be encrypted. A website with a valid SSL certificate has been inspected and verified by the CA. You can find SSL certificates by performing the following steps: 
- **Check the URL in the address bar.**
  - The URL should begin with the https:// protocol. If you see http:// without the “s”, then the website is not secure.
- Click on the closed padlock icon in the address bar to the left of the URL. An open lock indicates that the website is not secure. 
- A pop-up menu should open. Websites with SSL certificates will have a menu option labeled “Connection is secure.” Click on this menu item.
- A new pop-up menu will appear with a link to check the certificate information. The layout and wording of this pop-up will vary depending on which browser you are using. When you review the certificate, look for the following items:4
  - **The name of the issuer -** Make sure it is a trusted certificate authority.
  - **The domain it was issued to -** This name should match the website domain name.
  - **The expiration date -** The certificate should not have passed its expiration date.

Note that cybercriminals can obtain SSL certificates too. So, this is not a guarantee that the site is safe. CAs also vary in how thorough they are in their inspections.

**Password Managers**  
Password managers are software programs that encrypt and retain passwords in secure cloud storage or locally on users’ personal computing devices. 

**Advantages of using a password manager:**
- It provides only one password for a user to remember; 
- Can generate and store secure passwords that are difficult for cybercriminal tools to crack;
- Is more secure than keeping passwords written down on paper or in an unencrypted file on a computer; and
- Work across multiple devices and operating systems.

**Disadvantages of using a password manager:**
- It can expose all of the user’s account credentials if a cybercriminal obtains the master password to the password manager;
- Can be very difficult for a user to regain access to the password manager account if the master password is lost or forgotten;
- Requires the user to learn a new method for logging in to their various accounts in order to retrieve passwords from the password manager software; and
- Often requires a fee or subscription for password management services.

**Browser Settings**
Browser settings can be configured for additional safety. 
- Pop-up blockers
- Clear browsing data and cache
- Use Private-browsing mode
- Sign-in/browser data synchronization
- Use AD blocker 

## Application Policies  

Common recommendation or even a requirement is to only support or require the latest version of a piece of software. 
- From the **IT** support perspective, this is important because software updates were often fix issues that someone may be encountering
- From the **Security** side of things, making sure the latest version of the software will ensure that all security patches have been applied, and the most secure version is in use. 

It's generally a good idea to disallow *risky classes* of software by policy. 
- Such as file sharing software and pirating related software. 

Remember, the name of the game is to minimize attack surfaces. Each piece of software that accomplishes the same thing represents a different set of potential attack surfaces that could have a vulnerability lurking inside. 
- Helping your users accomplish tasks by recommending or supporting specific software makes for a more secure environment.  

Browser extensions or add-ons; Since a lot of workflows live exclusively within the web browser now, they represent a potential vector for malware that often gets overlooked. Extensions that require full access to websites visited can be risky, since the extension developer has the power to modify pages visited. 
- Some extensions may even send user input to a remote server. This could potentially leak confidential information. 

# MODULE 5 GLOSSARY  

- **Antivirus software: It monitors and analyze things like new files being created or being modified on the system in order to watch for any behavior that matches a known malware signature

- **Application policies: Defines boundaries of what applications are permitted or not, but they also help educate folks on how to use software more securely

- **Attack surface:** It's the sum of all the different attack vectors in a given system

- **Attack vector:** Method or mechanism by which an attacker or malware gains access to a network or system

- **Bastion hosts or networks:** A server used to provide access to a private network from an external network 

- **Binary whitelisting software:** It's a list of known good and trusted software and only things that are on the list are permitted to run

- **Defense in depth:** The concept of having multiple overlapping systems of defense to protect IT systems

- **File-based encryption:** Guarantees confidentiality and integrity of files protected by encryption

- **Full disk encryption (FDE):** It is the practice of encrypting the entire drive in the system

- **Host-based firewalls:** Protects individual hosts from being compromised when they're used in untrusted and potentially malicious environments

- **Key escrow:** Allows encryption key to be securely stored for later retrieval by an authorized party

- **Normalization:** It's the process of taking log data in different formats and converting it into a standardized format that's consistent with a defined log structure

- **Platform key:** It's the public key corresponding to the private key used to sign the boot files

- **Secure boot protocol:** It uses public key cryptography to secure the encrypted elements of the boot process

- **Security information and event management systems (SIEMS):** Form of centralized logging for security administration purposes

- **Software signing certificate:** Trust mechanism where a software vendor can cryptographically sign binaries they distribute using a private key
