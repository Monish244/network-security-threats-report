# Research Report on Common Network Security Threats

## Objective

As the use of the internet continues to grow, protecting computer networks has become more important than ever. Cyber attackers use different methods to disrupt services, steal confidential information, and gain unauthorized access to systems. This report discusses three common network security threats:
![Network Security Overview](images/network-security-overview.jpeg)

*Figure 1: Major Components of Network Security*
Denial of Service (DoS) attacks, Man-in-the-Middle (MITM) attacks, and Spoofing attacks. It also explains their working process, impact, real-world examples, and preventive measures.

---

## 1. Denial of Service (DoS) Attack

### Introduction

A Denial of Service (DoS) attack is a cyberattack that aims to make a website, server, or network unavailable to legitimate users. The attacker overwhelms the target with a large number of requests until the system cannot respond properly.

### How It Works

In a DoS attack, a single source sends excessive traffic to a target server. The server's resources, such as bandwidth, memory, or processing power, become exhausted, causing the service to slow down or completely stop working. When multiple compromised devices are involved, it is known as a Distributed Denial of Service (DDoS) attack.
![Denial of Service Attack](images/dos-attack.jpeg)

*Figure 2: Working of a Denial of Service (DoS) Attack*

### Impact

A successful DoS attack can lead to several problems, including:

* Website or application downtime
* Loss of business revenue
* Poor user experience
* Increased recovery and maintenance costs

### Real-World Example

One of the most well-known incidents occurred in 2016 when the Dyn DNS service was targeted by a massive DDoS attack. Many popular websites, including Twitter, Netflix, and GitHub, became inaccessible for several hours.

### Prevention Methods

Organizations can reduce the risk of DoS attacks by:

* Installing and maintaining firewalls
* Applying rate limiting to network requests
* Using DDoS protection services
* Monitoring network traffic for unusual activity

---

## 2. Man-in-the-Middle (MITM) Attack

### Introduction

A Man-in-the-Middle (MITM) attack occurs when an attacker secretly intercepts communication between two parties. The attacker may monitor, steal, or even modify the exchanged information without the knowledge of either side.

### How It Works

The attacker places themselves between a user and the destination system. As data travels through the network, the attacker captures sensitive information such as usernames, passwords, banking details, or personal messages.
![Man-in-the-Middle Attack](images/mitm-attack.jpeg)

*Figure 3: Working of a Man-in-the-Middle (MITM) Attack*
### Impact

MITM attacks can result in:

* Theft of confidential information
* Unauthorized access to accounts
* Financial fraud
* Session hijacking and data manipulation

### Real-World Example

Public Wi-Fi networks are common targets for MITM attacks. If users connect to an unsecured network and access websites without proper encryption, attackers on the same network may intercept their login credentials or personal information.

### Prevention Methods

The following practices help protect against MITM attacks:

* Access websites that use HTTPS
* Use a Virtual Private Network (VPN)
* Avoid connecting to unsecured public Wi-Fi networks
* Implement strong encryption and secure communication protocols

---

## 3. Spoofing Attack

### Introduction

Spoofing is a technique in which attackers disguise themselves as a trusted person, device, or organization to deceive users or computer systems.

### Common Types of Spoofing

Some widely used spoofing methods include:

* IP Spoofing
* Email Spoofing
* DNS Spoofing
* ARP Spoofing

### How It Works

Attackers manipulate identity-related information, such as email addresses or IP addresses, to make malicious communication appear legitimate. This often tricks victims into sharing sensitive information or downloading harmful files.
![Spoofing Attack](images/spoofing-attack.jpeg)

*Figure 4: Working of a Spoofing Attack*

### Impact

Spoofing attacks can cause:

* Identity theft
* Malware infections
* Unauthorized system access
* Financial losses through phishing scams

### Real-World Example

Email spoofing is frequently used in phishing attacks. Criminals may send emails that appear to come from a bank or a trusted company, encouraging users to click fraudulent links or provide personal information.

### Prevention Methods

Effective ways to prevent spoofing attacks include:

* Using advanced email filtering systems
* Enabling multi-factor authentication (MFA)
* Securing DNS infrastructure
* Verifying the authenticity of emails and messages before responding

---

## Conclusion

Network security threats continue to evolve as technology advances. DoS attacks can interrupt online services, MITM attacks can expose sensitive information, and spoofing attacks can deceive users into revealing confidential data. Understanding these threats and adopting appropriate security measures can significantly reduce risks. Organizations and individuals should combine technical solutions with cybersecurity awareness to maintain a safer digital environment.

---

## References

1. OWASP Foundation - https://owasp.org
2. Cisco - https://www.cisco.com
3. Kaspersky - https://www.kaspersky.com
4. Cloudflare - https://www.cloudflare.com
