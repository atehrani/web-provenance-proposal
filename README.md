# Establishing Publisher Trust for Web Applications

## A Proposal for Verifiable Provenance of Root Web Documents

**Author:** Abraham Tehrani  
**Version:** 0.1 Draft  
**Date:** December 2026

---

## Abstract

The modern web provides strong guarantees for origin authentication and transport security through [HTTPS/TLS](https://en.wikipedia.org/wiki/HTTPS). [Subresource Integrity (SRI)](https://en.wikipedia.org/wiki/Subresource_Integrity) further provides cryptographic integrity protections for JavaScript and stylesheet resources.

However, current web standards do not provide a standardized mechanism for cryptographically verifying the publisher of a root HTML document.

As software supply chain attacks continue to increase in frequency and sophistication, organizations require mechanisms to establish not only where content originated, but also who approved and published that content.

This paper proposes a publisher attestation model for web applications in which the root document acts as a cryptographically verifiable trust anchor for all executable assets loaded by the application.

---
## Table of Contents

1. [Introduction](#1-introduction)
2. [Problem Statement](#2-problem-statement)
3. [Existing Security Mechanisms](#3-existing-security-mechanisms)
   - [HTTPS / TLS](#31-https--tls)
   - [Subresource Integrity (SRI)](#32-subresource-integrity-sri)
   - [Content Security Policy (CSP)](#33-content-security-policy-csp)
   - [Signed HTTP Exchanges (SXG)](#34-signed-http-exchanges-sxg)
4. [Origin Trust Versus Publisher Trust](#4-origin-trust-versus-publisher-trust)
5. [Proposed Publisher Attestation Model](#5-proposed-publisher-attestation-model)
6. [Reference Architecture](#6-reference-architecture)
7. [Security Properties](#7-security-properties)
8. [Benefits for Supply Chain Security](#8-benefits-for-supply-chain-security)
9. [Relationship to Existing Initiatives](#9-relationship-to-existing-initiatives)
10. [Future Standardization Opportunities](#10-future-standardization-opportunities)
11. [Open Questions](#11-open-questions)
12. [Conclusion](#12-conclusion)

---
## 1. Introduction

The web has become one of the world's primary software delivery platforms. Increasingly, critical applications are deployed entirely through browsers, including healthcare systems, financial services, enterprise software, and government applications.

Modern browsers provide strong protections against network-based attacks through TLS and strong protections for downloaded resources through mechanisms such as Subresource Integrity (SRI).

However, there remains a significant gap in the web's trust model.

Current web standards provide mechanisms to verify:

- Where content originated
- Whether content was modified in transit
- Whether referenced assets were modified

Current web standards do **not** provide a mechanism to verify:

- Who approved the content
- Whether the content matches a published release
- Whether the deployed application can be independently verified at a later date

As software supply chain security becomes increasingly important, the distinction between **origin trust** and **publisher trust** becomes critical.

---

## 2. Problem Statement

Today's web trust model is primarily based on origin authentication.

When a browser accesses:

```text
https://portal.example.com
```

the user gains assurance that:

1. The server possesses the corresponding TLS private key.
2. Communications have not been modified in transit.
3. The content originated from the expected domain.

However, the browser does not gain assurance regarding:

- Which organization approved the content.
- Whether a deployment pipeline introduced unauthorized changes.
- Whether the content corresponds to a specific approved release.
- Whether the application can be independently verified years later.

In modern systems, content typically traverses a complex deployment pipeline:

```mermaid
flowchart TD

SRC["Source Repository"]
CI["CI/CD Pipeline"]
ART["Artifact Storage"]
CDN["CDN"]
WEB["Web Server"]
B["Browser"]

SRC --> CI
CI --> ART
ART --> CDN
CDN --> WEB
WEB --> B
```

The browser currently assumes successful delivery from the origin implies publisher approval.

This assumption becomes increasingly difficult to justify in modern supply chain threat models.

### Potential Supply Chain Attack Points

```mermaid
flowchart LR

SRC["Source Repository"]
BUILD["CI/CD Pipeline"]
STORE["Artifact Storage"]
CDN["CDN"]
WEB["Web Server"]
USER["Browser"]

SRC --> BUILD
BUILD --> STORE
STORE --> CDN
CDN --> WEB
WEB --> USER

ATTACK["Possible Compromise"]

ATTACK -.-> BUILD
ATTACK -.-> STORE
ATTACK -.-> CDN
ATTACK -.-> WEB
```
---

## 3. Existing Security Mechanisms

### 3.1 [HTTPS / TLS](https://en.wikipedia.org/wiki/HTTPS)

TLS provides:

- Origin authentication
- Transport integrity
- Confidentiality

TLS answers the question:

> Did this content come from this server?

TLS does not answer:

> Did the publisher approve this specific content?

---

### 3.2 [Subresource Integrity (SRI)](https://en.wikipedia.org/wiki/Subresource_Integrity)

SRI allows the browser to verify the integrity of downloaded resources.

Example:

```html
<script src="app.js" integrity="sha384-..."></script>
```

SRI provides strong guarantees that a resource matches an expected cryptographic hash.

SRI protects:

- JavaScript files
- Stylesheets
- Module resources

However, SRI does **not** establish trust in the document containing the integrity values.

If an attacker successfully modifies the root document, they may also modify the corresponding SRI hashes.

SRI therefore protects resource integrity but does not establish publisher provenance.

### SRI Coverage Model

```mermaid
flowchart TD

HTML["index.html"]
JS["app.js"]
CSS["site.css"]

HTML --> JS
HTML --> CSS

SRI["SRI Validation"]

SRI --> JS
SRI --> CSS

GAP["Root document is not protected by SRI"]

HTML -.-> GAP
```
---

### 3.3 [Content Security Policy (CSP)](https://en.wikipedia.org/wiki/Content_Security_Policy)

Content Security Policy provides valuable protections against:

- Script injection
- Cross-site scripting
- Unauthorized resource loading

However, CSP does not establish artifact provenance or publisher identity.

---

### 3.4 [Signed HTTP Exchanges (SXG)](https://developer.chrome.com/blog/signed-exchanges)

Signed HTTP Exchanges attempt to provide verifiable content delivery independent of transport.

While they provide useful capabilities, SXG primarily addresses content portability and origin attribution rather than publisher attestation of application releases.

---

## 4. Origin Trust Versus Publisher Trust

Origin trust and publisher trust solve different problems.

### Origin Trust

Origin trust answers:

- Did the content come from the expected domain?
- Was the content modified during transmission?

Example:

```mermaid
flowchart TD

B["Browser"]
TLS["HTTPS / TLS"]
O["Origin"]

B --> TLS
TLS --> O
```

### Publisher Trust

Publisher trust answers:

- Who approved this release?
- Can that approval be cryptographically verified?
- Can that verification be performed independently?
- Can the verification still be performed years later?

Example:

```mermaid
flowchart LR

subgraph Current["Current Web Model"]
    B1["Browser"]
    T1["HTTPS / TLS"]
    O1["Origin"]
    B1 --> T1 --> O1
end

subgraph Proposed["Publisher Trust Model"]
    PUB["Publisher"]
    SIG["Digital Signature"]
    APP["Application Release"]

    PUB --> SIG --> APP
end
```

Both trust models are important.

They address different threats and should be considered complementary rather than competing mechanisms.

---

## 5. Proposed Publisher Attestation Model

This proposal introduces a signed root document.

The root document becomes the trust anchor for the entire web application.

### Trust Chain

```mermaid
flowchart TD

CERT["Publisher Certificate"]
HTML["Signed Root Document<br/>index.html"]
SRI["Subresource Integrity Hashes"]
ASSETS["JavaScript & CSS Assets"]

CERT --> HTML
HTML --> SRI
SRI --> ASSETS
```

The root document establishes:

- Publisher identity
- Release approval
- Root document integrity

Subresource Integrity then establishes:

- Asset integrity
- Dependency integrity

Together they create a full chain of trust.

---

## 6. Reference Architecture

A practical implementation can be constructed using existing standards.

### Step 1: Sign the Root Document

```text
index.html
index.html.p7
```

The root document is digitally signed using a code-signing certificate.

Example:

```text
index.html
index.html.p7
```

### Step 2: Protect Application Assets with SRI

```html
<script type="module" src="/assets/index.js" integrity="sha384-..."></script>

<link rel="stylesheet" href="/assets/site.css" integrity="sha384-...">
```

### Step 3: Validate the Signature

The publisher signature can be independently verified.

Example:

```bash
openssl cms -verify -binary -inform DER -in index.html.p7 -content index.html -noverify
```

Expected result:

```text
CMS Verification successful
```

### Resulting Trust Chain

```mermaid
flowchart TD

ORG["Code-Signing Certificate"]
SIG["CMS / PKCS#7 Signature"]
HTML["index.html"]
SRI["SRI Hashes"]
JS["JavaScript Bundles"]
CSS["Stylesheets"]

ORG --> SIG
SIG --> HTML
HTML --> SRI
SRI --> JS
SRI --> CSS
```

---

## 7. Security Properties

```mermaid
flowchart LR

SIG["Publisher Signature"]
SRI["Subresource Integrity"]

SIG --> PROV["Provenance"]
SIG --> AUD["Auditability"]

SRI --> TAMP["Tamper Detection"]

PROV --> TRUST["Trusted Release"]
AUD --> TRUST
TAMP --> TRUST
```

### 7.1 Publisher Attribution

Organizations can demonstrate:

> This application was approved and released by us.

---

### 7.2 Tamper Detection

Modification of the root document invalidates the publisher signature.

Modification of JavaScript or stylesheet assets invalidates SRI validation.

Both modifications become detectable.

---

### 7.3 Independent Verification

Verification can be performed:

- During audits
- During incident investigations
- During release validation
- During regulatory reviews

without requiring access to internal infrastructure.

---

### 7.4 Long-Term Provenance

Years after deployment, an auditor may verify:

```mermaid
flowchart TD

AUD["Auditor"]

SIG["Publisher Signature"]
HTML["Root Document"]
SRI["SRI Hashes"]
ASSETS["Application Assets"]

AUD --> SIG
AUD --> HTML

SIG --> HTML
HTML --> SRI
SRI --> ASSETS
```

and independently determine:

- What was released
- Who approved it
- Whether the root document was modified
- Whether the expected assets match the released version

---

## 8. Benefits for Supply Chain Security

Publisher attestation provides meaningful protection against several modern risks.

### Unauthorized Deployment Modifications

A deployment pipeline may introduce unexpected changes.

Publisher signatures provide evidence that the delivered root document was approved.

---

### Build System Compromise

If a build system is compromised after release approval, signature validation can reveal discrepancies.

---

### Audit and Compliance Requirements

Organizations operating in regulated industries frequently require:

- Provenance
- Change accountability
- Independent verification

Publisher attestation provides cryptographic evidence supporting these requirements.

---

### Incident Response

Following a security event, investigators can independently determine:

- What was released
- Who approved it
- Whether artifacts were altered

---

## 9. Relationship to Existing Initiatives

This proposal complements existing technologies including:

- HTTPS/TLS
- Content Security Policy (CSP)
- Subresource Integrity (SRI)
- Signed HTTP Exchanges (SXG)
- Sigstore
- SLSA
- Software Bill of Materials (SBOM)
- In-Toto Attestations

The proposal focuses specifically on establishing browser-consumable publisher trust for root web documents.

---

## 10. Future Standardization Opportunities

Future browser standards could support automatic verification of publisher attestations.

Potential examples include:

```html
<link rel="publisher-attestation" href="index.html.sig">
```

or

```http
Publisher-Attestation: ...
```

The exact mechanism remains intentionally unspecified.

The objective of this proposal is not to prescribe a particular cryptographic format but rather to identify and address a gap in the current trust model of the web.

---

## 11. Open Questions

Several questions merit community discussion:

1. Should browsers validate publisher attestations automatically?
2. Should publisher trust be optional or enforceable?
3. How should attestation revocation be handled?
4. Should transparency logs be required?
5. Can existing ecosystems such as Sigstore be leveraged?
6. Should publisher attestation apply only to root documents or to all executable resources?

---

## 12. Conclusion

The web currently provides strong protections for:

- Origin authentication
- Transport integrity
- Asset integrity

The web does **not** currently provide a standardized mechanism for publisher verification of root application documents.

As supply chain security continues to evolve, organizations increasingly require assurances regarding not only where content originated, but who approved and released it.

Publisher attestation fills this gap.

A signed root document combined with existing Subresource Integrity protections creates a **verifiable chain of trust**:

```mermaid
flowchart LR

PT["Publisher Trust"]
OT["Origin Trust"]
AI["Asset Integrity"]

PT --> APP["Trusted Web Application"]
OT --> APP
AI --> APP
```

Such a model enables:

- Release provenance
- Independent verification
- Long-term auditability
- Improved supply chain transparency

while remaining compatible with existing web security standards and deployment practices.

The modern web has successfully standardized origin trust and asset integrity.

The next evolution of web trust should be publisher provenance.

Origin trust answers:

> Where did this content come from?

Publisher trust answers:

> Who approved this content?

For security-sensitive and regulated environments, both questions matter.
