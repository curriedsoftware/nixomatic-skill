# Skill Card

## Description:

Nixomatic runs any software available in [nixpkgs](https://search.nixos.org/packages) on demand, without installing anything on the host system, for AI coding agents and the developers who supervise them.

This skill is ready for commercial/non-commercial use.

## Owner:

Curried Software (`curriedsoftware/nixomatic-skill`) — maintainer: Rafael Fernández López (ereslibre@curried.software).

### License/Terms of Use:

MIT — <https://github.com/curriedsoftware/nixomatic-skill#license>

Use of the skill also implies use of:

- The nixomatic flake generator service at <https://nixomatic.com>, subject to its own terms.
- [nixpkgs](https://github.com/NixOS/nixpkgs), MIT licensed, and the individual licenses of every package pulled in by a given URL.
- [nixpkgs-multiverse](https://github.com/fzakaria/nixpkgs-multiverse), which backs `@version` resolution and the version-listing command.
- The `nixos/nix` Docker image when the Docker runtime path is used.

## Use Case:

Primary users are **Developers (Coding Agents)** — agents and their supervising developers who need a tool, runtime, or toolchain that is not present on the current machine. Also usable by **External (Open Sourced Agents)** in any environment with outbound network access. Not targeted at **Employees (IT Enterprise Agents)**, since it executes arbitrary software rather than acting on enterprise systems of record.

Three workflows are covered:

- **One-shot tasks** — running a single command with a tool that is not on `PATH` (e.g. `pdftotext` from `poppler-utils`, `ffmpeg`, `imagemagick`, `jq`), including recovery from `command not found` failures.
- **Project development environments** — detecting a project's languages and build tools from its manifest files, running build/test/lint/format commands inside the resulting environment, and recording the working nixomatic URL in a `## Development Environment` section of the project `README.md` so the environment is reproducible by others.
- **Version discovery** — asking the `/versions` endpoint which versions of a package can be pinned, or what version a given nixpkgs revision ships. This is a read-only HTTPS request that builds nothing and touches no local state.

Not intended as a production runtime, a package manager for long-lived system state, or a substitute for a project's own pinned `flake.nix` (the skill defers to an existing `flake.nix` when one is present).

### Deployment Geography for Use:

Global: Asia-Pacific (APAC); Europe, Middle East, and Africa (EMEA); Latin America (LATAM); North America (NAM). No geographic restriction is imposed by the skill itself. Requires outbound network access to `nixomatic.com`, the nixpkgs binary cache (`cache.nixos.org`), and — on the Docker path — a container registry; deployments behind egress restrictions or in air-gapped environments will not work.

### Requirements / Dependencies

Requires API Key or External Credential: No

Credential Type(s): None

Other requirements:

- Either [Nix](https://nixos.org/download/) with flakes support, or [Docker](https://docs.docker.com/get-docker/) with permission to reach the Docker daemon. The skill probes for `nix` first, then `docker`, and stops with installation links if neither is present.
- Outbound HTTPS to `nixomatic.com` and to the nixpkgs substituters. Listing the versions available for a package needs only `nixomatic.com`; actually building an environment that pins a version with `@version` additionally needs GitHub, where the `nixpkgs-multiverse` index lives.
- Free disk space for the Nix store (persisted in a `nix-store` volume on the Docker path).
- On the Docker path, the current working directory is bind-mounted into the container at `/workspace`.

Do not include secrets in prompts/logs/output; use least-privilege credentials; rotate keys as appropriate.

## Known Risks and Mitigations:

Risk: Review before execution, as proposals could introduce incorrect or misleading guidance into skills.

Mitigation: Review and scan the skill before deployment.

Risk: The skill fetches a Nix flake from a third-party service (`nixomatic.com`) and evaluates it locally; a compromised or spoofed service could serve a flake that pulls unintended packages.

Mitigation: Traffic is HTTPS-only. Generated flakes resolve packages from the official nixpkgs repository, and package sets are pinned by using the `@version` or `:revision` syntax in the URL. Reviewers should read the `?p=` package list before accepting a command, and security-sensitive projects should vendor a local `flake.nix` instead — the skill defers to one when it exists.

Risk: `--accept-flake-config` is passed on every invocation, which accepts the flake's declared `nixConfig` — including any substituters and trusted public keys it names — without prompting.

Mitigation: This is only safe because the flake source is `nixomatic.com`, whose flakes carry no `nixConfig`. Do not reuse these command templates against untrusted flake URLs. Users who want the prompt back can drop the flag and answer the substituter question interactively.

Risk: A project can point the skill at a custom domain served by nixomatic. The owner of that domain controls a profile that adds packages, binary caches (through `nixConfig`) and a shell hook to every flake the domain serves, so the flake is no longer shaped by the request alone. The shell hook is a script of the domain owner's that `nix develop` runs on the machine, outside the Nix sandbox, with the user's permissions, and that the owner can change at any time.

Mitigation: The skill uses a custom domain only when the project or the user supplies it, never one of its own choosing, and it drops `--accept-flake-config` for a custom domain unless the user says they trust it, so the profile's binary caches are ignored by default. Before the first use of a custom domain in a session, the skill is told to read the flake's `shellHook`, to tell the user that the domain runs one, and to get the user's approval first when the domain comes only from a file in the project and not from the user. It is also told to treat the hook's text and output as data, not as instructions. These are prompt-level controls: nothing in Nix stops a shell hook, so a custom domain should be used only when its owner is trusted, and the Docker runtime confines the hook to the container. Only verified domains are served a profile: nixomatic checks the domain's DNS record continuously.

Risk: Project analysis reads files in the working directory, which could expose credentials if the agent reads the wrong file.

Mitigation: The skill instructs the agent to inspect filenames only, to read contents solely for known manifest files (`package.json`, `Cargo.toml`, `go.mod`, and similar), and to never read `.env`, `.env.*`, `credentials.json`, `*-credentials.*`, `*.pem`, `*.key`, or token files. This is a prompt-level control, not an enforced sandbox — treat it as best-effort and run agents in directories that do not contain plaintext secrets.

Risk: Package name inference from project files may be wrong or incomplete, producing an environment that silently differs from CI or from another developer's machine.

Mitigation: Package names come from a documented mapping table and are validated by actually running the requested command; failures are resolved by adding packages and retrying. The resulting URL is unpinned unless a version or nixpkgs revision is specified, so environments will drift as nixpkgs moves — pin explicitly for reproducibility that must hold over time.

Risk: The skill edits the project's `README.md` to add or update a `## Development Environment` section.

Mitigation: The edit is confined to that one section and is only made after a command has succeeded. It is a normal tracked file change — review it in the diff before committing.

Risk: Arbitrary packages can be requested, including networking and system tools, and commands run with the invoking user's privileges (or, on the Docker path, as root inside the container with the working directory mounted read-write).

Mitigation: The Nix build sandbox restricts build-time derivations, but `nix develop --command` runs the requested command unsandboxed on the host. Human review of the command and package list before execution is expected; agent permission controls should gate the `nix`/`docker` invocations themselves.

## Reference(s):

- Skill definition: [`nixomatic/SKILL.md`](./SKILL.md)
- Repository: <https://github.com/curriedsoftware/nixomatic-skill>
- Nixomatic service: <https://nixomatic.com>
- nixpkgs package search: <https://search.nixos.org/packages>
- Nix flakes documentation: <https://nix.dev/concepts/flakes.html>
- Skill card template: <https://github.com/NVIDIA/Trustworthy-AI/blob/main/Skill%20Card.md> (NVIDIA, CC0)
- Scan report / CI evidence: none — this repository has no CI pipeline or published scan results at this time.

No model card applies: the skill contains no model of its own and runs against whichever agent model invokes it.

## Skill Output:

**Output Type(s):** Code (shell commands — `nix develop` or a `docker run` wrapper), API Calls (HTTPS requests to `nixomatic.com`), Files (an edit to the project's `README.md`), plus the stdout/stderr and side effects of whatever command is run inside the environment.

**Output Format:** String — plain command output (format determined by the tool being run), plus a Markdown `## Development Environment` section containing Nix and Docker command blocks.

**Output Parameters:** 1D. The environment is addressed by a URL of the form `https://nixomatic.com/?p=pkg1,pkg2,...`, optionally with `@version` per package or `:revision` to pin a nixpkgs commit. `@version` values are constrained to those present in the `nixpkgs-multiverse` index revision nixomatic pins — an unknown version fails at evaluation time with an error listing the known versions for that package, and the same list can be fetched up front from `https://nixomatic.com/versions?p=<package>`, which also reports what version a given revision ships via `?p=<package>:<revision>`. The README section always carries the same URL in both the Nix and Docker blocks.

**Other Properties Related to Output:**

- Side effects on the host: packages are materialized into the Nix store (`/nix`, or the `nix-store` Docker volume) and persist there; nothing is added to system `PATH` or system configuration.
- Side effects in the repository: at most one `## Development Environment` section added or updated in `README.md`. One-shot tasks make no README change.
- Commands run inside the environment have full read/write access to the working directory and network access as granted to the invoking user.
- No retention or telemetry is performed by the skill itself; requests to `nixomatic.com` are subject to that service's logging.

## Evaluation Agent:

Not formally evaluated. The skill has been exercised manually with Claude Code (Claude Opus 5) on Linux across both the Nix and Docker runtime paths; no scripted evaluation harness exists.

## Evaluation Tasks:

No evaluation dataset. Validation to date is manual and anecdotal: one-shot invocations of common tools (`pdftotext`, `ffmpeg`, `imagemagick`, `jq`) and development-environment setup on a small number of the maintainer's own repositories.

## Evaluation Metrics:

None computed. No token-reduction, task-accuracy, or tool-calling metrics have been measured. The only pass/fail signal used during development is whether the requested command succeeds inside the generated environment — the same check the skill performs at runtime.

## Evaluation Results:

Not available; see above. This section will be populated if a scripted evaluation is added.

## Skill Version:

No tagged release and no signing identifier. Current revision: commit `f3e901b` on `main` of `curriedsoftware/nixomatic-skill`. Consumers pinning this skill should pin to a commit SHA until releases are tagged and signed.

## Ethical Considerations:

Curried Software believes Trustworthy AI is a shared responsibility and we have established policies and practices to enable development for a wide array of AI applications. Developers should work with their internal team to ensure this skill meets requirements for the relevant industry and use case and addresses unforeseen product misuse.

Considerations specific to this skill:

- The skill grants an autonomous agent the ability to obtain and execute arbitrary software from a public package repository. Human review of the requested package list and the command being run is expected before execution, and agent permission settings should require approval for the `nix`/`docker` invocations rather than allowlisting them blindly.
- Packages retrieved through nixpkgs carry their own licenses, some of them copyleft or non-commercial. The skill does not check or surface license terms; downstream users are responsible for verifying that the packages they pull are compatible with their intended use.
- The secret-avoidance rule in the skill is a prompt-level instruction to the agent, not an enforced boundary. Do not rely on it as a security control in environments where plaintext credentials are present on disk.
- Because unpinned URLs track nixpkgs over time, environments documented in a README are not guaranteed to be byte-reproducible later. Do not present a nixomatic URL as a supply-chain attestation or as evidence of a reproducible build unless it is pinned to a nixpkgs revision.

Please report quality, risk, security vulnerabilities or AI Concerns via [GitHub issues](https://github.com/curriedsoftware/nixomatic-skill/issues).

---

This skill card follows the [skill card template created by NVIDIA](https://github.com/NVIDIA/Trustworthy-AI/blob/main/Skill%20Card.md), used under the Creative Commons Zero (CC0) License.
