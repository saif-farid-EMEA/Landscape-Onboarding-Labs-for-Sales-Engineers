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

**TLS** (Transport Layer Security) is the technology behind the **padlock** in your browser's address bar. **HTTPS** is simply web traffic (HTTP) protected by TLS. TLS does two jobs:
1. **Encrypts** the traffic (encryption in transit).
2. **Proves the server is who it claims to be**, using a certificate.

A **TLS certificate** is a server's **digital ID card**. It contains the server's name and its public key, and it's **signed by a Certificate Authority (CA)** that browsers already trust, such as Let's Encrypt or a company's own internal CA.

**Analogy:** a passport. It's trusted because a government issued it, not because the person says who they are.

A **self-signed certificate** is an ID card you printed yourself. It still encrypts the traffic, but nobody trusted vouches for it, so browsers show a warning. That's exactly what you saw in Lab 03.

**Where it appears in Landscape:**
- The web portal, the APIs and the client-to-server traffic all use TLS.
- In your lab, Quickstart created a **self-signed** certificate. That's why the browser warned you, and why in Lab 04 you told each client to trust the server's certificate (`server.pem`).
- In production, the customer installs a certificate from **their own CA** or **Let's Encrypt**, so there's no warning. **The customer's admins supply it.**

🎤 *"Don't worry about that warning. My lab server issued its own certificate, so your browser has no trusted authority vouching for it, but the connection is still encrypted. In production, you'd install a certificate your browsers already trust, either from your company's own certificate authority or from a free public one like Let's Encrypt, and the warning goes away."*

## 5. Repository-signing keys (GPG keys)

When Landscape publishes a repository of software packages, it **signs** it with a **GPG private key**. GPG is a widely used tool for signing and encryption. Machines receive the matching **public key** (through a repository profile) and check the signature before installing anything. If a package was tampered with, or came from somewhere else, the check fails and the machine refuses it.

**Analogy:** the tamper-evident seal on a medicine bottle. If the seal is broken or missing, you don't take the medicine.

**Where it appears in Landscape:** repository mirroring (Lab 11, Parts H–J). On self-hosted Landscape, **the customer creates and holds the private key**. The docs advise using a **dedicated, new key**, storing it securely, and replacing it if it's ever compromised.

🎤 *"Every package your machines install is checked against your signature. Nothing gets in that you didn't sign."*

## 6. Your login pass, and the secret that protects it

**In one sentence:** after you log in, Landscape gives your browser a digital pass, and a secret kept on the server makes those passes impossible to forge.

**How it works, step by step:**

1. **You log in once** with your email and password (or your company's single sign-on).
2. **Landscape gives your browser a pass.** It says, in effect, *"this is Alice, and she logged in at 09:00"*. Your browser shows the pass with every click, so you don't have to retype your password. Technically, the pass is called a **token** (a **JWT**, or "JSON Web Token"). The pass is valid for **24 hours**, and admins can cancel passes earlier.
3. **Landscape stamps every pass it issues,** using a secret that only the server knows: the **token-signing secret**.
4. **Every time the pass comes back, Landscape checks the stamp.** If someone edits a pass (say, changes "Alice" to "admin") or makes one from scratch, they can't produce a valid stamp without the secret, so Landscape rejects it.

**Why one secret here, when section 3 used a key pair?** A key pair is for when **someone else** must check your signature: you keep the private key and give everyone the public key. Here, the **same server** both stamps and checks the passes. Nobody else ever needs to verify them, so a single secret is enough. It also means that anyone who got hold of that secret could make valid passes for **any** user. That's why it must never leave the server.

**Analogy:** a festival where the organizers stamp each wristband with a hologram that only their own machine can make, and their own staff check it at every gate. Fake wristbands are rejected at once. But a **stolen** real wristband still gets you in, which is why passes expire after 24 hours and can be cancelled.

**Where it lives:** on self-hosted Landscape, the secret is a long random value (172 characters) that's generated automatically during installation and stored in Landscape's configuration file on the server, on the **customer's own infrastructure**. Nobody at Canonical holds it. If the customer replaces it, the docs recommend at least 64 characters. Every pass stamped with the old secret then stops working, so everyone logs in again.

🎤 *"Login sessions are protected by a secret that's generated on your own server at installation and never leaves it."*

---

## Who holds what? (the sovereignty answer)

| Secret | What it protects | Self-hosted: who holds it? |
|---|---|---|
| TLS certificate (and its private key) | Encrypted connections; proves the server's identity | The customer's admins supply it |
| Repository-signing GPG key | Only approved, untampered software gets installed | The customer creates and stores it |
| Token-signing secret | Nobody can forge a login session | Generated at install, kept in the customer's server configuration |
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
<summary>3. In a repository-signing key pair, which key do machines receive, and why can't someone else sign packages?</summary>

Machines receive the public key, which can only verify. Signing needs the private key, which the customer keeps secret.
</details>

<details>
<summary>4. Could someone "sign" a package with the public key instead? Why or why not?</summary>

No, not usefully. The roles only work one way: the private key signs and the public key verifies. Everyone has the public key, so anything "signed" with it would prove nothing about who made it.
</details>

<details>
<summary>5. What would an attacker be able to do with Landscape's token-signing secret?</summary>

Make valid login passes (tokens) for any user, including admins, without knowing anyone's password. That's why it stays on the server and must be protected.
</details>

<details>
<summary>6. A customer asks: "Does Landscape encrypt our data at rest?" What do you answer?</summary>

On Landscape SaaS, yes: Canonical encrypts it with AES-128. On self-hosted, it's their choice: Landscape doesn't encrypt the database by default, and they can enable encryption with keys they own. Everything is encrypted in transit with TLS in both cases.
</details>

## 📚 Read more

- Official docs → *Cryptographic technology in Landscape* (TLS, JWTs, password hashing, GPG, recommended settings)
- Official docs → *Data handling* (in transit and at rest, SaaS vs. self-hosted)
- Official docs → *Explanation > GPG keys* and *How to harden your Landscape deployment → Secure your GPG keys*
- Let's Encrypt (free, trusted certificates): <https://letsencrypt.org/how-it-works/>
