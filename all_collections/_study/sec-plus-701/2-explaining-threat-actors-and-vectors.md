---
layout: page
title: "Security+ Part Two: Explaining Threat Actors and Vectors"
date: 2026-09-10 18:10:00 +0000
category: study
---

# Vulnerability, Threat, and Risk:

**Vulnerability:** A weakness that could be triggered accidentally or exploited
intentionally to cause a security breach. 

**Threat:** A potential danger that can harm a computer system, network or
stored data. A threat can exist without risks, but a risk needs an associated
threat to exist.

The path or tool used by a malicious threat actor can be referred to as the
attack vector.

Risks are often measured based on the probability that an event might occur as
well as the impact of the event on the business. They are event focused
(database server goes down) while threats focus on intentions (a hacker wants
to take down the database server)

Threat assessment is the combination of a threat actor's intentions to harm
combined with an assessment of that actor's capability to carry out those
intentions.

Risk assessment involves identification of security risks through the analysis
of assets, threats, and vulnerabilities, including their impacts and likelihood.

# Attributes of Threat Actors:

**Location:** External or internal? An external threat actor is one that has no
account or authorised access to the target system. They must use methods to
infiltrate the security system. An internal or insider threat actor is one who
has been granted permissions on the system - typically an employee or
third-party contractor.

**Intent/Motivation:** Intent describes what the attacker hopes to achieve from
the attack. Motivation is the reason for carrying out the attack (greed,
curiosity, or a grievance)

Threats can either be structured or unstructured. A criminal gang attempting to
steal financial data is a tructured, targeted threat - while a skript kiddie
launching a series of spam emails is unstructured and opportunistic.

**Level of sophistication/capability:** The technical abilities and
resources/funding the attacker possesses must also be considered. Capability
refers to a threat actor's ability to craft novel exploit techniques and tools.

# Threat Actors:

**Script Kiddie:** Use hacker tools without necessarily understanding how they
work and lack the ability to craft new attacks.

**Black Hats:** Very skilled and have financial interests.

**White Hats:** Hack systems and networks with full authorisation typically to
discover vulnerabilities and test current security setup.

**Grey Hats:** Are very skilled and typically employ black hat tactics for
white hat objectives.

**Hacktivists:** Hacking for a cause. THey might attempt to obtain and release
confidential information to the public or deface a website (Anonymous,
WikiLeaks)

**State Actors and Advanced Persistent Threats:** The term ATP was coined to
understand the behaviour underpinning modern types of cyber adversaries. It
refers to the ongoing ability of an adversary to compromise network security
and maintin access by using a variety of tools and techniques.

**Criminal Syndicates:** Criminal syndicates can operate across the internet
from different jurisdictions than its victim, increasing the complexity of
prosecution.

**Insider Threats:** These include compromised employees, disgruntled
(ex-)exployees, second streamer, spy/saboteur, shadow IT, unintentional attacks.

# Attack Surface and Attack Vectors:

**Attack Surface** refers to all the points at which a malicious threat actor
could try to exploit a vulnerability. The attack surface for an external actor
is and should be far smaller than that for an insider threat. Minimising the
attack surface means restricting access so that only a few known endpoints,
protocols/ports, and services are permitted.

**Attack Vector** is the path that a threat actor uses to gain access to a
secure system and can include:
- Direct access
- Removable media
- Email
- Remote and wireless
- Supply chain
- Web and social media
- Cloud

# Vulnerable Software and Network Vectors:

**Vulnerable software** is that which contains a flaw in its code or design
that can be exploited to circumvent sccess control or to crash the process.

**Unsupported systems and applications** are those whose vendor no longer
develops updates or patches for it.

One strategy for dealing with unsupported apps that cannot be replaced is to
isolate them from other systems. The idea is to reduce opportunities for a
threat actor to access the vulnerable app and run exploit code. Using isolation
as a substitute for patch management is an example of compensating control.

**Network Vectors:**

An exploit technique for any given software vulnerability can be classed as
either remote or local.

**Remote** means the vulnerability can be exploited by sending code to a target
over a network.

**Local** means that the exploit code must be executed from an authenticated
session on the computer.

An unsecure network is one that lacks the attributes of CIA, while a secure
network uses an access control framework and cryptographic solutions to
identify, authenticate, authorise, and audit network users, hosts, and traffic.

Some specific threat vectors associated with unsecure networks are:
- **Direct Access:** Getting physical access to an unlocked workstation,
stealing a PC, or maybe using a boot disk to install malicious tools.
- **Wired Network:** A threat actor attaches an unauthorised device to a
physical network port and is able to launch eavesdropping or DoS attacks.
- **Remote and Wireless Network:** The attacker either obtains credentials for
remote access or wireless connection to the network or cracks the security
protocols used for authentication.
- **Cloud Access:** The attacker is likely to target the accounts used to
develop services in the cloud or manage cloud systems. They may also try to
attack the cloud service provider (CSP) as a way of accessing the victim system
- **Bluetooth Network:** The threat actor exploits a vulnerability or
misconfiguration to transmit a malicious file to a user's device over the
Bluetooth personal area wireless networking protocol.
- **Default Credentials:** The attacker gains control of a network device or
app because it has been left configured with a default password.
- **Open Service Port:** The threat actor is able to establish an
unauthenticated connection to a logical TCP or UDP network port.

# Lure-Based and Message-Based Vectors:

### Lure-Based:
- **Removeable Device:** The attacker conceals malware on a USB thumb drive or
memory card and tries to trick employees into connecting the media to a PC or
smartphone - typically through a drop attack.
- **Executable File:** The threat actor conceals exploit code in a program file
(Trojan malware)
- **Document Files:** Malware is concealed by embedding it in word processing
and PDF format files.
- **Image Files:** The exploit code is concealed in an image file that targets
a vulnerability in browser or document editing software.

### Message-Based Vectors:
- **Email:** The attacker sends a malicious file attachment via email that
allows attachments (phishing)
- **SMS**
- **Instant Messaging**
- **Web and Social Media:** Malware may be concealed in files attached to posts
or presented as downloads.

The most powerful exploits are *zero-click* which means that simply receiving
an attchment or viewing an image on a webpage can trigger the exploit.

# Third-Party Risks:

Vendor management is the process of choosing supplier companies and evaluating
the risks inherent in replying on a third party product or sevice. Within
vendor management, system integrations refers to the process of using
components from multiple vendors to implement a business workflow.

There are two main data risks when using third-parties:
- Vendor may need to be granted access to your data.
- The vendor may nhave to be used to host the data or the data backups.

### Data Storage:

The following precautions should be taken:
- Ensure the same protections for data as though it were stored On-Premises.
- Monitor and audit third-party access to the data.
- Evaluate compliance impacts from storing personal data on a third-party system.

# Intro to Social Engineering:

Social engineering is the exploitation of human emotions and interactions to
extract valuable information. This is potentially more dangerous than
traditional methods of hacking as it relies on human error - subjective and less
predictable than software/hardware vulnerabilities.

Social engineering relies heavily on human emotions such as fear, curiosity,
excitement, anger, and guilt.

Some social engineering methods include:
- **Phishing:** Relies on creating a sense of excitement or panic in the target
using emails.
- **Spear phishing:** A phishing attack against a very specific individual or
organisation.
- **Angler phishing:** A phishing attack directed specifically at social media
users.
- **Whaling:** A phishing attack targeted at senior executives of an
organisation.
- **Tailgating:** The attacker without access authorisation closely follows an
authorised person into a reserved area.
- **Vishing:** Relies on creating a sense of excitement or panic in the target
using a phone call.
- **Smishing:** Relies on creating a sense of excitement or panic in the target
using a text message.
- **Hoaxes:** The hacker impersonates an employee or angry customer.
- **Baiting:** Dropping infected USB drives in the parking lot to influence
employees.
- **Piggybacking:** An attacker enters a secure building with the permission of
an employee.
- **Shoulder surfing:** Obtaining sensitive information by spying.
- **Dumpster diving:** Obtaining sensitive information by going through the
company trash.
- **Credential Harvesting:** Using phishing emails and spamming campaigns to
gather information which can then be sold.
- **Pharming:** Redirecting victims to a malicious website using DNS cache
poisoning.
- **Watering hole attack:** An attack that aims to compromise a specific group
of end-users by infecting existing websites or creating a new one that will
attract them.
- **Typo squatting/URL hijacking:** Hackers register misspelled domain names of
popular websites hoping to capture sensitive information, e.g. facbook.com or
instagarm.com
- **Influence campaigns:** A major programme launched by an adersary with a
high level of capability, such as a nation-state actor. The goal is to shift
publicopinion on some topic and when deployed along with espionage,
disinformation/fake news, and hacking, it can be characterised as hybrid
warfare
