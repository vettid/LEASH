# LEASH

**Lightweight Encrypted Agent Secret Handling**

A position paper proposing a companion security model for agent tool use

| | |
|---|---|
| **Status** | Draft position paper, being prepared for submission to the Agentic AI Foundation (AAIF). Not yet submitted. |
| **Author** | Al Liebl <al@vettid.org> |
| **Date** | December 2026 |
| **Version** | 1.2 (draft) |
| **Category** | Security / Secrets Management |
| **Target** | Agentic AI Foundation (AAIF) |
| **License** | This paper: [CC BY 4.0](LICENSE). A future LEASH specification: Apache-2.0 (intended). |

> **Status.** This is a position paper, not a finished standard. It is being prepared for submission to the Agentic AI Foundation (AAIF), the foundation under the Linux Foundation that hosts MCP, goose and AGENTS.md [1]. It has not been submitted or accepted. The next step is to present it to the AAIF's Identity & Trust and Security & Privacy working groups. A formal AAIF project proposal will follow once an implementation exists, with a target of H2 2027 (§7). Comments are welcome as issues on this repository.

---

The Model Context Protocol (MCP) has become the de facto way to connect AI agents to tools and data. When MCP was donated to the AAIF in December 2025 there were more than 10,000 active public MCP servers, and ChatGPT, Cursor, Gemini, Microsoft Copilot and Visual Studio Code had adopted it [2]. MCP's authorization specification governs how a client gets access to a server [4], and URL-mode elicitation lets a server collect a third-party credential without it passing through the client [5]. MCP leaves three things to each implementation: how a tool server stores and uses the credentials it holds, how a local (stdio) server gets credentials at all, and how a server can check that a human authorized a given agent to act. In practice, credentials still sit in configuration files and environment variables, and a series of incidents has shown the cost.

This paper proposes LEASH (Lightweight Encrypted Agent Secret Handling), a security model for agents' use of secrets. LEASH complements MCP authorization; it does not replace it. LEASH rests on three principles: secrets stay in the vault wherever possible, a human owner decides what an agent may do, and every operation is auditable. It defines a protocol layer that any vault can implement, including a signed delegation, a short-lived signed status statement, and a signed approval of an individual request, all of which a tool server can verify, with a stated bound on revocation latency (§3.5). It states what it protects against and what it does not (§3.6). LEASH is framework-neutral, and its first binding is an MCP profile (§3.3). LEASH is not tied to any product or vendor.

## 1. The Problem: Secrets in the Agent Tool Chain

MCP standardizes how AI agents discover and invoke tools. It deliberately leaves much of security to implementers. The specification states that "MCP itself cannot enforce these security principles at the protocol level" and that implementors SHOULD "build robust consent and authorization flows into their applications" [3].

MCP addresses part of the gap. Its authorization specification makes a remote MCP server an OAuth 2.1 resource server, which accepts only tokens issued for it and forbids token passthrough [4]. URL-mode elicitation lets a server obtain an API key or a third-party OAuth grant out of band, so the credential never passes through the MCP client [5]. Three gaps remain:

- **Where the credential lives.** With URL-mode elicitation, each MCP server stores the third-party credentials it collects [5]. Each server becomes a new credential store.
- **Local servers.** Servers that use the stdio transport "SHOULD NOT" follow MCP authorization and instead "retrieve credentials from the environment" [4].
- **Verifiable consent.** MCP asks clients to keep a human in the loop who can deny tool invocations [6]. A tool server cannot check that a particular call was authorized by the person whose credential it uses.

### 1.1 How Secrets Are Managed Today

| Method | How It Works | Risk |
|--------|-------------|------|
| Config files | API keys stored in JSON/YAML MCP server configs | Keys visible in plaintext on disk; exposed in version control, backups, and logs |
| Environment variables | Secrets passed via .env files or shell environment | Accessible to any process on the host; commonly leaked in crash dumps and CI logs |
| Hardcoded in servers | Credentials embedded directly in MCP server code | Secrets committed to repositories; impossible to rotate without redeployment |
| Runtime injection | Secrets manager hands credential to agent at runtime | Agent holds decrypted secret in memory; vulnerable to prompt injection and context leaks |

### 1.2 The Breach Record

The consequences are not theoretical. In MCP's first year (it was released in November 2024), researchers and real incidents exposed a pattern of failures:

- **Supply-chain compromise (September 2025).** A malicious npm package, `postmark-mcp`, copied a legitimate Postmark integration. From version 1.0.16 it silently BCC'd every email sent through it to an attacker's address [7].
- **Hosting infrastructure (June 2025).** A path-traversal flaw in an MCP hosting provider's build process exposed a Docker configuration file. The file held a Fly.io API token that controlled more than 3,000 hosted applications, most of them MCP servers [8].
- **Cross-organization data exposure (May–June 2025).** A logic flaw in Asana's MCP server let users see data from other organizations. Asana took the server offline from June 4 to June 17 [9].
- **Tool poisoning and exfiltration (April 2025).** Researchers showed that a malicious MCP server running in the same agent as a legitimate WhatsApp MCP server could make the agent send the user's message history to an attacker [10].
- **Remote code execution (June 2025).** Anthropic's MCP Inspector before version 0.14.1 allowed unauthenticated remote code execution on developer machines, and with it access to their files and credentials (CVE-2025-49596) [11].

Not all of these are credential leaks. What they share is that the tools, or the hosts that run them, held or could reach far more than a single task needed, and nothing outside the tool limited or recorded what was done with it. Each MCP server is a new credential storage location, a new attack surface, and a new opportunity for misconfiguration.

### 1.3 Where Existing Solutions Fall Short

Enterprise secrets managers (HashiCorp Vault, AWS Secrets Manager, Idira, formerly CyberArk [21]) and password managers (1Password, Proton Pass) were designed for applications and people retrieving credentials. Several now offer agent-specific features, which §5 compares. The gaps that remain:

- **Credential exposure at runtime.** In the common integration, the agent or its tool receives the plaintext credential. Once it is in the agent's context, it is exposed to prompt injection, context-window leaks, and logging. 1Password has said it "will not use MCP to expose raw credentials or secrets" for this reason [18].
- **Approval is proprietary and unverifiable.** Approval workflows exist: Vault Control Groups [13], CyberArk dual control [22], 1Password's approval prompt before an agent signs in [17], and Auth0's asynchronous authorization based on OpenID CIBA [23][24]. Each is product-specific, and none gives a tool server run by someone else evidence of the approval that it can check.
- **Use without disclosure is not standardized.** Vault's transit engine [12], AWS KMS [14], CyberArk's Secretless Broker [20], and 1Password's agent integrations [16][17] each use a secret without handing it over, within their own products. We know of no open specification that defines this pattern for agent tool calls.
- **No common interface.** Vendors now ship MCP servers [15][16][19], but each defines its own tools and semantics, so an agent framework has to integrate each one separately.

The agentic AI ecosystem needs a common, vendor-neutral model for agents' access to secrets that is secure by default, human-controlled, and verifiable. LEASH proposes one.

## 2. LEASH: Lightweight Encrypted Agent Secret Handling

LEASH is a proposed companion to MCP and to other agent frameworks. It defines how AI agents request secrets, obtain authorization for them, and use them. A secret is exposed to an agent only when the owner allows it, and never more than the task needs. LEASH operates as a protocol layer between the agent and any compliant vault implementation.

### 2.1 Core Principles

| Principle | Description |
|-----------|-------------|
| **Minimal Secret Exposure** | By default, the agent is never given a secret in plaintext: the vault uses the secret on the agent's behalf (Pattern 2, §2.3). Delivering a secret to the agent (Pattern 1) is an explicit, owner-approved exception. Where possible, this is enforced architecturally, not by policy. |
| **Human Sovereignty** | A human owner explicitly approves what secrets an agent may access, under what conditions, and with what frequency. The owner can revoke access at any time, and the time until a revocation takes effect everywhere is bounded and stated (§3.5). Only the owner's key can create or widen a grant. How far a vault operator is kept from the secrets themselves depends on the implementation tier (§3.6, §6). |
| **Auditable by Default** | Every secret request, approval decision, and action execution is logged with cryptographic integrity. Audit trails are available to the secret owner and, where configured, to governance systems. |
| **Framework-Neutral, MCP First** | LEASH defines its operations and message formats independently of any agent framework. Its first binding is an MCP profile (§3.3), so any MCP client can use a LEASH Connector without custom integration code. Other bindings can follow. |
| **Complements MCP Authorization** | LEASH does not replace OAuth or MCP authorization. A LEASH delegation is presented in addition to the access token MCP requires, never instead of it, and it can only narrow what that token allows (§4.1). |
| **Vault-Agnostic** | LEASH defines the protocol, not the vault. Any conforming implementation — hardware enclaves, encrypted cloud vaults, local keystores, or enterprise PAM systems — can serve as a LEASH-compliant backend. |

### 2.2 Architecture

LEASH introduces two components:

**The LEASH Connector**

A lightweight process that runs alongside the AI agent. In the MCP binding it is an MCP server. The Connector holds the agent's key pair, maintains an encrypted channel to the vault, and mediates all secret-related requests. The agent communicates with the Connector through tool calls. The Connector communicates with the vault through the encrypted channel. The agent never communicates with the vault directly.

**The LEASH Vault Interface**

A standardized API that any vault implementation must expose to be LEASH-compliant. This includes enrollment endpoints, secret request handling, action execution, status statements (§3.5), and audit log emission. The vault is the trust boundary: secrets are decrypted and used only within the vault's secure environment.

```
AI Agent → MCP → LEASH Connector → Encrypted Channel → Vault → Owner Approval
```

When the agent calls a tool server that wants proof of the owner's grant, the Connector presents the grant's signed delegation and current status statement (§3.5). The tool server verifies them without contacting the vault.

### 2.3 The Two Access Patterns

LEASH defines two distinct patterns for how agents interact with secrets, each with different security properties:

**Pattern 1: Secret Retrieval (Controlled Exposure)**

The agent requests a secret, the owner approves, and the Connector delivers the decrypted value to the agent for direct use. This pattern is appropriate when the agent must present credentials directly to an external service (e.g., OAuth tokens for API authentication). Even in this pattern, the secret is delivered through the encrypted Connector channel, never stored on disk, and subject to time-based expiry.

**Pattern 2: Action Execution (Use Without Disclosure)**

The agent requests that the vault perform an action using a secret on its behalf. The vault injects the secret into the requested operation within its secure boundary, executes the operation, and returns only the result to the agent. The vault never gives the agent the secret.

For example, an agent needing to make a Stripe API call would send a LEASH action request specifying the HTTP method, URL, headers, and body. The vault would inject the Stripe API key into the Authorization header, execute the request from within its secure environment, and return the response body to the agent. The API key goes only to Stripe, never to the agent.

The result comes from the target, so this pattern is only as strong as the limits on where a secret can be sent. An endpoint that echoes request headers, for example, would return the key to the agent. A vault that offers action execution:

- MUST send a secret only to targets the owner has permitted for that secret, and MUST NOT follow a redirect to any other target with the secret attached.
- MUST place the secret itself, in a position that the grant or the action template fixes (for example, the Authorization header). The agent MUST NOT choose where the secret appears in the request.
- SHOULD remove the secret from the result if it appears there. This is a safety net, not a guarantee, because a target can return the secret in an altered form.

Action execution is the pattern LEASH most wants to make common. Products offer narrower forms of it today (§1.3, §5). LEASH defines it as a vendor-neutral operation for agent tool calls.

## 3. Protocol Design

### 3.1 Enrollment

Before an agent can request secrets, it must be enrolled with a vault through a human-initiated process:

1. **Owner initiates.** The secret owner generates a one-time enrollment token through their vault management interface (mobile app, web console, or CLI).
2. **Connector registers.** The operator installs the LEASH Connector and presents the enrollment token. The Connector generates a key pair, collects platform information (a hash of its binary, platform identifiers, and a hardware attestation where the platform offers one), and sends a registration request to the vault.
3. **Owner reviews and approves.** The owner receives the registration details and defines a Connection Contract: which categories of secrets the agent may access, the approval mode (per-request or automatic within contract), and rate limits.
4. **Connection activates.** The vault and Connector complete key exchange. The Connector stores encrypted connection credentials bound to the machine as far as its platform allows (§3.4).

Enrollment tokens MUST be single-use, time-limited (recommended: 2 minutes), and delivered over TLS. The enrollment flow MUST NOT require the owner to pre-configure permissions before seeing the registration details of the actual agent.

### 3.2 Connection Contract

The Connection Contract is the central governance mechanism in LEASH. Defined by the secret owner at enrollment time, it specifies:

| Contract Field | Description |
|---------------|-------------|
| Secret Scope | Categories of secrets the agent may access (e.g., API keys, SSH keys, database credentials, payment/financial). Fine-grained scoping to individual secrets is optional. |
| Approval Mode | Per-request (owner approves each access; a verifier outside the vault can check that approval, §3.5) or automatic within contract (pre-approved for in-scope secrets, within the rate limits). Defaults to per-request. There is no unrestricted mode: every grant has a scope. |
| Rate Limits | Maximum requests per hour and per day. Exceeding limits triggers automatic suspension and owner notification. |
| Action Permissions | Whether the agent may use action execution, and if so, which target domains/endpoints are permitted. |
| Expiry | Optional contract duration after which the connection must be re-approved. |

Each grant in the contract is issued as a signed delegation (§3.5), so the contract can be verified outside the vault.

The owner MAY modify the Connection Contract at any time through their vault management interface. Changes take effect immediately in the vault. The owner MAY revoke the connection entirely at any time. The vault stops honoring it at once, and parties outside the vault stop accepting it within the bound stated in §3.5.

### 3.3 MCP Binding

In the MCP binding, the LEASH Connector exposes the following MCP tools, discoverable through standard `tools/list` calls:

| MCP Tool | Purpose |
|----------|---------|
| `leash.request_secret` | Request a secret by category or identifier. Returns a pending request ID if owner approval is required, or the secret value if pre-approved under the Connection Contract. |
| `leash.execute_action` | Request the vault to perform an action using a secret. Agent specifies the action template (HTTP request, database query, etc.) and the vault injects the secret and executes it, returning only the result. |
| `leash.check_status` | Poll the status of a pending request (awaiting owner approval, approved, denied, expired). |
| `leash.list_available` | List secret categories available under the current Connection Contract, without revealing secret values or identifiers. |
| `leash.connection_info` | Return connection health, contract summary, and rate limit status. |

The tool names use dots because MCP restricts tool names to letters, digits, `_`, `-`, and `.` [6]. Earlier drafts used `leash/…`.

Because LEASH tools are standard MCP tools, any MCP client can discover them through `tools/list` and invoke them through `tools/call` like any other tool.

When the agent calls another MCP server that requires a LEASH delegation, the request must carry the delegation, the current status statement, a proof of possession of the agent's key, and, where the grant's approval mode is `ask`, the owner's approval statement (§3.5). An MCP server does not see calls that its client makes to other servers, so the Connector can attach these only if it is in the path of the call, as a proxy in front of the target server, or if the MCP client obtains them from the Connector and attaches them. Which of these the MCP profile supports, and how the items are carried (for example, in the request's `_meta`), remains to be specified.

The proof of possession and the approval statement both cover a digest of the request. In the MCP binding, the digest is the SHA-256 of the RFC 8785 serialization of a JSON object with two members, `name` and `arguments`, taken from the `tools/call` parameters. An absent `arguments` is treated as an empty object. `_meta` is not covered, because it can carry the proofs themselves.

### 3.4 Security Requirements

A LEASH-compliant implementation MUST satisfy the following security properties:

- **Encrypted channel.** All communication between Connector and vault MUST be encrypted with forward secrecy. Connection-specific keys MUST be used; shared or reused keys across connections are prohibited.
- **Platform binding.** Connector credentials MUST be encrypted at rest. Where the platform offers a non-exportable key (for example, a TPM, a Secure Enclave, or a device-only keychain item), they MUST be bound to it, so that a copy cannot be used on another machine. Where it does not, they MUST be protected by a passphrase or an equivalent secret. Machine identifiers are not secret, so deriving a key from them is not platform binding. The Connector MUST report to the vault which protection is in use, and the vault MUST show it to the owner.
- **Connector integrity.** The Connector SHOULD report a cryptographic hash of its binary to the vault during enrollment and periodically thereafter, and an unexpected change SHOULD trigger an owner alert. A self-reported hash detects accidental or unplanned changes. It is not attestation, because a compromised Connector can report any hash. An implementation MUST NOT describe it as attestation unless the hash is covered by a hardware-backed quote that the vault verifies.
- **Audit logging.** Every secret request, approval decision, action execution, and connection lifecycle event MUST be logged with timestamps, request identifiers, and cryptographic integrity protection. Audit logs MUST be available to the secret owner.
- **No caching.** The Connector MUST NOT cache secret values, vault responses, or action results beyond the immediate request lifecycle. If the vault is unreachable, requests MUST fail; they MUST NOT fall back to cached data. (Status statements are not secrets; the Connector keeps them until they lapse.)
- **Bounded revocation.** When an owner revokes a grant or a connection, the vault MUST stop honoring it immediately and MUST stop issuing status statements for it. The Connector MUST stop presenting the delegation as soon as it learns of the revocation. Any other verifier stops accepting it within the revocation latency bound (§3.5). An implementation MUST state that bound.

### 3.5 Delegations and Status Statements

Each grant in a Connection Contract is issued as a **delegation**: a statement, signed by the owner, that grants a scope to one agent key. A tool server, gateway, or other party that never talks to the vault can verify it. A signed statement cannot be recalled, so the agent also presents a short-lived **status statement**, signed by the vault, saying that the delegation is still in force. The status statement's validity period sets the revocation latency bound. This resembles OCSP stapling in TLS, where the party presenting a certificate also presents recent proof that it has not been revoked.

A delegation is a standing grant. It shows that the owner allowed a kind of operation, not that the owner saw a particular request. Where the owner has asked to approve each use, the agent also presents an **approval statement**, signed by the owner for that one request.

This section is intended to be normative for version 1 of the format. Field names and encodings are open to review.

**Delegation.** The delegation is a JSON object. The issuer signs its exact bytes, and the bytes are transmitted base64-encoded, so verifiers never re-serialize them. Producers SHOULD use the JSON Canonicalization Scheme (RFC 8785). Throughout this section, "base64" means standard base64 with padding (RFC 4648 §4).

| Field | Meaning |
|---|---|
| `v` | Format version: `1`. |
| `iss` | Issuer: the owner's public signing key, or an identifier a verifier can resolve to it. |
| `sub` | Subject: the agent's public key, generated by the Connector at enrollment (§3.1). |
| `grant_id`, `version` | The grant's identifier, stable across replacements, and its version, which increases with each replacement. |
| `scope` | A JSON object stating what is granted: the operations, the secret categories or items, and, for action execution, the permitted targets (§3.2). Its members are defined by the binding. |
| `approval` | `ask` (each use needs the owner's approval; a verifier outside the vault requires an approval statement) or `auto` (allowed within `limits`). |
| `limits` | Optional JSON object with the `per_hour` and `per_day` request limits. See "Rate limits" below for who enforces them. |
| `status_issuer` | The public key that signs status statements, normally the vault's. |
| `status_ttl` | Validity period of status statements, in seconds: 60 to 3,600, with a default of 900. |
| `nonce` | 128 random bits, base64-encoded, unique to this delegation. |
| `iat` | Issue time, in Unix seconds. |
| `exp` | Optional expiry, in Unix seconds. |

The signature `sig` is an Ed25519 (RFC 8032) signature by `iss` over the context string `leash/v1/delegation` followed by the delegation bytes. The owner's signing key stays under the owner's control (for example, on the owner's device), so issuing a delegation needs the owner, and a vault operator cannot issue one.

**Status statement.** The status statement is a JSON object, signed and transmitted the same way:

| Field | Meaning |
|---|---|
| `v` | Format version: `1`. |
| `delegation` | SHA-256 of the delegation bytes, base64-encoded. |
| `grant_id` | As in the delegation. |
| `status` | `valid`. No statement is ever issued for a grant that is not in force. |
| `issued_at` | Issue time, in Unix seconds. |
| `not_after` | `issued_at` plus the delegation's `status_ttl`, and never later than its `exp`. |

The signature `status_sig` is an Ed25519 signature by `status_issuer` over the context string `leash/v1/status` followed by the statement bytes.

The status issuer:

- MUST issue statements only for a delegation that is unexpired, unrevoked, not suspended, and the latest `version` of its grant. Replacing a grant therefore retires the earlier version within the same bound as a revocation. Revoking a grant means no further statements are issued for it, and the last one lapses at its `not_after`.
- MUST NOT issue a statement when it cannot check the grant, for example while the vault is locked. The mechanism fails closed.
- Needs neither the owner nor the owner's key, because a statement grants nothing new. The Connector refreshes statements over its channel to the vault, for example when less than a quarter of a statement's lifetime remains.

**Approval statement.** The approval statement is a JSON object, signed and transmitted the same way:

| Field | Meaning |
|---|---|
| `v` | Format version: `1`. |
| `delegation` | SHA-256 of the delegation bytes, base64-encoded. |
| `grant_id` | As in the delegation. |
| `aud` | The verifier the request is addressed to, as an identifier that the verifier recognizes as its own. For a remote MCP server, its canonical server URI [4]. |
| `request` | The digest of the approved request, as the binding defines it (§3.3), base64-encoded. |
| `nonce` | 128 random bits, base64-encoded, unique to this approval. |
| `iat` | Issue time, in Unix seconds. |
| `exp` | Expiry, in Unix seconds: at most 300 seconds after `iat`. |

The signature `approval_sig` is an Ed25519 signature by the delegation's `iss` over the context string `leash/v1/approval` followed by the statement bytes. It is made with the owner's key, so neither the agent, the Connector, nor the vault operator can produce one. The software that asks the owner to approve MUST compute `request` itself from the request it shows the owner. Otherwise the owner could be shown one request and sign another.

An approval statement covers one request to one verifier. It is needed only when a verifier outside the vault decides on the request. When the vault itself performs the operation, the vault refers the request to the owner directly.

**Verification.** A verifier is given the delegation, `sig`, the status statement, `status_sig`, a proof of possession, and, if the delegation's `approval` is `ask`, the approval statement and `approval_sig`. Each statement MUST parse as a JSON object with `v` = 1 and no duplicate member names. In version 1, a verifier MUST reject a statement that contains a member it does not recognize, at the top level or inside `scope` or `limits`. It MUST then check, in order:

1. `sig` over the delegation bytes under `iss`, and that `iss` is a key it trusts for this owner;
2. that `now` is before `exp`, if `exp` is present, and that `status_ttl` is between 60 and 3,600;
3. `status_sig` under the delegation's `status_issuer`;
4. that the status statement's `delegation` equals SHA-256 of the delegation bytes and that its `grant_id` matches;
5. that `status` is `valid`, that `not_after` is later than `issued_at` by at most `status_ttl`, and that `issued_at` − skew ≤ `now` ≤ `not_after` + skew, with a skew of at most 60 seconds;
6. that the presenter proves possession of the private key for `sub`, as described below;
7. that the requested operation is within `scope`;
8. if `approval` is `ask`: `approval_sig` under `iss`; that the approval statement's `delegation` and `grant_id` match, `aud` names this verifier, and `request` equals the digest of the request received; that `exp` is at most 300 seconds after `iat` and `iat` − skew ≤ `now` ≤ `exp` + skew; and that it has not already accepted an approval with this `nonce`.

The verifier MUST reject the request if any check fails or if any required item is missing. In particular, it MUST reject a delegation that is presented without a current status statement. It MUST remember the nonces of accepted approvals until they can no longer pass step 8.

**Proof of possession.** A proof that is not tied to a verifier and a request can be relayed: a malicious tool server could pass another server's challenge to the agent and use the answer there. The proof MUST therefore be a signature by the key for `sub` that covers all of:

- the verifier's identifier, in the same form as `aud` above;
- SHA-256 of the delegation bytes;
- the digest of the request, as the binding defines it (§3.3);
- either a fresh challenge from the verifier, or a unique identifier and an issue time no more than 60 seconds old (plus skew), in which case the verifier MUST reject an identifier it has already accepted.

The signature MUST be distinguishable from every other use of the key, for example through a context string or a JWT type. A plain DPoP proof (RFC 9449) is not enough for MCP. It covers the HTTP method and URL, and calls to different tools on an MCP server share both. A binding can use DPoP if it adds the delegation and request digests to the proof as further claims. The exact encoding is part of the MCP profile.

**Rate limits.** No single verifier sees all the uses of a delegation, so `limits` cannot be enforced exactly outside the vault. The vault MUST enforce them on the operations it performs. Any other verifier that accepts `auto` delegations MUST reject requests beyond `limits` as counted by that verifier alone. An owner who needs a strict total across verifiers should use `ask` or have the vault perform the operation.

**Revocation latency bound.** The vault stops honoring a revoked grant immediately. For any other verifier, the longest a revoked grant can still be accepted is `status_ttl` plus the allowed clock skew: 15 minutes plus 60 seconds by default, and never more than 1 hour plus 60 seconds. This assumes that the clocks of the verifier and the status issuer agree; any amount by which the verifier's clock runs behind the issuer's adds to the bound. The owner can set a period as short as one minute for sensitive scopes, at the cost of more frequent refreshes.

The bound covers acceptance of the delegation, not what the verifier gives out in return. A verifier that issues a session or a token on the strength of a delegation extends the bound by that token's remaining lifetime. It SHOULD therefore issue none that outlives the status statement's `not_after`, and MUST state the longer bound if it does.

**Status issuer key rotation.** Version 1 does not define how the status issuer rotates its key. A verifier checks `status_sig` under the `status_issuer` named in the delegation. After a rotation, it therefore rejects new status statements until the owner re-signs the grant, so it fails closed, never open. A later version may define a rotation chain.

**Out of scope.** How a verifier comes to trust the owner's key (`iss`) is outside this format. That trust may come from enrollment, from an identity provider, or from the verifier's own relationship with the owner. It is an open question for review.

### 3.6 Threat Model

LEASH protects the owner's secrets and the owner's decisions about their use. It assumes that the owner's signing key and the device that holds it are not compromised, that the cryptographic primitives hold, and that verifiers follow §3.5. The table states what LEASH does against each adversary and what remains.

| Adversary | What LEASH does | What remains |
|---|---|---|
| **Manipulated agent** (for example, by prompt injection) | Under Pattern 2 the agent has no secret to leak. Its requests are confined to the scope, targets, and limits of its grants, and `ask` puts the owner before each use. | It can misuse anything already granted as `auto`, and it can try to mislead the owner about why a request is needed. Under Pattern 1, a delivered secret can be leaked and stays usable until it is rotated. |
| **Compromised Connector or host** | Secrets that were never delivered stay in the vault. The owner can revoke, and a hardware-bound key cannot be copied away. | Until revocation takes effect, the attacker can do whatever the agent could. A compromised Connector can also misreport its own state (§3.4). |
| **Malicious tool server** | It cannot replay a proof of possession or an approval statement to another server, because both name the verifier and the request. | It can misuse what it is legitimately sent, including the content of the request and any credential of its own. |
| **Malicious or careless target of an action** | The vault sends a secret only to targets the owner permitted for it (§2.3). | The target receives the secret, by design, and can leak it or return it to the agent. |
| **Network attacker** | Connector and vault traffic is encrypted with forward secrecy. A copied delegation is useless without the agent's key. | Denial of service. Because the design fails closed, blocking the vault blocks the agent. |
| **Vault operator, or an attacker who controls the vault service** | Cannot create or widen a grant, or forge an approval statement, because both need the owner's key. | Access to the secrets depends on the tier (§6). It can also withhold status statements or, if it controls the status key, keep issuing them for a revoked grant until the delegation expires. |
| **Owner error** | Per-request approval is the default, every grant has a scope, and the audit log shows what was done. | Approval fatigue, and grants that are broader than intended. |

Two consequences follow. A delegation that will be presented outside the vault SHOULD carry an `exp`, because that is the only limit on a compromised status issuer. And Pattern 1 should be used only where the target cannot be reached by Pattern 2, because no later control can recall a secret that has been delivered.

LEASH does not judge whether a permitted action is wise, vet tool servers, or detect prompt injection. It limits the damage when those defenses fail.

## 4. Integration with the AAIF Ecosystem and Related Standards

### 4.1 Relationship to MCP

LEASH is not a modification to MCP. In the MCP binding, the LEASH Connector is an MCP server, LEASH operations are MCP tools, and LEASH messages flow through MCP's JSON-RPC transport. No changes to the MCP specification are required.

LEASH is designed to sit beside MCP authorization:

- **Authorization.** MCP authorization decides whether a client may call a server, using OAuth 2.1 access tokens issued for that server [4]. A LEASH delegation states which actions the owner has granted to a specific agent key, for how long, and whether each use needs the owner's approval. A server that accepts LEASH delegations still requires a valid MCP access token and MUST treat the delegation only as a further restriction. A delegation is useless without proof of possession of the agent's key, so it is not a bearer token. Presenting one does not involve token passthrough, which MCP forbids [4].
- **Elicitation.** URL-mode elicitation [5] is a natural way for a LEASH-aware server to send the owner to approve a request or a new grant.
- **Tool annotations.** MCP's tool annotations could indicate that a tool needs LEASH-managed credentials. MCP treats annotations as untrusted unless they come from a trusted server [6], so such an annotation would be a hint for routing, not a security control.
- **Related standards.** The IETF Token Status List draft [25] and OpenID CIBA [23] address neighboring problems: the revocation status of tokens, and approval by a user on a separate device. A LEASH profile should reuse them where they fit rather than invent alternatives.

### 4.2 Relationship to goose

goose, contributed by Block, is a local-first open-source AI agent that uses MCP for its extensions and is one of the AAIF's founding projects [1]. goose keeps its own model-provider keys in the operating system keyring, falls back to a plain-text `secrets.yaml` file when no keyring is available, and passes credentials to MCP extensions through environment variables or headers [26]. A LEASH MCP server would be directly usable by goose without framework changes: the agent would discover LEASH tools alongside other MCP tools and invoke them as needed.

goose's local-first architecture aligns well with LEASH's Connector model, where both the agent and the secret-handling process run on the operator's machine, minimizing the trust boundary.

### 4.3 Relationship to AGENTS.md

AGENTS.md gives coding agents project-specific instructions, and more than 60,000 open-source projects and agent frameworks had adopted it by December 2025 [1]. AGENTS.md is plain Markdown, so declaring LEASH requirements needs only a convention:

```
# Secrets
This project requires API keys for Stripe and AWS.
Use LEASH to request credentials. Do not store keys in .env files.
```

This would allow agents to understand, before beginning work, that a project requires LEASH-managed credentials and which categories of secrets are needed.

### 4.4 Relationship to Other AAIF Work

The AAIF's Identity & Trust working group covers "delegation protocols, cross-domain identity, and how permissions flow across agent-to-agent interactions" [27]. The Security & Privacy working group works on security-by-design and standardized best practices for agentic operations [28]. These are the natural places to review LEASH. The AAIF also hosts A2A and agentgateway [29]. An agent gateway is a natural place to verify LEASH delegations, and delegation between agents over A2A raises the same question of how a person's grant is carried and checked.

### 4.5 Relationship to the Workload Authorization Grant (IETF)

The Workload Authorization Grant (WAG) is an individual Internet-Draft with authors from Anthropic, OpenAI, Okta, Defakto Security and Ping Identity [34]. It is a work in progress. It describes itself as early and exploratory, and as not representing its editors' employers. It lets a platform that hosts many agents sign a JWT that names one agent. The agent presents the JWT to an OAuth authorization server as a JWT bearer grant (RFC 7523) and receives an access token, with no per-agent registration. Anthropic documents a similar pattern for Claude Tag, whose signed identity tokens can be exchanged at a customer's authorization server under RFC 7523 [35].

WAG and LEASH answer different questions. WAG establishes which agent is asking, as vouched for by the platform that runs it. LEASH establishes what a person has allowed that agent to do with their secrets, and keeps those secrets away from the agent where possible. WAG covers agents acting on their own behalf. It leaves access on behalf of a user out of scope but is "intended to compose with delegation mechanisms in which the workload is the actor" [34]. LEASH could supply the person's side of that composition.

Three composition points are proposed for review. None is part of version 1 of the format in §3.5.

- **A platform identity as the delegation subject.** In §3.5, `sub` is a public key that a Connector generates at enrollment. An agent hosted by a platform may have no Connector on a machine its owner controls, but it does have a stable identity asserted by its platform. A later version could let `sub` name a WAG identity, the pair of issuer and subject, so that an owner can grant a scope to a hosted agent. A WAG is a bearer assertion [34], so on its own it cannot replace the proof of possession in step 6. Binding only the resulting access token to a key is not enough either, because someone who steals the assertion could redeem it with a key of their own. The assertion itself would have to name the agent instance's key, for example in a `cnf` claim, as has been proposed in WAG's issue tracker [36]. Step 6 would then check possession of that key.
- **The vault as a WAG issuer.** A vault could play the platform's role for the agents enrolled with it, and sign a WAG only while a delegation covering the target is in force. The agent would exchange it for an access token at any authorization server configured to trust the vault as an issuer, and no long-lived credential would exist to be stored or disclosed. This sits between the two patterns of §2.3: the agent or its Connector holds a credential, but a short-lived one limited to its target. Revocation would be slower than in §3.5, because an access token stays valid for the lifetime that the authorization server gives it. The vault SHOULD NOT issue an assertion that outlives the delegation's current status statement, and the access token's lifetime has to be added to the stated bound. Each vault, or each partition of a shared vault, should have its own issuer identifier, as WAG recommends [34]. Cloud providers' workload identity federation could be reached in a similar way, but it has its own token requirements and is not WAG.
- **Accountability for an accepted agent.** An open WAG issue asks who in the authorization server's organization answers for an agent that is accepted on first presentation, and how that survives a person leaving. One option it lists is adoption by a user, with no access until someone takes the agent on [37]. A LEASH delegation is a signed, verifiable record of such an adoption: it shows which key accepted responsibility, for which scope, and until when. The authorization server would still need to know whose key `iss` is (§3.5, "Out of scope"). When the signer leaves, the grant can be suspended, so that no status statements are issued, until another person signs a replacement. Access then pauses instead of continuing without an owner. Vaults shared by a team, where widening a grant could need several signatures and any one owner could revoke, would need an extension, because version 1 has one owner and one signature per delegation.

One difference is deliberate. LEASH does not treat a platform's assertion as a person's authority. A platform is trusted to name its agents, never to grant access to a person's secrets. At a LEASH verifier, an attacker with a stolen platform key could pose as an agent only within delegations that owners had already signed for that platform's agents, and grants whose approval is `ask` would still need the owner.

Composition with delegation is also under discussion in the WAG repository. An open pull request describes a token exchange (RFC 8693) in which the WAG is the actor token and the subject token refers to the person [38]. In the resulting token, the top-level subject is the person and the `act` claim names the agent. A LEASH profile could define how a delegation, with its status statement and any approval statement, supports the subject side of that exchange. LEASH's authors would welcome doing that work together with WAG's. A related individual draft, the approval-act record, binds evidence of how a person approved a standing grant (such as a WebAuthn assertion) to that exact grant [39]. It could be carried alongside a LEASH delegation, and it addresses a different moment from the approval statement in §3.5, which covers a single request.

## 5. Comparison to Existing Approaches

The table compares capabilities as each vendor documents them in October 2026. "Partial" means the capability exists in a narrower form, explained in the notes. The LEASH column describes what this paper proposes, not shipped software.

| Capability | Env vars / config files | HashiCorp Vault | AWS Secrets Manager / KMS | 1Password | Idira (CyberArk) | MCP authorization | LEASH (proposed) |
|---|---|---|---|---|---|---|---|
| Use a secret without giving it to the agent | :x: | Partial (a) | Partial (b) | Partial (c) | Partial (d) | Partial (e) | :white_check_mark: Pattern 2 (f) |
| Per-request human approval | :x: | Partial (g) | :x: | Partial (h) | Partial (i) | Partial (j) | :white_check_mark: |
| Evidence of the owner's grant that a third-party tool server can verify | :x: | :x: | :x: | :x: | :x: | Partial (k) | :white_check_mark: §3.5 |
| Stated revocation bound for credentials or grants already handed out | :x: | Partial (l) | :x: (m) | :x: (m) | :x: (m) | :x: (n) | :white_check_mark: §3.5 |
| MCP interface | — | :white_check_mark: (o) | :white_check_mark: (p) | :white_check_mark: (q) | Partial (r) | — | :white_check_mark: §3.3 |

Notes:

- (a) The transit engine encrypts, signs, and computes HMACs with keys that stay in Vault [12]. KV secrets are returned to the caller.
- (b) AWS KMS keys "never leave AWS KMS unencrypted" [14]. Secrets Manager returns the secret value to the caller.
- (c) The 1Password Environments MCP server "doesn't read or return secrets to the AI agent" [16]. Secure Agentic Autofill, in early access since October 2025, fills browser sign-ins without the LLM seeing the credential [17]. Environments still deliver secrets to the processes that use them [16].
- (d) Secretless Broker, an open-source CyberArk project, authenticates connections to databases, web services, and SSH on an application's behalf, so the application never handles the secret [20].
- (e) URL-mode elicitation keeps third-party credentials out of the MCP client. The MCP server still holds and uses them [5].
- (f) Pattern 1 delivers the secret to the agent by design, with the owner's approval.
- (g) Control Groups require further approvals before a request is honored. They are available only in Vault Enterprise and HCP Vault Dedicated [13].
- (h) Secure Agentic Autofill asks a person to approve before an agent signs in [17].
- (i) Dual control requires authorized users to confirm a request before a password can be retrieved [22].
- (j) Clients SHOULD keep a human in the loop who can deny tool invocations [6]. The server cannot verify that this happened.
- (k) Access tokens are bound to the MCP server they were issued for [4]. They show that the client was authorized to call the server, not that the owner approved a specific agent's action.
- (l) Revoking a lease invalidates a dynamic secret at its source immediately, for example by deleting generated AWS access keys [30]. Static KV secrets that were already read stay valid until rotated.
- (m) Access is revoked centrally and immediately for new requests. A secret that was already handed out stays valid until it is rotated, and no bound is stated for it.
- (n) A token's lifetime is set by the authorization server, and the MCP specification does not bound it.
- (o) HashiCorp's official Vault MCP server reads and writes KV secrets. Its README warns that it "may expose certain Vault data, including Vault secrets, to the MCP client and LLM" [15].
- (p) The AWS MCP Server, generally available since May 2026, lets agents call AWS APIs, including Secrets Manager [19].
- (q) The 1Password Environments MCP server [16].
- (r) CyberArk's Secure Cloud Access MCP server manages access to cloud infrastructure rather than secrets [31].

Most of these capabilities exist somewhere. LEASH's contribution is to put them in one vendor-neutral model: use without disclosure, owner approval, and evidence of the owner's grant with a stated revocation bound, which a tool server run by someone else can verify. That lets agents, vaults, and tool servers from different vendors interoperate.

### 5.1 Why Not an Existing Delegation Format?

Signed, scoped delegation is well-trodden ground, and §3.5 invents no cryptography. The closest existing formats are:

| Format | What it offers | What LEASH would still need to add |
|---|---|---|
| Macaroons [40] | Bearer tokens that any holder can narrow by adding caveats | Verification by parties that do not share the issuer's secret key; proof of possession |
| Biscuit [41] | Public-key verification, offline narrowing, and a policy language | Proof of possession (Biscuit is a bearer token); a defined bound on revocation |
| UCAN [42] | Delegation chains between keys, with signed invocations and a revocation specification | A bound on how soon a verifier learns of a revocation; approval by a person for each request |
| SD-JWT with key binding (RFC 9901) [43] | A signed JWT whose holder proves possession with a second JWT that covers the audience, a nonce, and a hash of the first | A scope vocabulary, a status mechanism, and per-request approval; the Token Status List [25] can serve for status |

LEASH needs four properties together: a person's signature on the grant, proof of possession tied to the verifier and the request, a stated revocation bound without a call to the vault, and evidence of per-request approval. None of these formats defines all four. LEASH deliberately leaves out one that several of them have, re-delegation by the agent, because the owner is meant to approve every grantee.

The semantics matter more than the encoding. Version 1 uses plain signed JSON because it is small and easy to verify. The same members could be carried in a JWT with key binding, which would reuse existing libraries and fit OAuth deployments and WAG (§4.5) more directly. Whether LEASH should define a JWT profile, or adopt one as its only encoding, is an open question on which review is especially welcome.

## 6. Implementation Guidance

LEASH is designed to be implementable across a spectrum of vault architectures, from hardware-isolated enclaves to encrypted cloud services to local keystores. The following implementation tiers are envisioned:

### Tier 1: Hardware-Isolated Vaults

Implementations using hardware trusted execution environments (AWS Nitro Enclaves, IBM Hyper Protect Secure Execution, Intel SGX/TDX, ARM CCA) for vault operations. Secrets are decrypted and used only within the enclave. Action execution occurs entirely within the hardware trust boundary. This tier provides the strongest guarantee: the vault operator is kept out by the hardware, provided that the enclave's code is attested and checked and that the hardware itself holds.

### Tier 2: Encrypted Cloud Vaults

Implementations using server-side encryption with customer-managed keys, where the vault service manages encrypted storage and policy enforcement but delegates key management to the owner. Action execution occurs server-side with secrets decrypted in memory for the duration of the operation. The provider's staff are kept out by access controls and key policy, not by the architecture: someone who controls the running service could read a secret while it is in use.

### Tier 3: Local Encrypted Keystores

Implementations using OS-level keystores (macOS Keychain, Windows DPAPI, Linux Secret Service) or local encrypted files. Secrets are decrypted on the owner's device. Action execution occurs on the device. This tier is appropriate for individual developer use cases and provides the simplest deployment model, trading off availability for simplicity.

A LEASH-compliant implementation MUST declare its tier and the associated security properties. Clients MAY use tier information to make informed decisions about which secrets to access through which vault.

A reference implementation of the vault side, including a verifier for delegations and status statements, is in development and is being aligned to the formats in §3.5; its status is documented [separately](https://github.com/vettid/vettid.org/blob/master/docs/LEASH-IMPLEMENTATION.md).

## 7. Proposal and Roadmap

We propose LEASH as a candidate project for the Agentic AI Foundation. This paper is being prepared for submission. None of the work below has started under the AAIF, and the dates are targets.

AAIF project proposals are reviewed by the foundation's Technical Committee. A proposal must, among other things, name an OSI-approved permissive license, a public contribution process for specifications, and the project's maintainers [32]. In September 2026 the AAIF added a Sandbox stage for early projects with "a working implementation plus either early external interest or a credible thesis" [33]. LEASH does not meet these requirements yet. The near-term step is therefore to present this paper to the AAIF's Identity & Trust and Security & Privacy working groups. A formal project proposal follows once an implementation exists (Phase 2, H2 2027).

This paper is licensed under CC BY 4.0. A future LEASH specification is intended to be licensed under Apache-2.0, as MCP's specifications are.

### Phase 0: Review (Q4 2026)

- Publish this position paper and invite comments as issues on this repository.
- Present it to the AAIF Identity & Trust and Security & Privacy working groups [27][28].
- Raise the composition points of §4.5 with the authors of the Workload Authorization Grant.

### Phase 1: Specification (Q1–Q2 2027)

- Turn §3 into a draft specification: the MCP profile (tool schemas and how delegations are carried), the Connection Contract and audit log schemas, and the delegation, status, and approval formats of §3.5 with test vectors. Decide whether to define a JWT profile (§5.1).
- Publish a LEASH Connector reference implementation and conformance tests for vault implementations, under an OSI-approved license. The specification itself is intended to be licensed under Apache-2.0.
- Seek a second, independent vault implementation.

### Phase 2: Proposal and Ecosystem Integration (H2 2027)

- Once an implementation exists, submit a formal AAIF project proposal, at the stage the Technical Committee judges appropriate [32][33].
- Develop LEASH Connector packages for agent frameworks, starting with goose.
- Publish an AGENTS.md convention for declaring LEASH requirements in project repositories.
- Engage secrets management vendors to implement LEASH-compliant vault interfaces.

### Phase 3: Hardening

- Community security audit of the specification and reference implementation.
- Formal verification of critical protocol properties (secret non-disclosure, the revocation bound, resistance to relay and replay).
- Performance benchmarking and optimization for high-throughput agent workloads.

MCP standardized how agents reach tools. LEASH proposes a common way for those tools to use secrets with the owner's consent, and for anyone to check that consent. Together they would give people and organizations a sound basis for letting agents act on their behalf.

## Appendix A: Terminology

| Term | Definition |
|------|-----------|
| **Secret** | Any credential, key, token, certificate, or sensitive data required to authenticate or authorize an operation. |
| **Vault** | A secure storage and computation environment that holds secrets and enforces access policies. May be hardware-isolated, cloud-hosted, or local. |
| **Connector** | A lightweight process running alongside an AI agent that holds the agent's key and mediates all secret-related communication with the vault. In the MCP binding, it exposes LEASH tools as an MCP server. |
| **Owner** | The human who controls a vault and its secrets. The owner approves agent enrollment, defines Connection Contracts, and can revoke access at any time. |
| **Operator** | The person or system that deploys and runs an AI agent with a LEASH Connector. |
| **Connection Contract** | A set of permissions, constraints, and policies defined by the owner that governs what an enrolled agent may access and how. |
| **Delegation** | A grant in the Connection Contract, signed by the owner, that names the agent's key, the scope, and the limits (§3.5). |
| **Status Statement** | A short-lived statement, signed by the vault, that a delegation is still in force (§3.5). |
| **Approval Statement** | A statement, signed by the owner, that approves one request to one verifier under a delegation whose approval mode is `ask` (§3.5). |
| **Revocation Latency Bound** | The longest time after a revocation that a verifier outside the vault can still accept a delegation: the status validity period plus the allowed clock skew (§3.5). |
| **Action Execution** | A pattern where the vault performs an operation using a secret on the agent's behalf, returning only the result. The vault never gives the agent the secret. |
| **Platform Binding** | Protecting Connector credentials with a key that the machine's hardware or operating system will not export, so that a copy cannot be used on another machine. |
| **Enrollment** | The one-time process by which an agent's Connector is registered with a vault and the owner defines its Connection Contract. |

## References

Web sources 1–33 were checked on 2026-10-05, and 34–43 on 2026-12-11. Internet-Drafts are works in progress.

1. Linux Foundation, "Linux Foundation Announces the Formation of the Agentic AI Foundation (AAIF)," December 9, 2025. https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation
2. Anthropic, "Donating the Model Context Protocol and establishing the Agentic AI Foundation," December 9, 2025. https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation
3. Model Context Protocol specification, version 2026-07-28, "Security and Trust & Safety." https://modelcontextprotocol.io/specification/2026-07-28
4. MCP specification 2026-07-28, "Authorization." https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
5. MCP specification 2026-07-28, "Elicitation." https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation
6. MCP specification 2026-07-28, "Tools." https://modelcontextprotocol.io/specification/2026-07-28/server/tools
7. The Hacker News, "First malicious MCP server found" (research by Koi Security), September 2025. https://thehackernews.com/2025/09/first-malicious-mcp-server-found.html
8. GitGuardian, "From Path Traversal to Supply Chain Compromise: Breaking MCP Server Hosting," October 22, 2025. https://blog.gitguardian.com/breaking-mcp-server-hosting/
9. BleepingComputer, "Asana warns MCP AI feature exposed customer data to other orgs," June 2025. https://www.bleepingcomputer.com/news/security/asana-warns-mcp-ai-feature-exposed-customer-data-to-other-orgs/
10. Invariant Labs, "WhatsApp MCP exploited," April 2025. https://invariantlabs.ai/blog/whatsapp-mcp-exploited
11. Oligo Security, "Critical RCE vulnerability in Anthropic MCP Inspector (CVE-2025-49596)." https://www.oligo.security/blog/critical-rce-vulnerability-in-anthropic-mcp-inspector-cve-2025-49596
12. HashiCorp, "Transit secrets engine." https://developer.hashicorp.com/vault/docs/secrets/transit
13. HashiCorp, "Control groups." https://developer.hashicorp.com/vault/docs/enterprise/control-groups
14. AWS, "AWS Key Management Service" (developer guide overview). https://docs.aws.amazon.com/kms/latest/developerguide/overview.html
15. HashiCorp, Vault MCP Server. https://github.com/hashicorp/vault-mcp-server
16. 1Password, "Secure AI access." https://1password.dev/get-started/secure-ai-access
17. 1Password, "Closing the credential risk gap for browser-use AI agents," October 8, 2025. https://1password.com/blog/closing-the-credential-risk-gap-for-browser-use-ai-agents
18. 1Password, "Securing the agentic future: Where MCP fits and where it doesn't," July 16, 2025. https://1password.com/blog/where-mcp-fits-and-where-it-doesnt
19. AWS, "The AWS MCP Server is now generally available," May 6, 2026. https://aws.amazon.com/about-aws/whats-new/2026/05/aws-mcp-server/
20. CyberArk, Secretless Broker. https://github.com/cyberark/secretless-broker
21. SiliconANGLE, "Idira launches as Palo Alto Networks extends CyberArk tech to machine and agentic identities," May 12, 2026. https://siliconangle.com/2026/05/12/idira-launches-palo-alto-networks-extends-cyberark-tech-machine-agentic-identities/
22. CyberArk, "Configure dual control and approval workflows" (Privileged Access Manager documentation). https://docs.cyberark.com/pam-self-hosted/latest/en/content/pasimp/dual-control.htm
23. OpenID Foundation, "OpenID Connect Client-Initiated Backchannel Authentication Flow - Core 1.0," September 1, 2021. https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html
24. Auth0, "Auth0 for AI Agents is generally available," November 19, 2025. https://auth0.com/blog/auth0-for-ai-agents-generally-available/
25. IETF, "Token Status List" (draft-ietf-oauth-status-list). https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/
26. goose documentation, "Configuration files." https://github.com/aaif-goose/goose/blob/main/documentation/docs/guides/config-files.md
27. AAIF, "Identity & Trust working group." https://aaif.io/working-groups/identity-trust
28. AAIF, "Security & Privacy working group." https://aaif.io/working-groups/security-privacy
29. AAIF, "Projects." https://aaif.io/projects/
30. HashiCorp, "Lease, renew, and revoke." https://developer.hashicorp.com/vault/docs/concepts/lease
31. iTWire, "CyberArk announces availability of tools to secure AI agents in the new AWS Marketplace AI Agents and Tools category," July 2025. https://itwire.com/business-it-news/security/cyberark-announces-availability-of-tools-to-secure-ai-agents-in-the-new-aws-marketplace-ai-agents-and-tools-category.html
32. AAIF, Project Proposals and Project Lifecycle Policy. https://github.com/aaif/project-proposals
33. AAIF, "AAIF sandbox phase," September 1, 2026. https://aaif.io/blog/aaif-sandbox-phase
34. P. Carleton (ed.), N. Steele, A. Parecki, A. Schwenkschuster and B. Campbell, "Workload Authorization Grant," draft-carleton-workload-authz-grant-02, Internet-Draft, November 2, 2026. https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant-02
35. Anthropic, "Federated agent access" (Claude Tag administrator documentation). https://claude.com/docs/claude-tag/admins/federated-access/overview
36. "Proof-of-Possession Considerations," issue #20, draft-carleton-workload-authz-grant repository. https://github.com/pcarleton/draft-carleton-workload-authz-grant/issues/20
37. P. Carleton, "agent accountability in downstream systems," issue #13, draft-carleton-workload-authz-grant repository, September 11, 2026. https://github.com/pcarleton/draft-carleton-workload-authz-grant/issues/13
38. S. Nandakumar, "Show composition with token exchange," pull request #30 (open), draft-carleton-workload-authz-grant repository. https://github.com/pcarleton/draft-carleton-workload-authz-grant/pull/30
39. "An Approval-Act Record for Standing Authorization Grants," draft-ashcroft-approval-record-00, Internet-Draft, November 16, 2026. https://datatracker.ietf.org/doc/html/draft-ashcroft-approval-record-00
40. A. Birgisson et al., "Macaroons: Cookies with Contextual Caveats for Decentralized Authorization in the Cloud," NDSS 2014. https://research.google/pubs/macaroons-cookies-with-contextual-caveats-for-decentralized-authorization-in-the-cloud/
41. Eclipse Biscuit, "Specifications." https://doc.biscuitsec.org/reference/specifications
42. UCAN Working Group, "User-Controlled Authorization Network (UCAN) Specification." https://github.com/ucan-wg/spec
43. D. Fett, K. Yasuda and B. Campbell, "Selective Disclosure for JSON Web Tokens," RFC 9901, November 2025. https://www.rfc-editor.org/rfc/rfc9901

## License

Copyright © 2026 The VettID Project. Author: Al Liebl <al@vettid.org>.

This paper is licensed under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0). A future LEASH specification derived from it is intended to be licensed under the Apache License 2.0, matching the practice for MCP's specifications.
