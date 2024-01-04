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
  - ** 0-day Vulnerability (Zero Day)** 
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
  - dsaf 
- **Botnet** 
    - A number of Internet-connected devices, each of which runs one or more bots. 

## Malware Continued    

