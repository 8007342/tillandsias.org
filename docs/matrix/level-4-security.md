# Tillandsias, for an IT / security reader

## Where the boundary actually is

The anatomy does not answer the security question: *when an agent does something you did not intend, how far does it get?*

First, a correction. The region was described as one Fedora guest — a VM, or WSL2 on Windows. True on two platforms, false on the third: **Linux provisions no VM**, and the orchestrator drives rootless containers directly on your host.[^1] The promise is that this costs nothing but Podman; the price is that the enclave is a hypervisor boundary on macOS and Windows and a namespace boundary on Linux — where an escape lands as your own uid, with your `$HOME`.[^2]

> GREEN: The threat model is written down, including the parts that make the design look bad — the architecture notes state plainly that the allowlist is generous by design and that an attacker can encode data in DNS queries or headers to an allowed domain.[^3]

Inside, every launch is meant to carry four flags — userns mapped to your uid, all capabilities dropped, no-new-privileges, and label-disable, which is to say **SELinux labelling off on every container** — audited by a policy module that rejects privileged mode, a non-identity userns, or a blanket capability add.[^4][^98] Why this envelope: keep-id makes an escape land as you rather than root, and a checker that never runs Podman is one small place to ask whether a launch still carries it. The compromise is the fourth flag, bought so bind mounts work on an SELinux-enforcing host.[^92][^94] Read the envelope as *defaults on a struct*, not an invariant — and not quite every container: the vault adds one capability back, omits `--rm`, and never passes the checker at all.[^53]

> GREEN: Production hardening checks now survive release compilation: the checked serializer returns an error for a stripped envelope, and both attached and delegated forge launch paths refuse it.[^6][^55][^56][^57] The general capability-add escape hatch has also been removed from the typed container builder.[^27] Before this release the check was only a debug assertion, and the security litmus printed success on both branches.[^7]

The litmus now derives its launch flags from the product's declared envelope.[^58] Its repaired user-namespace probe checks ownership of a host-owned mounted file, because inspecting the namespace label or comparing the process uid alone could give a misleading answer.[^100] That is evidence about the declared envelope and Podman on the tested host, not proof that every production launch uses it.

> RED: Enforcement is still incomplete across launch paths: proxy, mirror, observatorium and a host-browser launch assemble or serialize arguments without the policy check, and the Podman client accepts raw arguments.[^64][^90][^95][^96][^97] The typed builder retains private boolean fields, although its public constructor turns all four on and exposes no setters to turn them off.[^63] A separate test defect remains: the capability probe treats empty output as success without checking whether the inspection ran, so a failed `podman exec` can still print `CAPABILITIES_DROPPED`.[^101]
> PATH: The checked serializer and forge callers are the enforcement mechanism that exists; extending it to every launch is not implemented.[^55][^65] The project's build rejects a litmus test whose success and failure print the same thing,[^60][^61] but that check does not catch the empty-output failure above,[^62] and the project's other test-quality checks are partial too.[^8][^54]
> REFUTED: "The litmus proves every launch is hardened." It launches a probe from declared flags, leaving production call-site coverage to other checks; even its cleanup step reports success unconditionally.[^58][^59]

> RED: SELinux confinement is disabled on every forge, so on a Fedora or RHEL host the agent's container is *less* confined than a default one. The project does confine elsewhere — the vault carries a loadable policy module,[^50] the Windows guest embeds policies for the control daemon and the vault[^51] — but on a rootless Linux host the vault too runs unconfined.[^52]
> PATH: MCS labelling of the forge is recorded as a planned later phase — intent, with no implementation and no litmus behind it.[^5] For the missing hypervisor on Linux no design tradeoff is recorded, only the blast radius of an escape — your uid, your `$HOME`[^2] — mitigated by defence in depth rather than a stronger boundary.
> PLAUSIBLE: Defence in depth is argued layer by layer below; nothing demonstrates that the layers compose to bound an escape.

## Egress: intercepted versus passed through

The intended egress boundary is **network placement plus proxy environment variables**. The proxy configuration supplies hostname rules; it does not establish that the host or container networking stack uses no packet filters. An agent can unset `HTTP_PROXY`; what stops it is that the namespace has nowhere to send the packet. Then the question everyone asks on hearing "trusted CA in the container":

@fig:gate

> GREEN: This is **not** a MITM at all. The proxy peeks at the handshake to read the requested hostname, then splices — passes through undecrypted — every connection it allows, and ends the ones outside the allowed set. It decrypts nothing: registries, GitHub's APIs, release downloads and every auth endpoint stay end-to-end encrypted, and each client checks the origin's real certificate itself.[^9]
> PROVEN: The policy is a few lines of a config file you can read, and the specification forbids any rule that decrypts a connection.[^9]

> GREEN: The proxy originates no TLS of its own, so there is no upstream connection of its own to leave unverified, and the config carries a written rule never to add a decrypting rule or to disable peer or domain verification — that would hide a real origin MITM behind a proxy-issued certificate.[^10]

The cost of that restraint: with every connection passed through undecrypted the proxy does **no payload inspection** — hostnames, not content — and its default-deny allowlist admits anyone-can-publish namespaces, so an allowlist hit is no evidence of a benign destination.[^3][^30] What it buys is a denial that looks like a network fault: a refused runtime request gets a TCP reset, not a page to negotiate with; the specification says the same.[^37][^38]

> GREEN: The permissive port now binds to loopback inside the proxy container, so an enclave peer cannot reach it by the proxy's network address.[^31] Its access rules remain permissive for a process inside that container,[^32][^33] and the decision to use it for builds or remove it remains open.[^35][^36]

> GREEN: The stable release now puts the CA bundle under per-user persistent state instead of `/tmp`, so reboot cleanup no longer removes its declared location.[^28][^43][^91] On Unix, new key material is clamped to owner-only before publication, and the existing-key path attempts the same repair; the non-Unix helper is a documented no-op.[^39][^40][^41] A code fix alone cannot repair key material an older build already created, so a host-side script re-clamps it.[^11]

> RED: Moving the directory does not make its permissions private by construction: the launcher still creates it with ordinary recursive directory creation.[^102]
> PATH: The planned fix is to create the directory privately before any key is written.[^45] It has not landed.

> RED: The published proxy spec describes something the code does not do: a fresh two-level EC P-256 chain generated per launch, held only on tmpfs, no CA key ever touching disk.[^12] The shipped launcher generates one self-signed RSA-2048 certificate with a 30-day life, stored in persistent per-user state and reused until refresh is needed.[^13][^28][^102]
> PATH: No fix is planned yet: the spec has not been marked stale, and nothing reconciles it with the code.

## Secrets, and the channel that guards them

The GitHub token never enters the agent container: the mirror holds short-lived role credentials, relays pushes on the agent's behalf, and passes the credential on stdin rather than argv, closing a process-listing leak. Credential material that crosses the host–container boundary at all — the vault's unseal key, per-container tokens — is no longer carried as a podman secret, because podman's file driver, and the copy it keeps for every container, are plaintext on durable disk; each is a file on tmpfs for the length of the launch.[^120][^121] The relay can invoke its helper for an HTTPS origin,[^48] but the helper now checks the credential request's protocol and exact host before returning a token.[^49]

> GREEN: The mirror holds the upstream credential and mediates pushes; the agent-facing write path is separate from that credential-bearing relay.[^14][^48][^49]
> REFUTED: "Exfiltrating a token requires compromising both the mirror and the proxy." The architecture says this,[^3] but the proxy forwards permitted destinations even though its permissive port now binds to loopback.[^30][^31] A compromised mirror could use an allowed destination without compromising the proxy process. Network placement restricts routes; it does not prove that an allowed request cannot carry a secret.

> RED: The write path the agent pushes to is an anonymous `git daemon` receive-pack listener. The spec is blunt: network placement SHALL NOT be described as client authentication — any process on the enclave network can write to any mirror.[^14]
> PATH: The spec labels it *interim* and constrains what may be built on it, but records no dated authenticated replacement.[^14] That replacement is built and dark: an SSH-CA push lane exists in the mirror image and the launcher, behind an environment variable that defaults off and that nothing in shipped packaging sets.[^46][^47] Separately, the mirror's push hook can now refuse a push to the default branch, or to a new branch outside a ref grammar, when a project's branch-discipline seed says to enforce it; that is policy over anonymous writers, not authentication of them, and the seed is read from the repository's own integration branch.[^117]

**Why the relay is bespoke, in security terms.** The design needs the upstream
credential to stay server-side *and* the push to be synchronously durable, and those
two requirements pull against the available tools. A managed push mirror holds the
credential and copies asynchronously, so it reports success before the copy lands; a
caching or redirecting git proxy relays synchronously but forwards the client's
credentials, dissolving the separation this section is about. The hook takes the
third option: it relays the proposed ref transaction upstream before accepting it
locally, so a client's success means the upstream durably accepted the same atomic
ref set.[^107]

That is a security property and not only a convenience. A false success is
indistinguishable, to the agent that received it, from work that is safely
published — so an asynchronous mirror would put unpublished work behind a
green light, on exactly the disposable machine the design expects to be thrown
away.

> NOTE: This says what the relay refuses to report, not that the credential
> boundary is complete. The RED above about the anonymous receive-pack listener is
> the live gap on the agent-facing side of the same path, and it is not closed by
> anything in this paragraph.

The host↔guest control channel now uses a Noise handshake by default. Its key is derived through HKDF from the guest binary's SHA-256, separated by build version, wire version and hop.[^15][^103] This binds compatibility to known release material; it is not remote attestation that the peer runs unmodified code.

> GREEN: An absent secure-wire setting now selects encryption, blank or invalid values are refused, and the Windows tray uses the same parser as the other callers.[^16][^66][^67][^69] A build check refuses any caller that reads the setting on its own.[^68] The macOS host writes the resulting value into the guest unit.[^93] Windows and the VM image need no explicit environment line to obtain the new default from the listener.[^70][^71]

A release exposed a second boundary: the tray and guest are different executables, so hashing each process's own binary produced different keys even at the same version. The host now derives its key from the guest digest embedded at build time, while the guest hashes itself.[^103][^104] The Windows caller refuses a missing embedded digest and includes tests for matching and mismatched guest digests.[^105][^106] A one-process round-trip test could never have detected the original two-binary mismatch; that limitation is now recorded beside the implementation.[^104]

> RED: Encryption is on by default, but caller identity remains weaker than operator authentication: anyone with the published guest bytes and version inputs can derive the same key. The guest's debug path instead uses a public constant.[^15][^29][^103] Explicit `off` still enables plaintext.[^16] Neither possession of the digest nor a completed handshake proves the caller is the legitimate orchestrator.
> PATH: The maturity ladder still records deletion of the insecure path as a later stage.[^17] Mixing in a per-boot host secret is approved and deferred; the present derivation does not include it.[^18][^103]

## Supply chain and provenance

> GREEN: Release artifacts are signed with Sigstore cosign keyless — no long-lived key, identity asserted by the CI OIDC token, inclusion recorded in a public transparency log — and the Linux and Windows asset sets are checked for transitive coverage as a property over whatever is staged, not over a remembered list.[^19][^72][^74]

> RED: The signature proves less than it looks like. Verification matches an identity regexp pinning only the repository *name* — not the owning organization, the workflow, or the ref — so a fork of the same name signing through the same CI provider satisfies it, in the published command and in the shipped verifier alike.[^19][^78] Beyond that there is no SBOM, no build-provenance attestation, no SLSA or in-toto predicate, no container-image signing; base images are pinned by mutable tag rather than digest, so the image you build tomorrow is not the one you built today.[^20]
> PATH: Recorded only as research — a study of another distribution channel shows such provenance verifies with no verifier identity at all, and recommends shipping bundles plus a pinned root.[^21][^80] Nothing has been adopted here.

> RED: The macOS lane is the exception: it signs an allow-list of three named assets and runs no integrity check, so its checksum manifest ships without a bundle[^73] — the allow-list shape the Windows lane's own comment blames for an installer once shipping bare.[^74]
> PATH: No fix is planned yet.

> RED: Nothing a user runs by default checks a signature; only the hand-run verifier does. The install scripts fetch the checksum manifest over the same channel as the binary; the Linux installer refuses to install when the manifest is missing or does not name the asset, unless an explicit override is set,[^75] and the Windows and macOS installers likewise fetch it beside the download;[^76][^77] no install path verifies a cosign bundle, and the updater's spec asks for no verification.[^79] The Windows installer verifies a SHA-256 taken from the manifest it fetched beside the zip and nothing else.[^76]
> PATH: An open defect asks the Windows installer to verify the manifest's cosign bundle before trusting it and to refuse a bad signature; it is not fixed in this release.[^115] Another asks that the install entry point either verify its own bundle or state in writing that transport trust is the anchor.[^116] No fix is planned for the updater.

## Where ephemerality stops being a control

Ephemerality resets *compute*, not *identity*. Of what survives teardown, the security-relevant item is the Vault unseal share, which lives in the **host OS keychain** — outside every boundary the enclave draws.[^22] The reason is fair — no passphrase prompt, never wipe a vault the host can still open — but destroying the region does not destroy the ability to open what it held.

> RED: The application's Linux `--reset-state` no longer clears host-held Vault credentials. It asks the keyring first, announces what it keeps, and leaves the Vault store and both keyring entries in place under every outcome.[^81][^111] That is deliberate: a reset renews compute and keeps identity; the only code that deletes the unseal material is a clearer reserved for an uninstall command that no code calls yet.[^110] A bare `podman system reset` still clears only Podman state. We have not re-checked the macOS and Windows resets for this release.
> PATH: The clearer's own documentation names the uninstall command as its caller, and that command is not in the binary; until it lands, nothing shipped removes the share on request.[^110]

> GREEN: The keychain is the only durable copy of the share. The vault spec says there is no persisted fallback share file and that every on-disk copy is deleted immediately,[^109][^87] and the launcher no longer writes one: inside a VM guest the share is held in memory as the host delivered it,[^84] where no OS keyring is available it lives only for the life of the process,[^109] and the launcher deletes any plaintext credential files an older build left behind.[^83] While the share is in the keychain the existing store is preserved across launches.[^86]
> RED: With no usable keychain, credentials do not survive a restart. The unseal key is read from the keyring on every launch, and a key the store rejects makes the store unopenable, so it is wiped once and you sign in again.[^85][^23]
> PATH: No fix is planned yet: losing credentials was chosen over keeping them unencrypted on disk.

## Blast radius, autonomy, auditability

An agent's reach: its forge, every mirror on the enclave network, any allowlisted hostname with nothing inspecting the payload. Not your keychain, `$HOME`, or real checkout — unless you took the host-mount escape hatch.

> GREEN: The browser an agent can drive is a container started by the host, never a host browser; a build check refuses any code path that would hand a URL to one.[^118] Arbitrary JavaScript evaluation is refused unless the same lane opened the window in development mode.[^24]
> RED: The browser spec still says evaluation is disabled outright in this version. The code enables it for development-mode windows, and the spec has not been updated to say what that mode may reach.[^119][^24]

The project's record of what it checked is committed and candid. It is also written by its own agents and unsigned, with no commit signing in evidence; the local gate binds a one-shot pass token to the tree it checked.[^99] With nothing in the repository showing server-side validation of a push, that record's provenance rests on the honesty of the process that wrote it.

## What the assurance claim actually is

The convergence argument you already have is not a security argument, and the project does not offer it as one. What carries the weight is a pair of invariants — verification claims must be falsifiable, and evidence is not proof[^25] — plus the methodology's refusal to read its completion score as a probability.[^26] So: a passing suite is a bounded signal over the defects someone thought to write a litmus test for, and, as the hardening case shows, only over those whose tests distinguish the relevant failure from success. Finite litmus coverage is not proof of absence of defects; the repo says so before you do.


## Footnotes

[^1]: Linux runs rootless Podman directly; macOS and Windows run a Fedora VM or WSL2 distro | README.md#L54-L58
    > - **Per-platform substrate** — rootless Podman directly on Linux; on macOS a Fedora VM under Apple's Virtualization.framework, reached over vsock (`vm-provisioning-lifecycle`, `vsock-transport`); on Windows a Fedora WSL2 distro (`wsl-runtime`).
[^2]: Escape lands as the invoking user's UID on the host, with `$HOME` only | openspec/specs/podman-idiomatic-patterns/spec.md#L220-L221
    > - **THEN** the escaped process runs as the invoking user's UID on the host, not as root - **AND** it has access only to `$HOME` and user-owned resources
[^3]: Enclave architecture — attack scenarios and stated limits | docs/cheatsheets/enclave-architecture.md#L217-L225
    > The proxy allowlist is generous by design — a determined attacker could encode data in DNS queries or HTTP headers to an allowed domain.
[^4]: The mandatory hardening envelope and the argv policy checker | crates/tillandsias-podman/src/policy.rs#L14-L22
    > pub const MANDATORY_HARDENING_FLAGS: [&str; 4] = [ "--userns=keep-id", "--cap-drop=ALL", "--security-opt=no-new-privileges", "--security-opt=label=disable", ];
[^5]: SELinux MCS labelling recorded as a planned future phase | openspec/specs/default-image/spec.md#L768-L769
    > future release will apply SELinux MCS labels to the forge domain, adding mandatory access control at the boundary layer.
[^6]: Checked serialization refuses an invalid launch in every build profile | crates/tillandsias-podman/src/container_spec.rs#L526-L527
    > crate::policy::validate_launch_argv(&argv)?; Ok(argv)
[^7]: Historical false-pass defect and its corpus-wide guard | openspec/litmus-tests/litmus-podman-idiomatic-security-flags.yaml#L7-L13
    > Both branches printed what the harness was looking for, so the greps decided nothing
[^8]: The false-pass scanner: advisory, no caller gates on it, sees less than half the corpus | scripts/lua/scan-litmus-false-pass.lua#L20-L31
    > Advisory: no caller gates on it, exit 0 always.
[^9]: Peek at step 1, splice the rest; the spec forbids any bump rule | openspec/specs/proxy-container/spec.md#L54-L61
    > The last rule SHALL be `ssl_bump splice all`. The configuration MUST NOT contain an `ssl_bump bump` or `ssl_bump stare` rule for any host, and the listeners MUST set `generate-host-certificates=off`.
[^10]: The proxy originates no TLS; verification is the client's, with a written rule against disabling it | images/proxy/squid.conf#L95-L98
    > A spliced connection is verified by the CLIENT against the origin's real certificate, end to end. Never add a bump rule, a DONT_VERIFY_PEER or a DONT_VERIFY_DOMAIN flag here.
[^11]: Host-side CA re-clamp, and why a code fix alone does not repair key material already created | scripts/lua/clamp-ca-material.lua#L9-L12
    > A security fix that changes how material is CREATED is only half done; the material already created is the other half, and the binary that created it cannot repair it.
[^12]: Spec: per-launch EC P-256 root-and-intermediate chain on tmpfs | openspec/specs/proxy-container/spec.md#L127-L138
    > The system SHALL generate a fresh two-level CA chain on every proxy launch. The chain SHALL consist of a self-signed Root CA and an Intermediate CA signed by the root, both using EC P-256 keys. All key material SHALL be stored on tmpfs
[^13]: Launcher generates self-signed RSA-2048 CA with a 30-day life | crates/tillandsias-headless/src/main.rs#L6326-L6329
    > "req", "-x509", "-newkey", "rsa:2048",
[^14]: Anonymous receive-pack listener; network placement is not authentication; owners named, no date | openspec/specs/git-mirror-service/spec.md#L52-L72
    > Network placement SHALL NOT be described as client authentication: any enclave peer can still create or fast-forward refs and cause the privileged relay to carry them upstream.
[^15]: Noise PSK derived from the binary's own hash | crates/tillandsias-secure-channel/src/lib.rs#L112-L114
    > let exe = std::env::current_exe().expect("current_exe for self-hash"); let bytes = std::fs::read(&exe).expect("read self binary for hash"); Sha256::digest(&bytes).to_vec()
[^16]: Absent means encrypted; plaintext requires explicit off | crates/tillandsias-control-wire/src/secure_wire_mode.rs#L85-L131
    > Err(std::env::VarError::NotPresent) => Ok(SecureWireMode::On),
[^17]: The maturity ladder from default-OFF to secure-by-default to removing the plaintext path — status active | plan/issues/secure-channel-maturity-ladder-2026-07-04.md#L1-L12
    > implement the e2e encrypted socket channel in ALL places, enable it at runtime with a flag, then advance through STABLE VERIFIABLE MATURITY GATES to secure-by-default and finally to removal of the insecure path.
[^18]: Per-boot key hardening — approved, deferred, unimplemented | plan/issues/encrypted-channel-perboot-key-hardening-2026-07-01.md#L1-L22
    > This packet is the operator-approved **later hardening**: mix in a **per-boot secret** the host controls, so a leaked release secret alone no longer lets an attacker with a matching-release binary attach across a different VM boot.
[^19]: Keyless signing recorded in the Rekor transparency log, and the verification identity regexp that pins the repo name only | .github/workflows/release.yml#L449-L449
    > --certificate-identity-regexp "https://github.com/.*/tillandsias/"
[^20]: Base images pinned by mutable tag | images/git/Containerfile#L19-L21
    > FROM docker.io/hashicorp/vault:1.18 AS vault-agent FROM docker.io/library/alpine:3.20
[^21]: Research: such provenance verifies with no verifier identity; it recommends bundles plus a pinned root (not adopted) | plan/index.yaml#L12444-L12444
    > verifying a Sigstore/SLSA attestation requires NO identity from the verifier. Reproduced with no token, no gh config, and inside a network namespace with no interface at all: exit 0, real certificate chain, correct signer; one flipped byte gives exit 1.
[^22]: Vault unseal share stored in the host OS keychain | openspec/specs/tillandsias-vault/spec.md#L115-L118
    > The unseal key (the single Shamir share generated by Vault during initialization) SHALL be stored directly in the host OS's native secure keychain (Secret Service/KWallet on Linux, Credential Manager on Windows, Keychain on macOS) under the versioned name `vault-shamir-share-v1`.
[^23]: A key the initialized store rejects makes the store unopenable: it is wiped once and the person signs in again | crates/tillandsias-headless/src/vault_bootstrap.rs#L1182-L1185
    > a key the initialized store rejects means the store is unopenable, so it is wiped once and Vault starts afresh, and the person signs in again.
[^24]: Evaluation is refused outside a development-mode window the lane opened | crates/tillandsias-browser-mcp/src/server.rs#L1016-L1020
    > EVAL_DISABLED: browser.eval needs a development-mode window; open it with browser.open{url, dev: true}
[^25]: Falsifiability and evidence-is-not-proof invariants | methodology/philosophy.yaml#L69-L71
    > - verification_claims_must_be_falsifiable: true - convergence_requires_stability: true - evidence_is_not_proof: true
[^26]: Bounded ranking function, explicitly not a probability | methodology/math-foundations.yaml#L91-L125
    > CentiColons are a finite bounded ranking function.
[^27]: General capability-add field and builder method removed | crates/tillandsias-podman/src/container_spec.rs#L85-L100
    > there is deliberately no `cap_add`. The field existed as an unvalidated pass-through
[^28]: Shared CA path accessor composes the ca leaf under the state root | crates/tillandsias-core/src/ca_path.rs#L37-L51
    > format!("{}/ca", ca_template())
[^29]: Debug builds derive the channel key from a fixed, public seed | crates/tillandsias-secure-channel/src/lib.rs#L63-L68
    > Fixed, non-secret dev seed used in debug builds. It lets a locally-built host + guest of the *same* tree interoperate without a release build. It is intentionally NOT a secret
[^30]: The allowlist table: package registries and cloud namespaces anyone can publish to | docs/cheatsheets/enclave-architecture.md#L144-L156
    > | Package registries | `registry.npmjs.org`, `crates.io`, `pypi.org`, `rubygems.org` | Package installation |
[^31]: The permissive port binds only to loopback in the proxy container | images/proxy/squid.conf#L85-L93
    > http_port 127.0.0.1:3129 ssl-bump
[^32]: Permissive port: allow everything, no source restriction | images/proxy/squid.conf#L155-L158
    > http_access allow CONNECT SSL_ports build_port http_access allow build_port
[^33]: Spec: on the permissive port domain filtering does not apply | openspec/specs/proxy-container/spec.md#L180-L180
    > - **AND** domain filtering SHALL NOT apply
[^35]: The port is kept until a decision is made, not deleted | images/proxy/squid.conf#L54-L59
    > That is an operator decision, not a cleanup. Until it is taken, this comment is the honest state.
[^36]: Network audit: the permissive-port decision still open | plan/issues/network-architecture-audit-2026-07-09.md#L531-L533
    > **STILL OPEN as a decision**, with the false claim removed and the agreement now enforced
[^37]: Denied runtime traffic gets a TCP reset rather than a 403 | images/proxy/squid.conf#L157-L162
    > Send a TCP reset instead of an HTTP 403 error for strictly-denied runtime traffic.
[^38]: The spec also says denied domains get a TCP reset rather than an HTTP error page | openspec/specs/proxy-container/spec.md#L175-L175
    > - **AND** all other domains SHALL be denied, answered with a TCP reset (`deny_info TCP_RESET`) rather than an HTTP error page
[^39]: The owner-only clamp on the CA key, in the stable release's source | crates/tillandsias-headless/src/main.rs#L6060-L6062
    > fn enforce_ca_key_mode(key: &Path) -> std::io::Result<()> { use std::os::unix::fs::PermissionsExt; std::fs::set_permissions(key, std::fs::Permissions::from_mode(0o600))
[^40]: On non-unix targets the clamp is a documented no-op | crates/tillandsias-headless/src/main.rs#L6080-L6082
    > This is deliberately NOT a security regression on Windows: the key is not protected by mode bits there in the first place, and the enclave's Windows path receives it as a podman secret rather than through this file.
[^41]: Pre-fix keys are healed down to owner-only on every pass | crates/tillandsias-headless/src/main.rs#L6424-L6426
    > Heal DOWN to 0600 every call so keys generated before this fix (deliberately world-readable 0644) are repaired without requiring a CA rotation.
[^43]: State root is persistent and explicitly shared between consumers | images/default/ca-path.txt#L1-L83
    > ${HOME}/.local/state/tillandsias
[^45]: The planned fix: make the CA directory private by construction | plan/index.yaml#L26139-L26139
    > CA material is created in a directory that is private by construction
[^46]: The authenticated push lane is gated on an environment variable that defaults to off | crates/tillandsias-headless/src/main.rs#L17794-L17796
    > std::env::var("TILLANDSIAS_MIRROR_SSHD") .map(|v| v == "1") .unwrap_or(false)
[^47]: The mirror's sshd starts only behind that flag | images/git/entrypoint.sh#L655-L656
    > Behind TILLANDSIAS_MIRROR_SSHD=1 until the T11 staged migration flips the default.
[^48]: The relay wires the GitHub credential helper for any HTTPS origin | images/git/relay-refs.sh#L154-L183
    > case "$REMOTE_URL" in https://*)
[^49]: The helper checks exact GitHub hosts and refuses others | images/git/git-credential-tillandsias.sh#L69-L83
    > github.com|api.github.com) ;;
[^50]: The vault container carries an embedded SELinux policy module | crates/tillandsias-headless/src/vault_bootstrap.rs#L4757
    > const VAULT_SELINUX_CIL: &str = include_str!("../../../images/selinux/vault_container.cil");
[^51]: The Windows guest embeds policies for the control daemon and the vault | crates/tillandsias-windows-tray/src/wsl_lifecycle.rs#L311
    > const SELINUX_VAULT_TE: &str = include_str!("../../../images/selinux/tillandsias_vault.te");
[^52]: On a rootless Linux host the vault too runs unconfined | crates/tillandsias-headless/src/vault_bootstrap.rs#L4856
    > `label=disable` runs the vault container unconfined on the host
[^53]: The vault launch adds a capability back and omits `--rm` | crates/tillandsias-headless/src/vault_bootstrap.rs#L5314-L5317
    > "--cap-drop".into(), "ALL".into(), "--cap-add".into(), "IPC_LOCK".into(),
[^54]: A test-quality check that examines only new tests | plan/index.yaml#L14581-L14581
    > the check is DIFF-SCOPED BY CONSTRUCTION (examines added steps in the outgoing change only) and is structurally incapable of flagging the existing corpus
[^55]: Serialising a launch now refuses an argv that violates the envelope, in every build profile | crates/tillandsias-podman/src/container_spec.rs#L526-L527
    > crate::policy::validate_launch_argv(&argv)?; Ok(argv)
[^56]: The attached forge launch refuses on a hardening violation | crates/tillandsias-headless/src/main.rs#L19711
    > "refusing to launch {container_name}: hardening envelope violation: {err}"
[^57]: The delegated launch path refuses too | crates/tillandsias-headless/src/main.rs#L19519
    > [security] refusing to launch delegated {container_name}: {err}
[^58]: The rewritten litmus derives its launch flags from the product's declared envelope | openspec/litmus-tests/litmus-podman-idiomatic-security-flags.yaml#L23-L25
    > So the launch argv is now DERIVED from the product's own declared envelope, `MANDATORY_HARDENING_FLAGS` in crates/tillandsias-podman/src/policy.rs
[^59]: The ninth step, cleanup, still prints its token unconditionally | openspec/litmus-tests/litmus-podman-idiomatic-security-flags.yaml#L131-L134
    > expected_behavior: "CLEANED"
[^60]: A second scanner refuses litmus steps that print the same token on both branches | scripts/lua/check-litmus-steps-can-fail.lua#L7-L9
    > step whose success and failure branches print the SAME token, because such
[^61]: The build gate fails on it | build.sh#L7894
    > a litmus step prints the same token on success and failure
[^62]: The second scanner refuses only the identical-token shape, by design | scripts/lua/check-litmus-steps-can-fail.lua#L31-L32
    > Only identical tokens are refused, because only then is
[^63]: Private flags initialized on; serialization remains conditional | crates/tillandsias-podman/src/container_spec.rs#L150-L153
    > userns_keep_id: true, cap_drop_all: true, no_new_privileges: true, label_disable: true,
[^64]: The observatory's browser container still launches through the unchecked serialiser | crates/tillandsias-headless/src/main.rs#L19090-L19093
    > let browser_container_name = format!("tillandsias-browser-observatorium-{project_name}");
[^65]: The repo's own admission that enforcement depends on call order | crates/tillandsias-headless/src/main.rs#L19500-L19502
    > An invariant that depends on call order is one refactor from being false, and this one decides whether a container runs unhardened.
[^66]: The one shared reader of the flag: a blank value is refused | crates/tillandsias-control-wire/src/secure_wire_mode.rs#L85-L126
    > is set but empty. Blank does NOT mean
[^67]: Windows tray uses shared mode reader and refuses bad values | crates/tillandsias-windows-tray/src/hvsocket.rs#L74-L87
    > let mode = match tillandsias_control_wire::secure_wire_mode::secure_wire_mode() { Ok(mode) => mode, Err(err) => return Err(std::io::Error::new(std::io::ErrorKind::InvalidInput, err)), };
[^68]: A build check allows no independent reader of the secure-wire setting | scripts/lua/check-secure-wire-single-reader.lua#L6-L8
    > BASELINE is 0 today: every reader was converted (972-umik commit B), so the ratchet is now effectively a refusal.
[^69]: Test pins the encrypted default through the shared parser | crates/tillandsias-control-wire/src/secure_wire_mode.rs#L159-L165
    > parse_secure_wire_mode(Err(VarError::NotPresent)).unwrap(), SecureWireMode::On,
[^70]: The Windows guest's service unit carries no secure-wire line | crates/tillandsias-windows-tray/src/wsl_lifecycle.rs#L2456-L2457
    > Environment=TILLANDSIAS_VAULT_API_BASE_URL=https://vault:8200
[^71]: The VM image's default service unit carries no environment at all | images/vm/bootstrap/20-tillandsias.sh#L92-L104
    > ExecStart=/usr/local/bin/tillandsias-headless --listen-vsock 42420
[^72]: The Linux lane asserts transitive coverage as a property over what is staged | .github/workflows/release.yml#L414-L416
    > This asserts the PROPERTY over whatever is actually staged, so an asset added later cannot slip through unverifiable just because nobody added a line for it.
[^73]: The macOS lane signs an allow-list of three assets, and its checksum manifest is not among them | .github/workflows/release.yml#L708
    > for artifact in tillandsias-tray-*-macos-arm64.tar.gz Tillandsias.dmg install-macos.sh; do
[^74]: The Windows lane's coverage check, why it follows the transitive path, and the allow-list it blames for an installer shipping bare | .github/workflows/release.yml#L1055-L1056
    > The check follows the TRANSITIVE path rather than counting unsigned files
[^75]: The Linux installer stops when it cannot check the download, unless explicitly overridden | scripts/install.sh#L253-L256
    > never install a binary that could not be checked. Each of these used to print "skipping checksum verification" and install anyway: no SHA256SUMS, the asset not listed in it, no sha256sum on PATH. Each now stops with one plain sentence;
[^76]: The Windows installer compares a hash from the fetched manifest only | scripts/install-windows.ps1#L852-L857
    > SHA-256 mismatch for ${ZipName}: expected $Expected, got $Actual
[^77]: The macOS installer likewise | scripts/install-macos.sh#L166-L166
    > curl -fsSL "$SHA_URL" -o "$TMP/SHA256SUMS-macos"
[^78]: The shipped verifier uses the same repository-name-only regexp | scripts/verify.sh#L24-L25
    > CERTIFICATE_IDENTITY_REGEXP="https://github.com/.*/tillandsias/"
[^79]: The in-app updater's spec: artifact selection, no verification requirement | openspec/specs/update-system/spec.md#L1-L53
    > The updater SHALL select the correct artifact for the current platform and handle platform-specific execution constraints.
[^80]: Sigstore/in-toto provenance studied for another channel | plan/issues/homebrew-harness-distribution-research-2026-07-11.md#L27-L31
    > every bottle built by Homebrew CI carries a **Sigstore/in-toto build-provenance attestation** (SLSA Build L2)
[^81]: The Linux soft reset keeps the Vault store and both keyring entries | crates/tillandsias-headless/src/main.rs#L14858-L14858
    > the keyring entries vault-shamir-share-v1 and vault-root-token-v1 — never cleared by a reset
[^83]: The launcher deletes plaintext credential files older builds left behind | crates/tillandsias-headless/src/vault_bootstrap.rs#L103-L107
    > Nothing writes or reads them now; these names exist only so the purge can delete what an older build left behind.
[^84]: Inside a VM guest the share is held in memory only | crates/tillandsias-headless/src/vault_bootstrap.rs#L3553-L3554
    > the in-VM credential files and their writer are gone. A guest holds the share and root token in memory only, as the host delivered them.
[^85]: The unseal key is read from the OS keyring on every launch | crates/tillandsias-headless/src/vault_bootstrap.rs#L1178-L1181
    > The unseal key is read from the OS keyring (or the host's in-memory delivery in a guest) on EVERY launch,
[^86]: The preserve guard and the log line the smoke runs observed | crates/tillandsias-headless/src/vault_bootstrap.rs#L5199
    > [tillandsias-vault] preserving existing data volume (Shamir share present in keychain)
[^87]: Spec: every persistent on-disk copy of the share is deleted immediately | openspec/specs/tillandsias-vault/spec.md#L156
    > delete all persistent on-disk copies immediately
[^90]: The Podman client runs whatever argv it is handed, with no policy call | crates/tillandsias-podman/src/client.rs#L1045-L1047
    > let mut full_args = vec!["run".to_string()]; full_args.extend_from_slice(args); match self.execute(OperationKind::Container, &full_args).await {
[^91]: Why the CA directory moved: /tmp is volatile by design and swept on reboot | images/default/ca-path.txt#L36-L38
    > /tmp works everywhere and is the bug — volatile by design, cleared on reboot and swept by systemd-tmpfiles
[^92]: Why label=disable: no `:z`/`:Z` relabelling, so bind mounts work under SELinux hosts | openspec/specs/podman-orchestration/spec.md#L110-L110
    > no `:z` or `:Z` suffix is needed because `--security-opt=label=disable` disables SELinux confinement for the container process
[^93]: The macOS host writes the secure-wire flag into the guest's service unit | crates/tillandsias-vm-layer/src/vz.rs#L2080
    > Environment=TILLANDSIAS_SECURE_CONTROL_WIRE=__SECURE_CONTROL_WIRE__
[^94]: Why the flag is applied — SELinux relabelling would otherwise break the bind mount | docs/audits/browser-isolation-audit-2026-04-30.md#L58
    > | `--security-opt=label=disable` | ✅ | Required for Silverblue bind mounts |
[^95]: The observatorium web launch serialises without the policy call | crates/tillandsias-headless/src/main.rs#L19050
    > .build_run_args()
[^96]: The proxy launch is assembled as a raw argv the checker never sees | crates/tillandsias-headless/src/main.rs#L6630-L6630
    > fn build_proxy_run_args(image: &str) -> Vec<String> {
[^97]: The mirror launch is assembled the same way | crates/tillandsias-headless/src/main.rs#L7640
    > fn build_git_run_args(
[^98]: What the checker refuses beside a missing flag | crates/tillandsias-podman/src/policy.rs#L307-L310
    > if arg == "--privileged" || arg.starts_with("--privileged=") || flag_value(arg, next, "--userns").is_some_and(|value| !is_keep_id(value)) || flag_value(arg, next, "--cap-add").is_some_and(|value| value == "ALL")
[^99]: The gate's pass token names the tree it checked | plan/archive/packets-2026-08.yaml#L48763
    > a green gate now issues a one-shot pass token naming the tree it validated

[^100]: Ownership probe distinguishes keep-id from misleading inspect labels | openspec/litmus-tests/litmus-podman-idiomatic-security-flags.yaml#L41-L64
    > The bind-mounted file discriminates — 1000 with keep-id, 0 without

[^101]: Capability probe ignores command exit status before declaring success | openspec/litmus-tests/litmus-podman-idiomatic-security-flags.yaml#L111-L114
    > expected_behavior: "CAPABILITIES_DROPPED"

[^102]: CA directory creation uses ordinary create_dir_all, followed by refresh decision | crates/tillandsias-headless/src/main.rs#L6257-L6258
    > std::fs::create_dir_all(&certs_dir) .map_err(|e| format!("Failed to create CA directory: {e}"))?;

[^103]: Host derives the control key from the build-time guest digest | crates/tillandsias-secure-channel/src/lib.rs#L157-L182
    > derive_psk(guest_binary_sha256, build_version, wire_version, hop)

[^104]: Why single-process tests could not reveal the host/guest digest mismatch | crates/tillandsias-secure-channel/src/lib.rs#L205-L228
    > The only integration proof is two DISTINCT binaries: a release-built tray and the release guest reaching Ready on a real cold provision.

[^105]: Windows refuses an absent embedded guest digest | crates/tillandsias-windows-tray/src/hvsocket.rs#L25-L43
    > EMBEDDED_GUEST_SHA256.as_ref().ok_or_else(|| {

[^106]: Windows handshake negative control rejects a different guest digest | crates/tillandsias-windows-tray/src/hvsocket.rs#L525-L610
    > a_guest_digest_mismatch_is_refused_not_carried

[^107]: Local acceptance follows upstream acceptance, so a reported success is a durable one | images/git/pre-receive-hook.sh#L6-L8
    > Validates ledger YAML, then synchronously relays the proposed ref transaction
    > upstream before accepting it locally. A client success therefore means the
    > configured upstream has durably accepted the same atomic ref set.
[^109]: Spec: the share lives only in an unlocking keyring, with no persisted fallback share file | openspec/specs/tillandsias-vault/spec.md#L452-L455
    > There is NO persisted fallback share file: where the keyring is unavailable the share stays in process memory or on tmpfs for the life of the process and is gone with it
[^110]: The credential clearer is uninstall-only and has no caller yet | crates/tillandsias-headless/src/vault_bootstrap.rs#L4078-L4082
    > UNINSTALL-ONLY (order 1437-qza3, operator directive 2026-09-27). No reset may call this: the store and the unseal material are operator data that survive every destructive reset
[^111]: The Linux soft reset runs no credential clearer and deletes no store | crates/tillandsias-headless/src/main.rs#L14786-L14788
    > No credential clearer and no store deletion: the store is a host directory the podman reset cannot reach.
[^115]: Open defect: the Windows installer never verifies a cosign signature | plan/index.d/20261008t234534z-1562-leaked-test-creds-and-installer-cosign-yolanda-windows.yaml#L66-L66
    > install-windows.ps1 checks the downloaded zip against SHA256SUMS-windows but never verifies a cosign signature
[^116]: Open defect: nothing verifies the install entry point itself | plan/index.d/20260922t152446z-1361-pwjz-the-entry-point-verifies-everything-but-itself-pirria.yaml#L23-L24
    > (a) the install path verifies its own published cosign bundle before executing, or
[^117]: The mirror hook can refuse pushes by a seed read from the integration branch, when the seed enforces | images/git/pre-receive-hook.sh#L174-L182
    > enforced the push is rejected BEFORE the relay, so nothing reaches upstream
[^118]: A build check refuses any code path that hands a URL to a host browser | scripts/lua/check-no-host-browser-launch.lua#L4-L6
    > host browser. Refuse any call in crates/ that can hand a URL to the host's
[^119]: The spec: evaluation is disabled in this version | openspec/specs/host-browser-mcp/spec.md#L407-L412
    > ### Requirement: browser.eval is disabled by default in v1
[^120]: The secrets spec: podman's secret store is no longer the transport, because it is plaintext on durable disk | openspec/specs/podman-secrets-integration/spec.md#L24-L27
    > secret store is no longer the transport: its file driver, and the copy podman
[^121]: The unseal key is a tmpfs file written for the launch, never a podman secret | crates/tillandsias-headless/src/vault_bootstrap.rs#L5231-L5232
    > the unseal key is a tmpfs file written for this launch, not a podman secret (whose file driver, and every container copy, is on disk).
