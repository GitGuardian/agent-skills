# Changelog

## [0.10.0](https://github.com/GitGuardian/agent-skills/compare/v0.9.0...v0.10.0) (2026-12-14)


### Features

* **manage-honeytokens:** browser rung and self-trigger triage ([9497598](https://github.com/GitGuardian/agent-skills/commit/9497598aae671d5bc87a35a10afb6d1a3943d8cc))
* **skills:** add manage-honeytokens ([2c5b89b](https://github.com/GitGuardian/agent-skills/commit/2c5b89be04d4fca8e608a680904bbbdf7c4e1500))
* **skills:** add manage-honeytokens to disseminate decoy tokens and rotate/revoke them at scale ([18c6969](https://github.com/GitGuardian/agent-skills/commit/18c696932271858b73364accae502c83eafd4c16))


### Bug Fixes

* **manage-honeytokens:** align ggmcp tool description with 0.9 and privacy mode ([e458fec](https://github.com/GitGuardian/agent-skills/commit/e458fec65c937ca3e82a91d44097c1c7482b85d4))
* **manage-honeytokens:** pin the skills CLI and skill-creator source in the eval README ([5dd15c9](https://github.com/GitGuardian/agent-skills/commit/5dd15c91a02dd38d87e64f6b5bfd76eeb3d3603e))

## [0.9.0](https://github.com/GitGuardian/agent-skills/compare/v0.8.0...v0.9.0) (2026-11-20)


### ⚠ BREAKING CHANGES

* **triage-incidents:** require ggmcp 0.8 and use its tool names ([#151](https://github.com/GitGuardian/agent-skills/issues/151))

### Features

* **triage-incidents:** require ggmcp 0.8 and use its tool names ([#151](https://github.com/GitGuardian/agent-skills/issues/151)) ([84377f0](https://github.com/GitGuardian/agent-skills/commit/84377f0c8d9aded0a9b90e9f7ca395726dee3242))


### Bug Fixes

* **remediation:** match the ggmcp 0.8 workflow shape and drop older-server wording ([#155](https://github.com/GitGuardian/agent-skills/issues/155)) ([1ae5001](https://github.com/GitGuardian/agent-skills/commit/1ae50013fe518c9724148ac4e924c7226532d67a))

## [0.8.0](https://github.com/GitGuardian/agent-skills/compare/v0.7.0...v0.8.0) (2026-11-06)


### Features

* **remediation:** replace the per-secret-type appendix with a credential-lifecycle section ([#150](https://github.com/GitGuardian/agent-skills/issues/150)) ([d944e8a](https://github.com/GitGuardian/agent-skills/commit/d944e8ab90c88c80d32d4d6a62ca654070bcca87))


### Bug Fixes

* **create-honeytokens:** plant without exposing values to the agent ([#145](https://github.com/GitGuardian/agent-skills/issues/145)) ([cb1e94c](https://github.com/GitGuardian/agent-skills/commit/cb1e94ca1f4efe38b36bf88208489d73a78e1fa8))
* prefer hooks for recurring secret scans ([#140](https://github.com/GitGuardian/agent-skills/issues/140)) ([c616f01](https://github.com/GitGuardian/agent-skills/commit/c616f01cc4fda0792ffb5eb748f2590d7850e4b6))
* **triage:** select occurrence tools by scope ([#136](https://github.com/GitGuardian/agent-skills/issues/136)) ([c6fdb45](https://github.com/GitGuardian/agent-skills/commit/c6fdb45ac53f6b75c200fb241f93192d1460fd0f))

## [0.7.0](https://github.com/GitGuardian/agent-skills/compare/v0.6.2...v0.7.0) (2026-10-29)


### Features

* **kiro:** add Agent Plugins manifest at the repo root ([#147](https://github.com/GitGuardian/agent-skills/issues/147)) ([8119fed](https://github.com/GitGuardian/agent-skills/commit/8119fed68647b58bd3132f8aa4587a89fa1d5fe3))
* **skills:** declare standalone license and compatibility metadata ([#137](https://github.com/GitGuardian/agent-skills/issues/137)) ([425e5ac](https://github.com/GitGuardian/agent-skills/commit/425e5ac0a1f4f7b05e1e2d6b899a37007064cc3a))

## [0.6.2](https://github.com/GitGuardian/agent-skills/compare/v0.6.1...v0.6.2) (2026-08-31)


### Bug Fixes

* pin installer URLs and reject invisible characters in skill prose ([1f2bb73](https://github.com/GitGuardian/agent-skills/commit/1f2bb734efc7dd21cf0e9c3af325085cfce427dd))
* pin the ggshield install-script URLs to a release tag ([62b9a7f](https://github.com/GitGuardian/agent-skills/commit/62b9a7faddece4c00aad990a34459f2f6a08c5db))

## [0.6.1](https://github.com/GitGuardian/agent-skills/compare/v0.6.0...v0.6.1) (2026-08-25)


### Bug Fixes

* **kiro:** register the Kiro mirror with Release Please ([#109](https://github.com/GitGuardian/agent-skills/issues/109)) ([c6eb1b6](https://github.com/GitGuardian/agent-skills/commit/c6eb1b617014e767c7f2b50e18ba85b599fc14fd))

## [0.6.0](https://github.com/GitGuardian/agent-skills/compare/v0.5.1...v0.6.0) (2026-08-21)


### Features

* declare license and compatibility on every skill ([#105](https://github.com/GitGuardian/agent-skills/issues/105)) ([b02fb41](https://github.com/GitGuardian/agent-skills/commit/b02fb414f3b421e1e91c8132b21dc9dda455c0f2))
* prioritize package managers and standalone build over pip/pipx ([#82](https://github.com/GitGuardian/agent-skills/issues/82)) ([3e3664f](https://github.com/GitGuardian/agent-skills/commit/3e3664fa78bf374d80a7f0863b2d1c333086a90c))


### Bug Fixes

* **kiro:** migrate power to the Agent Plugins format with a skills mirror ([#107](https://github.com/GitGuardian/agent-skills/issues/107)) ([373bffe](https://github.com/GitGuardian/agent-skills/commit/373bffe4a9d105fb5333ea8b4881bce655260c3d))

## [0.5.1](https://github.com/GitGuardian/agent-skills/compare/v0.5.0...v0.5.1) (2026-08-20)


### Documentation

* document the agents.gitguardian.com curl installer ([#96](https://github.com/GitGuardian/agent-skills/issues/96)) ([61bfd4e](https://github.com/GitGuardian/agent-skills/commit/61bfd4e005479effc96af2b69040f96989d198f7))
* label the skills distribution beta until the GA gates close ([#103](https://github.com/GitGuardian/agent-skills/issues/103)) ([815a70d](https://github.com/GitGuardian/agent-skills/commit/815a70d042cfdb35d9451d7fb164ef786a7c01c0))

## [0.5.0](https://github.com/GitGuardian/agent-skills/compare/v0.4.1...v0.5.0) (2026-07-06)


### Features

* bump eval target models to opus 4.8 and gpt-5.5 ([#92](https://github.com/GitGuardian/agent-skills/issues/92)) ([59349f3](https://github.com/GitGuardian/agent-skills/commit/59349f3f8d48493982320d636accf92c59193906)), closes [#91](https://github.com/GitGuardian/agent-skills/issues/91)
* overlay customer custom remediation workflow onto the doctrine ([#93](https://github.com/GitGuardian/agent-skills/issues/93)) ([b7c2ba8](https://github.com/GitGuardian/agent-skills/commit/b7c2ba839d8fdeb4b27d18689a76945ca64e433d))


### Documentation

* split Claude Code plugin install commands into separate blocks ([#95](https://github.com/GitGuardian/agent-skills/issues/95)) ([1c9017e](https://github.com/GitGuardian/agent-skills/commit/1c9017eef869d1b8a1e594699c4ad922ff9d72ee))

## [0.4.1](https://github.com/GitGuardian/agent-skills/compare/v0.4.0...v0.4.1) (2026-06-23)


### Bug Fixes

* lead with --method oob for headless auth across skills ([#88](https://github.com/GitGuardian/agent-skills/issues/88)) ([796848e](https://github.com/GitGuardian/agent-skills/commit/796848e078d0a9074e8bba26f5061288581d6706))
* validity never short-circuits triage in remediation doctrine ([#90](https://github.com/GitGuardian/agent-skills/issues/90)) ([4c2b0b7](https://github.com/GitGuardian/agent-skills/commit/4c2b0b74200e9f0330720932c36fe09753706370))

## [0.4.0](https://github.com/GitGuardian/agent-skills/compare/v0.3.0...v0.4.0) (2026-06-23)


### Features

* cover AI-assistant hooks and add hook-family router in install-hooks ([#85](https://github.com/GitGuardian/agent-skills/issues/85)) ([14b7737](https://github.com/GitGuardian/agent-skills/commit/14b77378fa9ca4549f50cfb862dc450df9265ef6))

## [0.3.0](https://github.com/GitGuardian/agent-skills/compare/v0.2.0...v0.3.0) (2026-06-17)


### Features

* add triage-incidents skill ([#71](https://github.com/GitGuardian/agent-skills/issues/71)) ([780c404](https://github.com/GitGuardian/agent-skills/commit/780c40459fa26a51ed6c06a53475aab2b0a88093))

## [0.2.0](https://github.com/GitGuardian/agent-skills/compare/v0.1.7...v0.2.0) (2026-06-15)


### Features

* switch all MCP configs to hosted server ([#73](https://github.com/GitGuardian/agent-skills/issues/73)) ([9ce7f0b](https://github.com/GitGuardian/agent-skills/commit/9ce7f0b091046b4d4eb6b187374171667188490b))

## [0.1.7](https://github.com/GitGuardian/agent-skills/compare/v0.1.6...v0.1.7) (2026-05-31)


### Features

* add install-git-hooks skill ([#68](https://github.com/GitGuardian/agent-skills/issues/68)) ([a2e7654](https://github.com/GitGuardian/agent-skills/commit/a2e76542753fc17697d18623d6ae501a1f672203))


### Bug Fixes

* drop redundant security contact_link ([#67](https://github.com/GitGuardian/agent-skills/issues/67)) ([5d01521](https://github.com/GitGuardian/agent-skills/commit/5d015214c1515ba91a163ee1bec142ddb48606bc))
* make blank issues public and surface security policy in chooser ([#66](https://github.com/GitGuardian/agent-skills/issues/66)) ([ba36ed1](https://github.com/GitGuardian/agent-skills/commit/ba36ed10623e2b383a7563542bc4e9c72c780cba))


### Documentation

* add VS Code (GitHub Copilot) install instructions ([#58](https://github.com/GitGuardian/agent-skills/issues/58)) ([f3642a6](https://github.com/GitGuardian/agent-skills/commit/f3642a628dc99328aaec1d48a3a7741a1d98e88b))
* improve README layout ([#63](https://github.com/GitGuardian/agent-skills/issues/63)) ([19f9563](https://github.com/GitGuardian/agent-skills/commit/19f9563f05c71b72604397e302267117ede2ddc1))
* **skills:** add docs.gitguardian.com/llms.txt fallback to every Troubleshooting section ([#48](https://github.com/GitGuardian/agent-skills/issues/48)) ([3c5fd31](https://github.com/GitGuardian/agent-skills/commit/3c5fd318d4188774dfd5b796a97cbb7e210d9156))

## [0.1.6](https://github.com/GitGuardian/agent-skills/compare/v0.1.5...v0.1.6) (2026-05-31)


### Features

* **scan-secrets:** mandate ggshield CLI over the MCP scan_secrets tool ([#59](https://github.com/GitGuardian/agent-skills/issues/59)) ([4791eb2](https://github.com/GitGuardian/agent-skills/commit/4791eb28b31a6345cf7c72957fc93f6d261b48fe))

## [0.1.5](https://github.com/GitGuardian/agent-skills/compare/v0.1.4...v0.1.5) (2026-05-31)


### Features

* **skills:** clean frontmatter descriptions, add command-handoff metadata and When Not to Use sections ([#54](https://github.com/GitGuardian/agent-skills/issues/54)) ([6813385](https://github.com/GitGuardian/agent-skills/commit/6813385128abe0d42d719ed19117d7a605654b29))

## [0.1.4](https://github.com/GitGuardian/agent-skills/compare/v0.1.3...v0.1.4) (2026-05-24)


### Features

* add scan-machine skill for endpoint credential scans ([#21](https://github.com/GitGuardian/agent-skills/issues/21)) ([0d493f8](https://github.com/GitGuardian/agent-skills/commit/0d493f8151b4381946e310d87e017a64c738603b))

## [0.1.3](https://github.com/GitGuardian/agent-skills/compare/v0.1.2...v0.1.3) (2026-05-24)


### Features

* distribute the plugin via Codex's marketplace ([#23](https://github.com/GitGuardian/agent-skills/issues/23)) ([d5bb1b9](https://github.com/GitGuardian/agent-skills/commit/d5bb1b9a188d5dbc1d98a0da21a14dadfc92bcc8))

## [0.1.2](https://github.com/GitGuardian/agent-skills/compare/v0.1.1...v0.1.2) (2026-05-23)


### Features

* extract `references/ggshield-cli-setup.md` so all skills share one CLI install/auth/headless flow instead of duplicating it ([#19](https://github.com/GitGuardian/agent-skills/issues/19)) ([760ef80](https://github.com/GitGuardian/agent-skills/commit/760ef809a1463d3c43c50fe62fc054c547ae265c))
* **scan-secrets:** add a direct-download install tier with `gh release download` plus `curl` / `wget` / PowerShell fallbacks and per-OS artifacts (`.pkg`, `.deb`, `.rpm`, `.msi`, `.tar.gz`) for machines without a usable package manager ([#19](https://github.com/GitGuardian/agent-skills/issues/19)) ([760ef80](https://github.com/GitGuardian/agent-skills/commit/760ef809a1463d3c43c50fe62fc054c547ae265c))

## [0.1.1](https://github.com/GitGuardian/agent-skills/compare/v0.1.0...v0.1.1) (2026-05-23)


### Features

* add check-hmsl skill for looking up known credentials ([#22](https://github.com/GitGuardian/agent-skills/issues/22)) ([7b6443d](https://github.com/GitGuardian/agent-skills/commit/7b6443de521354b6bf7ba9a853281308ed2cbf3d))

## [0.1.0](https://github.com/GitGuardian/agent-skills/releases/tag/v0.1.0) (2026-05-22)

### Features

* add scan-secrets skill for detecting hardcoded secrets with ggshield across files, directories, git history, commits, Docker images, and PyPI packages
* add create-honeytokens skill for generating AWS decoy credentials and guiding safe planting strategies
* bundle GitGuardian Developer MCP server configuration for Claude Code and Cursor
* add Claude Code and Cursor plugin manifests, marketplace metadata, and the GitGuardian logo asset
* add cross-agent installation support through skills.sh

### Documentation

* document installation flows for Claude Code, Cursor, Kiro, and other agents
* add repository-wide contributor guidance in AGENTS.md, with CLAUDE.md as a symlink entry point
* document skill structure, naming conventions, release policy, and plugin distribution rules

### CI

* add validation for plugin manifests, skill frontmatter, the agent-skills spec, install-flow sanity tests, and repository secret scanning
