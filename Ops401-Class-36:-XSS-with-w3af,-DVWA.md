# Why this topic is important:
Cross-Site Scripting (XSS) is a type of computer security problem where hackers put harmful code into websites. This can steal personal information or mess up the site. It's important to stop XSS to keep websites safe and protect users' data and privacy.

# Resource(s):
[Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)

# Questions & Answers:
* **Explain how a cross-site scripting attack works in non-technical terms.**
   
    In a cross-site scripting (XSS) attack, a hacker sneaks bad code into a website. When someone visits the site, their browser runs the bad code, which can steal personal information or control what the user sees and does on the website. It's like a hidden trap or snare.

* **What are the three types of XSS attacks?**
    1. Reflected XSS: The harmful code is sent to the website and immediately reflected back to the user's browser.
    2. Stored XSS: The bad code is saved on the website and shown to users later.
    3. DOM-based XSS: The attack happens inside the user's browser, changing the page without involving the server.

* **If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?**
    
    They can steal information and capture passwords, deface websites, phish, spread malware, direct victims to malicious websites; the list goes on.

* **What are some security controls that can be implemented to prevent XSS attacks?**

    Maintaining updates and performing security audits on a regular basis can be extremely helpful. Utilizing HTTP and HTTP(S) work well. Encoding data, consider CSP, and filtering data being received would be beneficial as well which would cut down or migitgate incidents.

# Things I would like to know more about:

