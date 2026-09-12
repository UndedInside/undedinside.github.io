---
layout: page
title: "Security+ Part One: Summarize Fundamental Security Concepts"
date: 2026-09-10 08:41:00 +0000
category: study
---
# Introduction to Information Security:

Information Security (or "infosec") is based on the CIA and DAD triads.

The CIA triad is a set of three complementary objectives:

|      Focus      |                        Goal                       |             Controls            |
|-----------------|---------------------------------------------------|---------------------------------|
| Confidentiality | Data is only accessed by those supposed to        | Encryption, passwords, 2FA      |
| Integrity       | Data has not been changed by unauthorised persons | Hashing, checksums              |
| Avaliability    | Data and resources are available when needed      | Redundancy                      |

They do this in order to protect against the DAD triad:

|     Risk    |                             Meaning                            |              Threat             |
|-------------|----------------------------------------------------------------|---------------------------------|
| Disclosure  | Data is accessed by unauthorised persons                       | Brute-force attacks, data theft |
| Alteration  | Data is modified by unauthorised persons                       | Malware, SQL injection          |
| Deniability | Data and resources are made unavailable to those who need them | DoS, ransomware                 |

Non-repudiation is the concept that a subject cannot deny an action. If it has
been taken, it can be proven through evidence. For example, if a user deletes a
file from a network drive, logs can prove that they deleted it. Digital
signatures are an example of a security practice that supports non-repudiation.

## Authentication, Authorisation, and Accounting (AAA):

AAA (or 'triple ') refers to a framework for managing access to a system or
network. A person must be *authenticated* to a system. After they are
authenticated, they must be *authorised* to perform functions. Any function
they carry out should be *accounted* for.

**Authenticating People:**

Authenticating people means to ensure the user is who they claim to be. The
simplest example is a username and password, but more factors can (and probably
should!) be involved.

**Authenticating Systems:**

Authenticating systems is very similar to authenticating people. A system must
provide proof of authentication as well as have the correct authorisation
before access.

**Authorisation Models:**

An authorisation model is a framework used to control access to resources based
on various factors, such as the authenticated user, attributes, or identities.
Authorisation models provide a method for setting and enfocing access security
rules.

# Cybersecurity Framework:

Following the framework developed by the National Institute of Standards and
Technology (NIST), information security can be classified as five functions:
1. **Identify:** Evaluate risks, threads, and vulnerabilities and recommend
security controls to mitigate them.
2. **Protect:** Aquire/develop, install, operate, and decommision IT hardware
and software assets, with security as an embedded requirement at every stage
3. **Detect:** Carry out continous proactive monitoring to ensure that security
controls are working and capable of protecting against new types of threats
4. **Respond:** Identify, analyse, contain, and eradicate threats to systems
and data security
5. **Recover:** Implement resilliency to restore systems and data in case of a
failure

# Gap Analysis:

Gap Analysis is a process that identifies by how much an origanisations
security systems deviate from those required or recommended by a framework.
This should be carried out when first adopting a framework or when meeting a
new industry or legal compliance requirement. It should also be repeated every
few years to validate any changes or to meet compliance requirements.

For each section of the framework, a gap analysis report will provide an
overall score, a detailed list of missing or poorly configured controls per
section, and recommendations for remediation.

While some or all work of carrying out a gap analysis could be performed by an
internal security team, third-party consultants are likely to be involved. A
specialist may be needed due to the complexity of framework and compliance
requirements from regulations and legislation. The internal security team can
receive advice and feedback from a third-party to alert them of oversights and
new trends/changes in best practice.

# Zero Trust:

Zero Trust Architecture (ZTA) is a security concept that states no entity
within the network is assumed safe. All traffic, whether originating from
within or without the network, is a potential threar and must be evaluated
prior to transmission within the network.

**Control Plane:**

The control plane is the portion of the ZTA that filters access requests
through the policy decision point (PDP). The PDP verifies the identity used to
access resources. The control plane consists of four primary components:
adaptive identity, threat scope reduction, policy-driven access control, and
policy administrator.

*Adaptive Identity:*

Adaptive identity (or adaptive authentication) provides context-based
authentication for users requesting access to resources. Context-based data may
include data such as the location of the request, the device being used, and
the security parameters of the requesting device. Adaptive identity may also
require additional information prior to authentication.

*Threat Scope Reduction:*

Threat scope reduction (or 'limited blast radius') provides the zero trust
network with resource limiting to reduce the amount of access an entity has to
resources. This limits the potential for data loss by using the principle of
least privilege and network segmentation.

*Policy-Driven Access Control:*

Policy-driven access control refers to the use of policies to allow or deny
access to resources through policy engines. A **policy engine** is a system
that uses policies to make access decisions. The policy engine then notifies
the policy administrator.

*Policy Administrator:*

The policy administrator is the entity responsible for making decisions based
on activity identified by the policy engine.

**Data Plane:**

The data plane is the portion of the ZTA responsible for providing
communication between the devices and applications on the network. The data
plane is composed of three primary components: the implicit trust zones,
subject/system, and policy enforcement point.

*Implicit Trust Zones:*

Implicit trust zones are portions of the network that are able to be traversed
once a subject is authenticated to the system by the policy engine. Once
authenticated, the subject is able to access the resources in the trust zone
without re-authenticating.

*Subject/System:*

The subject or system is the user or device that is used to manage trust zones.
The PEP has the ability to enable access, monitor communications, and terminate
connections and access to resources if necessary.

*Policy Enforcement Point (PEP):*

The PEP is the portion of the data plane that is used to manage trust zones.
The PEP has the ability to enable access, monitor communications, and terminate
connections and access to resources if necessary.

# Control Objectives:

Controls are tactics or strategies that proactively minimise risk by reducing
or eliminating:
- A vulnerability,
- The likelihood that a threat actor will exploit a vulnerability, or
- The impact of a threat actor exploiting a vulnerability.

Countermeasures are controls implemented to adress a specific threat.

Controls can be measured by:
- **Functionality:** What the control does
- **Effectiveness:** How well a control works (consistently, reliably, quickly)
- **Assurance:** How confident one can be that a security control will do what
is necessary
- **Cost-benefit**

Control objectives refer to a desired result that should be achieved by
implementing one or more controls.

Defense-in-depth is the practice of designing and implementing multiple
overlapping layers of various controls. Each control should operate
independently and not be subject to the cascading effect.

Security control baselines express the minimum standards for a given
environment.

### Fine-Tuning Controls:
1. **Scoping:** Eliminating unnecessary baseline recommendations that do not
apply to the environment
2. **Tailoring:** Customizing baseline recommendations to align with objectives
3. **Compensating:** Swapping out a recommended baseline control with a similar
control
4. **Supplementing:** Adding to the baseline recommendations

Control fine-tuning workflow could look like:
1. Identify control baseline
2. Apply scoping
3. Tailor controls
4. Apply compensating controls (optional)
5. Supplement the baseline (optional)
6. Publish
7. Implement
8. Assess
9. Monitor

# Security Control Categories:

A security control is something that is designed to give a system or digital
asset the properties of CIA and non-repudiation. There are three main
categories of Security Control:

|   Category  |                               Description                              |                Example Control               |
|-------------|------------------------------------------------------------------------|----------------------------------------------|
| Technical   | Implemented as a system. Can also be referred to as 'logical controls' | Firewalls, OS access controls, anti-malware  |
| Operational | Implemented primarily by people                                        | Security guards, training programs           |
| Managerial  | Give oversight of the information system                               | Risk identification tools, security policies |
| Physical    | Enforce control over the physical environment                          | Alarms, fences, locks                        |

# Security Control Functional Types:

|     Type     |                                                                        Description                                                                     |           Examples           |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------|
| Preventive   | Eliminate or reduce the likelihood that an attack can succeed                                                                                          | Access control lists, anti-malware, SOPs |
| Detective    | May not stop access but will identify and record any intrusion                                                                                         | Logs, audits |
| Corrective   | Act to eliminate or reduce the impact of an intrusion event which has already occured                                                                  | Backups, patch management | 
| Deterrent    | Psychologically discourage an attacker from attempting an intrusion                                                                                    | Signs, warnings |
| Compensating | Substitute a principle control by a security standard and affords the same (or better) level of protection using a different methodology or technology | |

# Security Roles and Responsibilities:

Security professionals must be competent in a wide range of disciplines, and
may have to carry out acts such as:
- Participate in risk assessments
- Source, install, and configure security devices and software
- Set up and maintain document access control
- Monitor audit logs and review user privileges
- Manage security-related incident response and reporting
- Create and test business continuity and disaster recovery plans
- Participate in security training and education programs

A security policy is a formalised statement that defines how security will be
implemented within an organisation and can contain multiple individual policies.

Overall internal responsibility might be on a dedicated department run by a
director of security, chief security officer, or chief information security
officer.

Managers may have responsibility over certain areas; such as building control,
ICT, or accounting.

A Security Operations Center is a location where security professionals monitor
and protect critical assets across an entire business. These are typically
employed by larger corporations such as government agencies or a healthcare
company.

Devops is a cultural shift within an organisation to encourage collaboration
between developers and system admins. Devsecops extends to inculde security
specialists - to reflect the principle that security is a primary consideration
at every stage of software development.

Incident Response is a dedicated point-of-contact for the notification of
security incidents.

# Physical Security Controls:

Physical security controls are tangible security measures that are designed to
limit access to a physical device or location.

**Fencing:**

Setting up fances is a way to deter unauthorised people from entering a
property. The complexity of a fence can vary, and they can use various
materials such as razor wire to prevent access. Fences are often paired with
gates to control access, and/or security guards. (None of the textbooks I have
read mention fencing as in sword-fighting as a physical security measure. I
would imagine it is a good deterrent, but don't expect to see it in the exam)

**Bollards:**

A bollard is a short verticle post made of steel and concrete, which makes it
more difficult for vehicles to run through a fence, a front entrance, or
otherwise be where a vehicle is not supposed to be.

**Lighting:**

Placing lighting around a building is a relatively inexpensive way to deter
threat actors. Threat actors will takr advantage of dark or shaded areas, so
extensive lighting is an effective deterrent. It should be places near
entrances and other locations where an intruder may try to gain access to a
building, and could be set to trigger via motion detectors.

**Security Guard:**

Guards are able to respond to potential incidents immediately, and their
presence can act as a deterrent.

**Video Surveillance:**

Video surveillance, also known as CCTV, involves cameras which whow their video
on screen to specified viewers, which can be monitored live on premises or from
an off-site location. Video surveillance footage is commonly saved for a
specific amount of time to be viewd at a later date if necessary.

**Access Badge:**

Access badges are physical cards which can be used to gain access to secure
locations or devices within a company. Badges may use magnetic striping,
radio-frequency identification (RFID), or near-field communication (NFC) for
authorisation. As well as a photo of the employee whose badge it is (to prevent
impersonation) badges can also provide additional information such as an
employee's department.

**Access Control Vestibule:**

An access control vestibule consists of two seperate doors (each of which
requires authorisation to open) with a chamber between them. A person enters
through the first set of doors with authorisation. The doors are then secured
behind them. The second door is only opened to the secure location after
authorisation. This works to prevent techniques like tailgating, as if the
person is unauthorised the second door will remain closed, locking the threat
actor in the middle chamber.

**Sensors:**

Sensors are another type of physical security control, which pick up on
abnormal occurences in the environment. There are various types of sensors,
including:
- Infrared sensors which detect changes in infrared light or heat rafiation to
identify abnormal activity. Infrared sensors are cheap and work well in small,
highly controlled areas.
- Pressure sensors detect changes in pressure (from a liquid or gas, etc.)
Pressure sensors are often used to identify if an object places on the sensor
has been disturbed or moved.
- Microwave sensors use a microwave signal to identify changes in a physical
space. The microwave sensor first sends out a microwave signal during standard
conditions and measures responses to create a baseline. If a change in response
is detected, the microwave sensor will alert. Microwave sensors are more
precise than infrared sensors and can detect movement through physical
obstacles.
- Ultrasonic sensors use sound waves above the audible spectrum to identify
movement in a space. These are commonly used as proximity sensors.

# Deception and Disruption Technology:

Deception and disruption are tactics that can be used to secure an enterprise
environment by capturing attackers or disrupting an attack.

Deception employs misleading environments to lure the attacker in order to
capture information about the attacker or attack. Disruption aims to disrupt an
attack before it can take hold.

**Honeypot:**

A honeypot is a decoy *server* that is designed to look appealing to a threat
actor. The server may have few to no security controls in place to allow a
threat actor access. Honeypots are used to trick the threat actor, keeping them
away from the corporate network while also collecting information about the
threat.

**Honeynet:**

A honeynet is a decoy network isolated from the corporate network. It simulates
the corporate network and is composed of multiple honeypots to further lure the
attacker into breaching the decoy network. Once in the honeynet, data is
collected on the threat actor that can shed light on the tools and methods used
to breach the network.

**Honeyfile:**

A honeyfile is a decoy file that is used to lure a threat actor. If the
honeyfile is accessed or transmitted, it indicated a potential breach of the
system.

**Honeytoken:**

A honeytoken is decoy data that is designed to attract and identify threat
actors. Once accessed or exfiltrated, the honeytoken is used to track and gain
information on the threat actor. Honeytokens may be placed in databases, files,
or directories.
