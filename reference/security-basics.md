# Security basics: encryption, certificates, keys and tokens

Security and sovereignty conversations use a handful of words that nobody explains to new joiners. This page explains them in plain language, using everyday analogies, and says exactly how Landscape uses each one. Read it before [Lab 11](../labs/11-sovereign-airgapped-and-repos.md). You first meet certificates in [Lab 03](../labs/03-build-your-demo-server.md#step-8-create-the-first-administrator-web-browser).

> [!TIP]
> You don't need to understand the mathematics. You need to know **what each thing protects**, **who holds it** and **what to say about it**. For deep questions from a customer's cryptography team, send them the official docs: [*Cryptographic technology in Landscape*](https://ubuntu.com/landscape/docs/explanation/security/cryptographic-technology/) and [*Data handling*](https://ubuntu.com/landscape/docs/explanation/security/data-handling/).

---

## 1. Encryption: "in transit" and "at rest"

**Encryption** scrambles data so that only someone with the right **key** can read it. Without the key, it's gibberish.

| | Meaning | Analogy |
|---|---|---|
| **In transit** | Data is encrypted while it travels over a network. | A sealed envelope in the post: the postal workers move it, but they can't read it. |
| **At rest** | Data is encrypted while it's stored, on a disk or in a database. | A locked filing cabinet: someone who steals the cabinet still can't read the files without the key. |

**How Landscape handles it** (from the docs' [*Data handling*](https://ubuntu.com/landscape/docs/explanation/security/data-handling/) page):

| | Landscape SaaS | Self-hosted Landscape |
|---|---|---|
| **In transit** | Encrypted with HTTPS (TLS) | Encrypted with HTTPS (TLS) by default |
| **At rest** | Encrypted by Canonical with **AES-128** | **The customer's choice.** Landscape doesn't encrypt the database by default; the customer can add encryption with keys they own. |

## 2. AES-128

**AES** (Advanced Encryption Standard) is the most widely used encryption method in the world. Governments, banks and your phone all use it. **128** is the length of the key in bits: the longer the key, the more combinations an attacker would have to try. AES-128 is a strong, standard choice; AES-256 uses a longer key.

**Where it appears in Landscape:** Landscape SaaS encrypts stored data with AES-128.

🎤 *"In SaaS, your data is encrypted at rest with AES, the industry standard. If you self-host, you decide how it's encrypted at rest, and you hold those keys."*

> [!CAUTION]
> Don't debate key lengths with a customer's security architects. If they ask, say *"let me send you our cryptography documentation"*, and do.

## 3. Keys, and key pairs

A **key** is a secret value used to lock (encrypt) or prove something (sign). There are two families:

- **A shared secret:** the same secret is used to lock and unlock, like a house key. Anyone who has a copy can get in, so it must be kept secret.
- **A key pair:** two keys that belong together.
  - The **private key** stays secret with its owner.
  - The **public key** can be given to anyone.
  - The two keys have **fixed roles that only work in one direction**, and there are two separate uses:

| Use | How it works | Analogy |
|---|---|---|
| **Signing** (proving who made something, and that nobody changed it) | The owner **signs** with the **private** key; anyone **verifies** with the **public** key. | A wax seal: only the owner can make the mark, everyone can recognize it. |
| **Encrypting** (keeping something secret) | Anyone **locks** with the **public** key; only the owner **unlocks** with the **private** key. | A mailbox slot: anyone can drop a letter in, only the owner has the key to open it. |

It never works the other way round: a "signature" made with the public key proves nothing, because everyone has that key.

**Where Landscape fits:** repository mirroring (section 5) uses the **first row, signing**. Landscape signs your published software with your private key, and each machine checks it with your public key before installing. The packages themselves are **not encrypted**: the goal is to prove they're genuine and unaltered, not to hide them.\
If a package were to be altered in transit, the signature would become invalid, because a digital signature is a static cryptographic value generated at the exact moment of signing -- modifying the package breaks the link between the data and that signature. This would make verification fail.

**The signing analogy in full:** a king's wax seal. Only the king has the seal (the private key), but everyone in the kingdom knows what its mark looks like (the public key). If a letter carries an intact mark, people know it came from the king and that nobody **altered** it on the way. Note that a signature doesn't stop anyone **reading** the letter: keeping it secret is encryption's job.

## 4. TLS, HTTPS and certificates

**In one sentence:** **TLS** is what puts the padlock in your browser's address bar. It **encrypts** the connection, and it **proves you're talking to the real server**. (**HTTPS** is just web traffic protected by TLS.)

**One analogy for the whole section: a passport.**

| A passport… | A TLS certificate… |
|---|---|
| shows your name and photo. | shows the server's name and its **public key**. |
| is trusted because a government issued it. | is trusted because a **Certificate Authority (CA)** signed it: a public one like Let's Encrypt, or a company's own CA. |
| can be photocopied by anyone, but only you have the face that matches the photo. | can be copied by anyone, but only the real server has the matching **private key**. That's why the private key must never leave the server. |
| is refused if you printed it at home. | is not trusted if it's **self-signed** (the server signed it itself), so browsers show a warning. That's what you saw in Lab 03. |
| is only accepted from countries on border control's list. | is only trusted if its CA is on the device's **trust list**: public CAs come built in, and a company can add its own CA to its own devices. A hacker can create a CA, but it's on nobody's list. |

**Why is a private key needed if the CA already vouches for the certificate?** The CA confirms the certificate is genuine, but the certificate itself is public: every server hands it to every visitor, so anyone can copy it. On each connection, the server must also prove it holds the matching private key, which a copycat can't do. **CA = the ID is genuine; private key = the one showing it is its real owner.**

**And the private key still stays private:** the server never sends it. It uses the key to sign a fresh, random challenge from the browser and sends back only the result, which the browser checks with the public key. It's like proving you own the wax seal from section 3 by stamping a new letter in front of someone, without ever handing over the seal.

**Where it appears in Landscape:**
- The web portal, the APIs and the client-to-server traffic all use TLS.
- In Lab 04, copying `server.pem` onto each client added your lab server's self-signed certificate to that client's trust list.
- In production, someone installs a trusted certificate so there's no warning. Who does it depends on how Landscape is run:

| How Landscape is run | Who provides the trusted certificate |
|---|---|
| Landscape SaaS | Canonical |
| Azure Marketplace offering (Canonical operates it in the customer's Azure subscription) | Canonical, automatically |
| Managed Landscape | Not specified in the docs: confirm with the product team |
| Self-hosted | The customer's IT team, from their company's CA or Let's Encrypt. Airgapped servers normally use the company's CA, because Let's Encrypt must be able to reach the server over the Internet. |

🎤 *"Don't worry about that warning. My lab server issued its own certificate, so your browser has no trusted authority vouching for it, but the connection is still encrypted. In production, you'd install a certificate your browsers already trust, either from your company's own certificate authority or from a free public one like Let's Encrypt, and the warning goes away."*

## 5. Repository-signing keys (GPG keys)

When Landscape publishes a repository of software packages, it **signs** it with a **GPG private key**. GPG is a widely used tool for signing and encryption. Machines receive the matching **public key** (through a repository profile) and check the signature before installing anything. If a package was tampered with, or came from somewhere else, the check fails and the machine refuses it.

**Analogy:** the tamper-evident seal on a medicine bottle. If the seal is broken or missing, you don't take the medicine.

**Where it appears in Landscape:** repository mirroring (Lab 11, Parts H–J). On self-hosted Landscape, **the customer creates and holds the private key**. The docs advise using a **dedicated, new key**, storing it securely, and replacing it if it's ever compromised.

🎤 *"Every package your machines install is checked against your signature. Nothing gets in that you didn't sign."*

## 6. The login "hand stamp" and its secret ink -- JWT

**What it is:** when you log in to Landscape, it doesn't ask for your password again on every click. Instead, it gives your browser a digital pass that proves you've already logged in. Engineers call this pass a **token**.

**The analogy:** a hand stamp at a club. You show your ticket once at the door, they stamp your hand, and you can come and go all night. The stamp washes off by the next day, just as Landscape's pass expires after 24 hours.

**The secret:** the club uses a special ink that only it has, so nobody can stamp their own hand. Landscape does the same: it makes every pass with a secret that only the server knows, so nobody can make a fake one. If that "ink" were stolen, anyone could make passes, so it never leaves the server.

**Its name:** engineers call it the **token-signing secret**, because it's used to *sign* (stamp) *tokens* (passes). Unlike the key pairs in section 3, it's a single secret: the server both stamps the passes and checks them, so nobody else needs a key.

**Why it matters for sovereignty:** on self-hosted Landscape, this secret is created automatically on the customer's own server when Landscape is installed. Nobody else has it, including Canonical.

🎤 *"Your login sessions are protected by a secret that's created on your own server and never leaves it."*

<details>
<summary>For technical readers (you don't need this for a sales call)</summary>

The pass is a JSON Web Token (JWT), signed with HMAC SHA-256 using the token-signing secret. The secret is stored in the server's main configuration file, `/etc/landscape/service.conf` (the same file you read in Lab 03), as the `secret_token` setting (spelled `secret-token` before 26.04 LTS). By default this is a random 172-character value generated at installation; if a customer changes it, the docs recommend at least 64 characters, and passes made with the old value stop working. Source: official docs, [*Cryptographic technology in Landscape*](https://ubuntu.com/landscape/docs/explanation/security/cryptographic-technology/).
</details>

---

## Who holds what? (the sovereignty answer)

| Secret | What it protects | Self-hosted: who holds it? |
|---|---|---|
| TLS certificate and its private key | Proves the server is genuine; encrypts connections | The customer's IT team installs both on the server; the private key never leaves it |
| Repository-signing GPG key | Only approved, untampered software gets installed | The customer creates and stores it |
| Token-signing secret (the login "ink") | Nobody can fake a login pass | Generated at install, kept in the customer's server configuration |
| Encryption-at-rest keys (optional) | Stored data, if a disk or backup is stolen | The customer, if they enable it |

🎤 *"With self-hosted Landscape, every key that protects your environment is created and held inside your boundary, by your people."*

## ❓ Check yourself

<details>
<summary>1. What's the difference between encryption in transit and at rest?</summary>

In transit protects data while it travels over the network (like a sealed envelope); at rest protects stored data (like a locked filing cabinet).
</details>

<details>
<summary>2. Why did your browser warn you in Lab 03, even though the connection was encrypted?</summary>

The certificate was self-signed: the traffic was encrypted, but no trusted authority vouched for the server's identity.
</details>

<details>
<summary>3. A colleague asks: "If anyone can create a certificate authority, why can't a hacker just make one?" What do you answer?</summary>

They can make one, but nobody's devices trust it. Devices only trust CAs on their trust list: public CAs that ship with the operating system and browser, plus any CA a company's IT team deliberately adds to its own devices. A hacker would need admin access to your devices to add theirs.
</details>

<details>
<summary>4. In a repository-signing key pair, which key do machines receive, and why can't someone else sign packages?</summary>

Machines receive the public key, which can only verify. Signing needs the private key, which the customer keeps secret.
</details>

<details>
<summary>5. Could someone "sign" a package with the public key instead? Why or why not?</summary>

No, not usefully. The roles only work one way: the private key signs and the public key verifies. Everyone has the public key, so anything "signed" with it would prove nothing about who made it.
</details>

<details>
<summary>6. What would an attacker be able to do with Landscape's token-signing secret?</summary>

Make valid login passes (tokens) for any user, including admins, without knowing anyone's password. That's why it stays on the server and must be protected.
</details>

<details>
<summary>7. A customer asks: "Does Landscape encrypt our data at rest?" What do you answer?</summary>

On Landscape SaaS, yes: Canonical encrypts it with AES-128. On self-hosted, it's their choice: Landscape doesn't encrypt the database by default, and they can enable encryption with keys they own. Everything is encrypted in transit with TLS in both cases.
</details>

## 📚 Read more

- Official docs → [*Cryptographic technology in Landscape*](https://ubuntu.com/landscape/docs/explanation/security/cryptographic-technology/) (TLS, JWTs, password hashing, GPG, recommended settings)
- Official docs → [*Data handling*](https://ubuntu.com/landscape/docs/explanation/security/data-handling/) (in transit and at rest, SaaS vs. self-hosted)
- Official docs → [*Repository mirroring → GPG keys*](https://ubuntu.com/landscape/docs/explanation/features/repository-mirroring/#explanation-repo-mirroring-2604-gpg-keys) (how mirror and publication keys work)
- Official docs → [*How to harden your Landscape deployment → Secure your GPG keys*](https://ubuntu.com/landscape/docs/how-to-guides/security/harden-your-deployment/#secure-your-gpg-keys) (how to protect signing keys)
- Let's Encrypt (free, trusted certificates): <https://letsencrypt.org/how-it-works/>
