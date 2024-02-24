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

## 