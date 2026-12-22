<p align="center">
  Security software engineer based in Naples, Italy, working on open-source tools for cloud security.
</p>

<p align="center">
  <a href="https://www.a3thinker.it"><img src="https://img.shields.io/badge/a3thinker.it-0F766E?style=for-the-badge" alt="a3thinker.it"></a>
  <a href="https://www.linkedin.com/in/luiacuaniello/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
</p>

<hr>

<table>
<tr>
<td width="50%" valign="top">

### PerspectiveGraph
[Repository](https://github.com/luiacuaniello/perspectivegraph) · [Docs](https://docs.a3thinker.it/) · [Live demo](https://demo.a3thinker.it)

An attack-path engine in Go. It fails the pull request that opens a route from the internet
to sensitive data, and checks its own scores against what AWS actually allows. Apache-2.0.

</td>
<td width="50%" valign="top">

### Geryon
[Repository](https://github.com/luiacuaniello/geryon) · Preprint: [*Within Policy: Measuring Action-Level Prompt-Injection Defences on Attacks That Request No New Tool*](https://doi.org/10.5281/zenodo.24745098)

Measuring prompt-injection defences against policy-conformant attacks. Apache-2.0.

</td>
</tr>
</table>

<hr>

### Contributions

<details open>
<summary><b>Model Context Protocol Go SDK</b> (official, maintained with Google)</summary>

<br>

**[Model Context Protocol Go SDK](https://github.com/modelcontextprotocol/go-sdk)** (official, maintained with Google):

- OAuth fixes in the client and the `auth/extauth` handlers, and a conformance scenario
  ([#1418](https://github.com/modelcontextprotocol/go-sdk/pull/1418), [#1419](https://github.com/modelcontextprotocol/go-sdk/pull/1419),
  [#1432](https://github.com/modelcontextprotocol/go-sdk/pull/1432), [#1433](https://github.com/modelcontextprotocol/go-sdk/pull/1433),
  [#1465](https://github.com/modelcontextprotocol/go-sdk/pull/1465))
- A fix for an information leak in the server's bearer-token middleware (`RequireBearerToken`): it sent the token
  verifier's error text to unauthenticated clients, which could reveal internal details such as the address of an
  introspection endpoint ([#1581](https://github.com/modelcontextprotocol/go-sdk/pull/1581))
- Fixes for the 2026-07-28 spec: the Streamable HTTP server accepted `Mcp-Param` headers carrying unencoded
  non-ASCII values ([#1521](https://github.com/modelcontextprotocol/go-sdk/pull/1521)) and could send unrequested notifications
  on `subscriptions/listen` streams ([#1553](https://github.com/modelcontextprotocol/go-sdk/pull/1553)), and the client still ran
  elicitation and sampling handlers for standalone server requests ([#1554](https://github.com/modelcontextprotocol/go-sdk/pull/1554))

</details>

<details open>
<summary><b>Falco</b> (CNCF)</summary>

<br>

**[Falco](https://falco.org) (CNCF)**:

- A fix for `program_output`, which could kill Falco with `SIGPIPE` or silently drop alerts when the program exited
  ([falcosecurity/falco#4042](https://github.com/falcosecurity/falco/pull/4042))
- A fix in the kernel module and the modern eBPF probe: both reported `fchownat` calls made with `AT_SYMLINK_NOFOLLOW`
  as if they had followed the symlink. GNU `chown -h` and `chown -R` pass that flag, and so does `lchown()` on arm64
  ([falcosecurity/libs#3184](https://github.com/falcosecurity/libs/pull/3184))
- Detection of `sitecustomize`/`usercustomize` persistence, MITRE ATT&CK T1546.018
  ([falcosecurity/rules#392](https://github.com/falcosecurity/rules/pull/392))

</details>

<details open>
<summary><b>OpenShell</b> (CNCF, started at NVIDIA)</summary>

<br>

**[OpenShell](https://github.com/ai-openshell/openshell) (CNCF, started at NVIDIA)**, a sandboxed runtime for AI agents:

- A fix in the gateway's driver launcher (Rust): on macOS, every start logged a false authentication failure on the
  compute driver's socket. The launcher closed its readiness connection before the driver could read the peer's
  process ID; it now keeps that connection and uses it for the gRPC channel
  ([#6777](https://github.com/ai-openshell/openshell/pull/6777))
- Found that the documented Homebrew uninstall left the gateway database, the credential encryption key and the TLS
  private keys on disk ([#6548](https://github.com/ai-openshell/openshell/issues/6548), fixed in
  [#6746](https://github.com/ai-openshell/openshell/pull/6746))

</details>

<details open>
<summary><b>Trivy</b> (Aqua Security)</summary>

<br>

**[Trivy](https://trivy.dev) (Aqua Security)**:

- Oracle Linux 10 support. Its advisories were dropped when the vulnerability database was built, so Trivy
  reported no vulnerabilities on Oracle Linux 10 images
  ([aquasecurity/trivy-db#711](https://github.com/aquasecurity/trivy-db/pull/711)), plus its end-of-life date in the
  scanner ([aquasecurity/trivy#11601](https://github.com/aquasecurity/trivy/pull/11601))
- A fix for Amazon Linux scans: official packages whose RPM vendor Trivy didn't recognize, Amazon Corretto among
  them, were skipped as third-party, so their vulnerabilities went unreported
  ([aquasecurity/trivy#11774](https://github.com/aquasecurity/trivy/pull/11774)), plus a test that third-party
  packages don't get their installed files collected
  ([aquasecurity/trivy#11893](https://github.com/aquasecurity/trivy/pull/11893))

</details>

<details open>
<summary><b>Gemini CLI</b> (Google)</summary>

<br>

**[Gemini CLI](https://github.com/google-gemini/gemini-cli) (Google)**: root-caused a startup crash under the macOS Seatbelt sandbox,
an unhandled async `fs.watch` error plus trust settings the sandbox could no longer save; both fixes build on the analysis
([#28598](https://github.com/google-gemini/gemini-cli/issues/28598), fixed in [#30143](https://github.com/google-gemini/gemini-cli/pull/30143)
and [#30164](https://github.com/google-gemini/gemini-cli/pull/30164)). Also found that auto-update ran `npm install -g` when a source
checkout was run from outside the clone ([#30209](https://github.com/google-gemini/gemini-cli/issues/30209), fixed in
[#30315](https://github.com/google-gemini/gemini-cli/pull/30315))

</details>
