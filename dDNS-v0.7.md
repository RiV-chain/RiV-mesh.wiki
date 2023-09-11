# **Abstract**

Modern Internet technologies are actively evolving towards the
development of decentralized systems. A special place, in this sense, is
occupied by the Domain Name System (DNS). Existing implementations of
Decentralized Domain Name System (DDNS) in projects such as Emercoin
\[1\], Ethereum Name Service (ENS) \[2\] and Namecoin \[3\] have the
significant disadvantage of having to store a blockchain copy on each
validator node. This, in turn, negatively affects the ability to
distribute DDNS to a wide range of devices, especially mobile devices.
The purpose of this paper is to present a solution tailored DDNS for use
in [RiV-mesh](https://github.com/RiV-chain/RiV-mesh) network \[4\]. It
also describes a way to store DNS records using the Crypto Accumulator
\[5\] -- \[10\] to reduce the size of the stored data. RSA blockchain
protocol \[11\] is responsible for DDNS registration of domains and
validation. This approach in turn can be used for other implementations
as described in this paper.

# **Impact**

Following to decentralized paradigm we are aiming to achieve following
benefits for users:

-   Improved reliability

-   Enhanced security

-   Increased privacy

-   Decentralized control

-   Resistance to censorship

> These benefits contribute to a more robust and user-centric internet
> experience, empowering users with greater control over their online
> activities and access to information.

# **Routing**

According to the routing protocol, every peer registered in the network
must be identified in the spanning tree (ST). For this, version 0.4 uses
a public key. The ordering in ST is done by using the height of the
public key. Thus, each peer in ST is ranked according to this parameter.
The root peer always represents the highest public key. For protocol
compatibility, a similar ordering can be applied to the (Domain name
hash, public key) pair (2). Each mesh node can forward packets from
fc::/7 network to fd::/8 subnetwork if needed.

# **Domain Name Hash**

In the first implementation, domain name (DN) hashes are the 7 octets in
the RiV-mesh IPv6 address and leading the first byte which is always
equals 0xfc.

Hash: **xx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx** (1)

IPv6 address **fcxx:xxxx:xxxx:xxxx**:**xxxx:xxxx:****xxxx**:**xxxx** (2)

All IPv6 RiV-mesh addresses are obtained by calculating the Base37
encoding function of the DN.

# **DNS Lookup**

DN lookup does not require a network activity being done locally.

DN lookup steps:

1.  The client computes the DN hash as Base37 function of the string.

2.  The client appends 0xfc byte to the byte slice.

# **Subdomains Lookup**

The process of looking up subdomains is performed using standard
communication clients and DNS (Domain Name System). Additionally,
RiV-mesh introduces support for subnetworks, allowing addresses to be
assigned to specific subdomains. In the routing scenario depicted in
Figure 1, there are two peers, each associated with a distinct
subnetwork: fd01::/8 and fd02::/8. DNS1 (fc01::53) is responsible for
resolving subdomain lookup requests and responding with an IP address
from the range of fd01::/8 subnetwork..

# **Reverse IP Lookup**

Reverse IP resolution does require resolver to be operating on IPv6
RiV-mesh which the IP address is being resolved.

Reverse IP lookup steps:

1.  The lookup client sends a reverse look query to port 53

2.  The resolver responds with a domain which address corresponds to the
    IP

3.  The client follows DNS lookup steps and verifies for the resulting
    IP and query IP match.

4.  The client verifies the DN for its expiration date

5.  The client verifies the DN for a valid registration record.

# **Validation**

Each peer has to be validated with public key correctness using RSA
accumulator blockchain while establishing connection. Otherwise, session
creation has to be dropped.

# **Free domains**

In order to prevent network overload caused by unauthorized DNS
registrations, it is necessary to implement an algorithm that includes a
CAPTCHA validation step for each domain name (DN) registration request.
This step ensures that the registration process is not automated by
machines, referred to as dCAPTCHA. However, in a distributed
architecture, there arises a challenge of generating secure and
distributed random numbers (dRandom) that can be independently verified
by each participating party after a round of generation is completed.

# **Domain Registration**

The registering a DN is a decentralized application built on the RSA
blockchain. It provides a transparent and secure method for users to
register and manage DNs without relying on traditional centralized
domain registrars.

RSA blockchain is basis for a domain registration system where users can
claim ownership of DNs by interacting with the contract. The contract
stores and manages the ownership information of registered DNs, ensuring
that each name is unique and associated with a specific owner.

Following Smart Contracts should be implemented:

-   DN registration auction

-   DN transfer

-   DN update

# **Scope**

This topic includes scope of work for adapting RiV-mesh to new
requirements as follow:

1.  Development scope

    1.  RiV-mesh routing algorithm re-implementation for DN in ST

    2.  New node authentication changes accordingly to DN validation
        with RSA blockchain protocol interface

    3.  RSA blockchain implementation.

    4.  RiV-mesh app interface changes

    5.  RiV-mesh implementation for Android and iOS (Advanced)

    6.  Website changes

2.  Design scope

    1.  Desktop UI

    2.  Mobile UI (Advanced)

    3.  Website design

Following operating system will be supported:

Windows 8,10,11, MacOS, Ubuntu.

# **Milestones**

**Milestone 1**: prepare test network (RiV-mesh)

**Milestone 2**: development and test (in progress)

Development:

1.  Split ST and public key logic (RiV-mesh)

2.  DNS resolver (RiV-mesh)

3.  Mockup design for Desktops and Mobile platforms (RiV-mesh)

QA:

1.  Test plan writing (RiV-mesh).

2.  Collect performance metrics for current implementation (RiV-mesh)

3.  Requirement documentation testing (RiV-mesh, RSA blockchain)

Architecture:

1.  REST API adjustment (RiV-mesh)

2.  DN registration auction interface (RSA blockchain)

**Milestone 3**:

Development:

1.  Authentication stubs for DN. Unit tests (RiV-mesh)

2.  REST service updates (RiV-mesh)

3.  Desktop frontent changes (RiV-mesh)

4.  DN registration auction (RSA blockchain)

QA:

1.  Test plan execution. BAT

Architecture:

1.  Requirements draft document

**Milestone 4**:

Development:

1.  Node authentication by DN (RiV-mesh, RSA blockchain)

2.  DN registration (RiV-mesh)

QA:

1.  Node authentication by DN tests list.

Architecture:

1.  REST API adjustment (RiV-mesh)

2.  DN status interface (RSA blockchain)

**Milestone 5**:

Development:

1.  Build scripts for Windows, MacOS, Linux (RiV-mesh)

QA:

1.  Integration tests. DN registration.

Architecture:

1.  REST API document for all methods (RiV-mesh).

2.  DN update interface (RSA blockchain)

**Milestone 6**:

Development:

1.  Bug fixes upon QA feedback (RiV-mesh)

**Milestone 7**:

Development:

1.  Complete DN update (RSA blockchain)

2.  Desktop frontent changes (RiV-mesh)

3.  REST API changes (RiV-mesh)

QA: Regression tests

**Milestone 8**:

Development:

1.  Bug fixes upon QA feedback (RiV-mesh)

QA:

1.  Integration tests. DN update. Bug fixes.

**Milestone 9**:

Development:

1.  Desktop frontent changes (RiV-mesh)

2.  REST API changes (RiV-mesh)

QA:

1.  Regression tests. DN registration.

Architecture:

1.  DN transfer interface (RSA blockchain)

**Milestone 9**:

Development:

1.  Complete DN transfer smart contract (RSA blockchain)

QA:

2.  Regression tests. DN registration.

**Milestone 10**:

Development:

1.  Bugfixes, optimizations upon QA feedback.

QA: Performance tests.

**Milestone 11**:

1.  Desktop app presentation, DN registration, DN update, DN transfer

**Milestone 12**:

1.  Security audit.

2.  Website updates, builds publishing

3.  Advertising and Social Media Promotion

# **Budget projection**

**Team Members**:

-   2 Backend/Core Developers

-   1 Frontend Developer

-   2 Mobile developers (Advanced)

-   1 Designer (Advanced)

-   1 Architect

-   1 QA Engineer

**Monthly Compensation:**

-   Backend Developers: \$2,5k each

-   Frontend Developers: \$2,5k each

-   Mobile developers: \$2,5k each (Advanced)

-   Designer: \$5k (Advanced)

-   Architect: \$2,5k

-   QA Engineer: \$1,5k

**Project Timeline:**

-   Active Development: 3 months

-   QA Testing: 3 months

-   Deployment: 3 months

-   Design: 1 month

-   Advertising and Social Media Promotion: 1 month (Advanced)

**Budget Calculation:**

Developer Costs (3 months):

Backend Developers: 2 developers x (\$2,5k/month) x 3 months = \$15k

Frontend Developer: 1 developer x (\$2,5k/month) x 3 months = \$7.5k

Mobile Developers: 2 developers x (\$2,5k/month) x 3 months = \$15k
(Advanced)

Design: \$5k/month x 1 month = \$5k (Advanced)

Architect: \$2,5k/month x 3 months = \$7,5k

QA Engineer: \$1,5k/month x 3 months = \$4,5k

Deployment Costs (3 months) includes necessary equipment purchase,
office rent expenses = \$25k

Advertising and Social Media Promotion (1 month): \$10k (Advanced)

**Total Budget**:

Developer Costs: \$15k + \$7.5k + \$7.5k + \$4.5k = \$34.5k

Deployment Costs: \$25k

Total: \$59.5k

Advanced total: \$59.5k + \$15k + \$5k + \$10k = \$89.5k

# 

# **References**

\[1\] emercoin.com, "Use cases," *emercoin.com*, 2023.
https://emercoin.com/en/for-developers

\[2\] ENS, "Ethereum Name Service," 2023. https://ens.domains/

\[3\] Namecoin, "Namecoin," 2023. https://www.namecoin.org/

\[4\] RiV-mesh, "network" , 2023, https://rivchain.org,
<https://github.com/RiV-chain/RiV-mesh>

\[5\] J. Camenisch and A. Lysyanskaya, "Dynamic Accumulators and
Application to Efficient Revocation of Anonymous Credentials," *Advances
in Cryptology --- CRYPTO 2002*, vol. 2442, pp. 61--76, 2002, doi:
10.1007/3-540-45708-9_5.

\[6\] N. BariĆ and B. Pfitzmann, "Collision-Free Accumulators and
Fail-Stop Signature Schemes Without Trees," *Advances in Cryptology ---
EUROCRYPT '97*, vol. 1233, pp. 480--494, 1997, doi:
10.1007/3-540-69053-0_33.

\[7\] J. Benaloh and M. de Mare, "One-way Accumulators: A Decentralized
Alternative to Digital Signatures," *Advances in Cryptology ---
EUROCRYPT '93*, vol. 765, pp. 274--285, 1994, doi:
10.1007/3-540-48285-7_24.

\[8\] Wikipedia, "Accumulator (cryptography) - Wikipedia," 2023.
https://en.wikipedia.org/wiki/Accumulator\_(cryptography)

\[9\] M. T. Goodrich, R. Tamassia, and J. Hasić, "An Efficient Dynamic
and Distributed Cryptographic Accumulator," *International Conference on
Information Security*, vol. ISC 2002, pp. 372--388, Nov. 2001.
Available: https://www.researchgate.net/publication/2525441

\[10\] N. Fazio and A. Nicolosi, *Cryptographic Accumulators:
Definitions, Constructions and Applications*. 2002. Available:
<http://www.cs.nyu.edu/~fazio/research/publications/accumulators.pdf>

\[11\] Daniel Benarroch, Matteo Campanelli, Dario Fiore, Kobi Gurkan,
and Dimitris Kolonelos, Zero-Knowledge Proofs for Set Membership:
Efficient, Succinct, Modular\*, 2019,
<https://eprint.iacr.org/2019/1255.pdf>