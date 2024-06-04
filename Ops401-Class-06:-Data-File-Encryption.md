# Why this topic matters:
Securing a system requires three objectives; confidentiality, integrity, and availability. This objectives can be achieved through data file encryption as it is a secure measure of where one's private data is protected.

# Resources:
* [Applying The CIA Triad To Your Enterprise File Transfer](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)
* [What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)

# Questions & Responses:
* ***You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?***

Data file encryption would be key to preserving the three elements of the CIA Triad. Backing up data would be helpful to avoid significant company data loss and this would need to be considered on a regular basis. Scheduling regular backups should also be accompanied with maintaining system updates and system audits as well. These audits will help when with managing potential threats and possibly prevent vulnerabilities from being exploited.

* ***Explain how hashing verifies data integrity using non-technical terms.***

Here is what the first article states, "To achieve data integrity in your file transfers, you can use [hash functions](https://www.jscape.com/blog/understanding-hashing) and [digital signatures](https://www.jscape.com/blog/what-is-a-digital-signature), security elements that are readily available in secure file transfer protocols like FTPS, HTTPS, SFTP, and WebDAVs. These solutions will enable file transfer recipients to determine if the files they receive have been tampered along the way."

Explaining this in non-technical terms or providing a non-technical example would be the following:

Imagine sending a handwritten letter with a wax seal to a friend. The wax seal acts as a digital signature, ensuring the letter's authenticity. Inside, you include a unique code/message that represents the content's essence, much like a hash function. When your friend receives the letter, they check the seal and compare the code/message. If the seal is unbroken upon arrival and the code matches after they open the letter, they know the letter hasn't been tampered with, which is just like in secure file transfers.

* ***How is hashing and encryption different?***

One can reverse encryptions, however; hashed data can not be. One hashed data is changed, it is changed forever which is a great tool to use when there is a high risk of potential bad-actors/unauthorized persons having access to private data.

# Things I would like to know more about:
* Quantum Encryption
* Homomorphic Encryption
* Differential Privacy
* Proxy Re-Encryption



