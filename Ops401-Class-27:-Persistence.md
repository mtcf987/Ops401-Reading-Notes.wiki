# Why this topic is important:
APT is important for cybersecurity professionals to know and initiate countering bad-actors/threats/attackers. APT means an attacker has successfully established a foothold within a network they should have no access to. This level of persistence is dangerous and needs to be quickly combatted following with appropriate measures.

# Resources:
[PowerShell Empire No Longer Maintained](https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/)

[Hacking with Empire – PowerShell Post-Exploitation Agent](https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/)

# Questions & Responses:
* ***What is one of the major advantages of PowerShell Empire?***

PowerShell Empire uses encrypted data in C2 (Command and Control) which made it difficult to detect its traffic and worked especially well in large networks.

* ***What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?***

APT Hades used PS Empire during the Winter Olympics in South Korea. The [Trickbot-Ryuk partnership](https://www.bleepingcomputer.com/news/security/ryuk-ransomware-partners-with-trickbot-to-gain-access-to-infected-networks/) used PS Empire for exploitation and lateral movement of the Kill Chain.

* ***What are the four main components needed to pull off an attack using PS Empire?***

The four main components needed to pull off an attack with PowerShell Empire would be a method for bad-actors to receive the command (**listener**), a place to run the code (**stager**), the code (**payload**), and the functions for the bad actors to complete (**modules**).

# Things I would like to know more about:
* Advanced Techniques
* Customized Malware
* Supply Chain Attacks