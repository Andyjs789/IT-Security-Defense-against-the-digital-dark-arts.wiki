# Malicious Software    
## CIA Triad    

**Confidentiality, Integrity, and Available (CIA)** 
- These three key principles are the foundation for what's widely referred to as the CIA triad. A guiding model for designing information security policies. 
  - Integrity
    - Keeping our data accurate and untampered with the data that we send or receive should remain the same throughout. 
       - EX: Imagine if you downloaded a file off the Internet and the website you're downloading it from says the file is three megs. Then when you download it it turns out to be about 30 megs that's a red flag, something happened during the download something potentially unsafe. 
  - Availability 
    - The information we have is readily accessible to those people that should have it. 
      - This could be many things like being prepared if your data is lost or if your system is down. 

## Essential Security Terms    

**Risk** 
- The possibility of loss and the event of an attack on the system. 

**Vulnerability** 
  - A flaw in a system that could be exploited to compromise the system. 
    - EX: When you're writing a web app and enable a debug account for testing during development, but forget to disable it before launching the app. You now have a vulnerability in your app then an attacker can potentially discover.
  - **0-day Vulnerability (Zero Day)** 
    - A vulnerability that is not known to the software developer or vendor, but is known to an attacker. 
      - The name refers to the amount of time the software vendor has had to react to and to fix the vulnerability zero days. 

**Exploit** 
  - Software that is used to take advantage of a security bug or vulnerability. 
    - EX: Let's say an attacker discovers a zero-day vulnerability, decides to take advantage of the previously unknown bug and writes a zero-day exploit code. That code will specifically target and take advantage of this unknown bug to gain access and cause damage to systems. 

**Threat** 
  - The possibility of danger that could exploit a vulnerability. 

**Hacker** 
  - A hacker in the security world is someone who attempts to break into or exploit a system. 
  - **Black Hat Hackers**
    - Hackers who tried to get into systems to do something malicious
  - **White Hat Hackers**
    - Hackers who attempt to find weaknesses in the system, but also alert the owners of those systems so that they can fix it. 

**Attack**
  - An attempt at causing harm to a system. 

## Malicious Software    

**Malware**
  - A type of malicious software that can be used to obtain your sensitive information or delete or modify files. 
  - Common forms of Malware:
    - **Virus** 
      - The virus attaches itself to some executable code like a program. When the program is running, it touches many files, each of which is now susceptible to being infected with the virus. 
        - The virus replicates itself on these files, does the malicious work it's intended to do and repeats this over and over until it spreads as far as it can.
    - **Worms** 
      - Similar to viruses except that instead of having to attach themselves onto something to spread, worms can live on their own and spread through channels like the network. 
        - EX: IloveYou or Love Bug
          - The worm was spread via email. Someone would email a message with the subject line of I love you and an attachment that was actually the worm disguised as a love letter text file. The text file was actually an executable file that when opened, would execute many attacks like copying itself to several files and folders, launching other malicious software, replacing files, and then hiding itself after it was done. 
            - It spread by stealing the email addresses within emails and spreading it to those emails. 
    - **Adware** 
      - Software that displays advertisements and collects data. 
        - Sometimes we legitimately download adware. That happens when you agree to the terms of service that allows you to use free software in exchange for showing you advertisements. 
    - **Trojan** 
      - Malware that disguises itself as one thing, but does something else. 
        - A trojan has to be accepted by the user, meaning that the program has to be executed by the user. 
    - **Spyware** 
      - Malware meant to spy on you. 
        - Monitoring your computer screens, key presses, webcams, and then reporting or streaming all of the information to another party. 
      - **Keylogger**
        - A common type of spyware that's used to record every keystroke you make. 
          - Can copy all your messages you type, your confidential information, passwords, etc. 
    - **Ransomware** 
      - An attack that holds your system or data hostage until you pay some ransom. 

## Antimalware Protection, Malware Removal Reading

**Gather and Identify** 
- If you suspect a computer is infected, you should gather information from the user. 
  - Symptoms: 
    - Running slower than nomrla
    - Restarts on its own multiple times
    - Uses all or a higher than normal amount of memory
   - One way to monitor and verify is to review the activity on the computer’s resource manager where you can see open processes running on a system.
When looking at the resource manager, you might see a program with a name you do not recognize, a program that is using a lot of memory, or both. If you see a suspicious program, you should investigate this application by asking the user if it is familiar to them.  

**Quarantine Malware** 
- Some malware communicates with bad actors or sends out sensitive information.  
  - **Botnet** 
    - A number of Internet-connected devices, each of which runs one or more bots. 
  - Because of malware's potential ability to communicate, you should quarantine the infected device. 
    - Disconnect from the internet by turning off WiFi and unplugging the ethernet cable. Once the computer is disconnected, the malware can no longer spread to other computers on the network. 

**Remove Malware** 
- After quarantining the malware, run an offline malware scan. 
  - The scan will help find and remove the malware while it's disconnected from the internet. 
- All anti-virus/anti-malware programs rely on threat definition files to identify a virus or malware. These files are often updated automatically, but in the case of an infected computer they may be incomplete or unable to update. In this case, you may need to briefly connect to the internet to confirm that your malware program is fully updated.
- The scan should successfully identify, quarantine, and remove the malware. 
  - Threat definitions should be set to update automatically and to scan for and quarantine suspected malware. 
  - Create a safe restore point, this way you know that if the system gets infected again, you have a safe restore point to go back to that is clean. 

**Malware Education** 
- Ways to protect against malware:
  - Keep the computer and software updated
  - Use a non-administrator account whenever possible
  - Watch for suspicious links or downloads
  - Limit your file-sharing
  - Use antivirus software

## Malware Continued    

There is Malware out there that can utilize someone else's machine to perform a task that is centrally controlled by the attacker. These compromised machines are known as bots.
- **Botnet** 
  - A group of computers which have been infected by malware and have come under the control of a malicious actor. The term botnet is a portmanteau from the words robot and network and each infected device is called a bot.
    - EX: Instead of having one computer run computations, attackers can now have a 1,000 computers running computations and raking in more and more Bitcoin. 
- **Backdoor** 
  - A way to get into a system if the other methods to getting into the system aren't allowed. 
    - Backdoors are most commonly installed after an attacker has gained access to your system and wants to maintain that access, even if you discovered your system has been compromised, you may not realize that a backdoor to your system exists. 
- **Rootkit** 
  - A collection of software or tools that an admin would use. 
    - It allows admin level modification to an operating system. 
  - This can be hard to detect because they can hide itself from the system using the system itself. 
  - They could be running lots of malicious processes, but it would also not show up in Task Manager because it can hide its own presence. 
- **Logic Bomb** 
  - Malware that's intentionally installed after a certain event or time has triggered. 

# Network Attacks  

- **DNS Cache Poisoning** 
  - Works by tricking a DNS server into accepting a fake DNS record that will point you to a compromised DNS server. 
  - It then feeds you fake DNS addresses when you try to access legitimate websites.
  - DNS cache poisoning can spread to other networks too. If other DNS servers are getting their DNS information from a compromised server, they'll serve those bad DNS entries to other hosts. 
    - EX: Poisoning attack in Brazil where the attackers managed to poison the DNS cache of local ISPs by inserting fake DNS records for popular websites (Google, Gmail, Hotmail). They were tricked into downloading an applet which was designed to steal banking information. 
- **Man-in-the-middle** 
  - An attack that places the attack in the middle of two hosts that think they're communicating directly with each other. 
    - The attack will monitor the information going to and from these hosts and potentially modify it in transit. 
  - A common man-in-the-middle attack is a **session hijacking** or **cookie hijacking**. 
    - EX: You logged into a website. Logging in authenticates you and that generates a session token that grants you access to the website. If someone was performing a session hijacking, they could steal that token and impersonate you on the website. 
  - **Rogue Access Point Attack (Rogue AP)** 
    - An access point that is installed on the network without the network administrator's knowledge. 
      - EX: In a corporate environment, someone may plug a router into their corporate network to create a simple wireless network. Instead of a hacker having to directly connect into a network code, they can now just stand outside of the building and hop onto the wireless network that was created. 
  - **Evil Twin** 
    - Similar to Rogue AP but the premise of an Evil twin attack is for you to connect to a network that is identical to yours. 
      - This identical network is our networks Evil twin and is controlled by our attacker. Once we connect to it, they will be able to monitor our traffic. 

## Denial-of-Service (DoS) Attack  

**DoS Attack** 
- An attack that tries to prevent access to a service for legitimate users by overwhelming the network or server. 
- An attack meant to shut down a machine or network, making it inaccessible to its intended users. DoS attacks accomplish this by flooding the target with traffic, or sending it information that triggers a crash. 
  - Imagine you have a website that could only serve ten users. If someone was performing a denial of service attack, they would just take up all ten of those spots and legitimate users would have been denied the service because there's no more room for them. 
- **Ping of Death (PoD)** 
  - It works by sending a malformed ping to a computer. The ping would be larger in size than what the internet protocol was made to handle resulting in a buffering overflow. This can cause the system to crash and potentially allow malicious code to be exercised. 
- **Ping Flood** 
  - Sends tons of ping packets to the system. 
    - Specifically it sends ICMP echo requests since a ping expects an equal number of ICMP echo replies. 
      - If a computer can't keep up, than it'll be overwhelmed and taken down. 
- **SNC Flood aka Half Open Attacks** 
  - Similar to a ping flood, the server is being bombarded with SYN packets. 
    - Remember that to make a TCP connection, a client sends a SYN packet to a server, it wants to connect to next, the server sends back a SYN-ACK message. Then the client sends an ACK message. 
    - This means that the connections will stay open and taking the server's resources, which makes other users unable to connect to the server. 

Most of these examples and definitions show the capability of what happens when a single computer/hacker can do. But imagine this with multiple computers/hackers, they could be flooding, attacking, disrupting, and taking down multiple websites and servers. 
- **Distributed Denial-of-Service Attacks (DDoS)** 
  - A DoS attack using multipe machines. 
    - Needs a large volume of systems and they're usually assisted by botnet attackers. 

# Other Attacks  
## Client-Side Attacks  

A common security exploit that can occur in software development and runs rampant on the web is the possibility for an attacker to inject malicious code.
- We refer these as *Injection Attack*
  - Essentially, they would be inputting code that clearly does not belong and would ultimately damage the structure. 
    - EX: Consider someone who wants to do something malicious to that car. That person could inject your gas tank with a strawberry banana milkshake and that could ruin the car. So how do you fight against that? A hypothetical method to prevent this is adding a mechanism to your car that only accepts gasoline and no other liquids. 
  - Injection attacks can be mitigated with good software development principles like validating input and sanitizing data. 
- **Cross-site scripting (XSS) Attacks** 
  - A type of injection attack where the attacker can insert malicious code and target the user of the service. 
  - A common method to achieve a session hijacking. 
    - Simple attack: They embed a malicious script on a website and the user executes the script without even knowing. 
      - They would use that script to steal the users cookies and have access to a log into a website. 
- **Sequel Injection Attack (SQL)** 
  - Unlike an XSS that targets a user, SQL targets the entire website if the website is using a SQL data base.
    - Attackers can run SQL commands that allow them to delete website data, copy it, and run other malicious commands. 

## Password Attacks  

**Password Attacks** 
- Utilize software like password-crackers that try and guess your password.
- **Brute force attack**
  - Would constantly try different passwords non-stop until it works. 
  - A CAPTCHA does well to distinguish humans from machines. 
    - Are you a human? Please select the bridge in the pictures. 
    - Without a CAPTCHA an automated system could keep trying to login to your account. 
- **Dictionary Attack** 
  - Unlike Brute force that would attempt every type of password (ABC1, ABC2), dictionary attacks use words that would be more commonly used in passwords (favorite sport, food, animal). 
    - Best way to prevent this attack is to not use easy passwords. 

## Deceptive Attacks  

**Social Engineering**
- An attack method that relies heavily on interactions with humans instead of computers. 
  - If the systems administrator gets tricked into handling over their credentials, there's nothing you can do to stop it. 
  - Essentially real life scammers. 
- **Phishing attack** 
  - Occurs when a malicious email is sent to a victim disguised as something legitimate. 
    - One common phishing attack is an email saying your bank account has been compromised. It then gives you a link to click on to reset your password. When you go to the link, it looks like your bank's website, but it's actually a fake website. 
- **Spear Phishing** 
  - Specifically targets individual or group. 
  - The fake email says your name or your family name specifically. 
- **Spoofing** 
  - A source masquerading around as something else. 
    - Think of an email spoof. This is what happens when you receive an email with a misleading sender address.
    - Imagine if you open the email you thought was from your friend Brian. Brian's real email address is in the front part and the email says that you have to check out this funny link. 
- **Whaling** 
  - A whale target is typically someone in a position of power, such as a wealthy person, executive, high-level government employee, etc. 
- **Vishing**
  - Cybercriminals use Voice over IP (VoIP) to make phone calls or leave voice messages pretending to be from reputable companies in order to trick victims into revealing personal information, such as banking details and credit card numbers.

**Offline Attacks:** 
**Baiting** 
- An attack happening through physical contact.
  - EX: An attacker will leave a USB drive somewhere and hope someone picks it up and uses it. 
**Tailgating** 
- Gaining access into a restricted area or building by following a real employee in. 
  - Through lots of business, the building access is restricted through key card or other entry restrictions. 
**Shoulder Surfing**
- This malicious attack might have a specific victim or organization as their target. Shoulder surfing happens when a person looks over a victim’s shoulder to watch them enter login credentials, credit card numbers, or other sensitive information.

# Module 1 Glossary 

- **Adware:** Software that displays advertisements and collects data

- **Attack:** An actual attempt at causing harm to a system

- **Availability:** Means that the information we have is readily accessible to those people that should have it

- **Backdoor:** A way to get into a system if the other methods to get in a system aren't allowed, it's a secret entryway for attackers

- **Baiting:** An attack that happens through actual physical contact, enticing a victim to do something

- **Botnet:** A collection of one or more Bots

- **Bots:** Machines compromised by malware that are utilized to perform tasks centrally controlled by an attacker

- **Brute force attacks:** A common password attack which consists of just continuously trying different combinations of characters and letters until one gets access

- **CIA Triad:** Confidentiality, integrity, and availability. Three key principles of a guiding model for designing information security policies

- **Confidentiality:** Keeping things hidden

- **Cross-site scripting (XSS):** A type of injection attack where the attacker can insert malicious code and target the user of the service

- **Denial-of-Service (DoS) attack:** An attack that tries to prevent access to a service for legitimate users by overwhelming the network or server

- **Dictionary attack:** A type of password attack that tries out words that are commonly used in passwords, like password, monkey, football

- **Distributed Denial-of-Service (DDoS) attack:** A DoS attack using multiple systems

- **DNS Cache Poisoning Attack:** It works by tricking a DNS server into accepting a fake DNS record that will point you to a compromised DNS server

- **Evil twin:** The premise of an evil twin attack is for you to connect to a network that is identical to yours but that is controlled by an attacker. Once connected to it, they will be able to monitor your traffic

- **Exploit:** Software that is used to take advantage of a security bug or vulnerability

- **Hacker:** Someone who attempts to break into or exploit a system

- **Half-open attacks:** A way to refer to SYN floods

- **Injection attacks:** A common security exploit that can occur in software development and runs rampant on the web, where an attacker injects malicious code

- **Integrity:** Means keeping our data accurate and untampered with

- **Keylogger:** A common type of spyware that's used to record every keystroke you make

- **Logic bomb:** A type of Malware that's intentionally installed

- **Malware:** A type of malicious software that can be used to obtain your sensitive information or delete or modify files

- **Meddler in the middle (formerly known as Man in the Middle):** An attack that places the attacker in the middle of two hosts that think they're communicating directly with each other

- **Password attacks:** Utilize software like password crackers that try and guess your password

- **Phishing attack:** It usually occurs when a malicious email is sent to a victim disguised as something legitimate

- **Ping flood:** It sends tons of ping packets to a system. If a computer can't keep up with this, then it's prone to being overwhelmed and taken down

- **Ransomware:** A type of attack that holds your data or system hostage until you pay some sort of ransom

- **Risk:** The possibility of suffering a loss in the event of an attack on the system

- **Rogue Access Point (AP) Attack:** An access point that is installed on the network without the network administrator's knowledge

- **Rootkit:** A collection of software or tools that an admin would use

- **Screen lock:** A security feature that helps prevent unwanted access by creating an action you have to do to gain entry

- **Session hijacking (cookie hijacking):** A common meddler in the middle attack

- **Social engineering:** An attack method that relies heavily on interactions with humans instead of computers

- **Spear phishing:** Phishing that targets individual or group - the fake emails may contain some personal information like your name, or the names of friends or family

- **Spoofing:** When a source is masquerading around as something else

- **Spyware:** The type of malware that's meant to spy on you

- **SQL Injection Attack:** An attack that targets the entire website if the website is using a SQL database

- **SYN flood:** The server is bombarded with SYN packets

- **Tailgating:** Gaining access into a restricted area or building by following a real employee in

- **Threat:** The possibility of danger that could exploit a vulnerability

- **Trojan:** Malware that disguises itself as one thing but does something else

- **Viruses:** The best known type of malware

- **Vulnerability:** A flaw in the system that could be exploited to compromise the system

- **Worms:** They are similar to viruses except that instead of having to attach themselves onto something to spread, worms can live on their own and spread through channels like the network

- **0-Day Vulnerability (Zero Day):** A vulnerability that is not known to the software developer or vendor, but is known to an attacker