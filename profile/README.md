<div align="center">
  <a href="https://www.pipelex.com/"><img src="https://raw.githubusercontent.com/Pipelex/pipelex/main/.github/assets/logo.png" alt="Pipelex Logo" width="400" style="max-width: 100%; height: auto;"></a>

  <br/>
  <br/>
  <h2 align="center">Turn your expertise into an AI-powered App, MCP or API</h2>

  <div>
    <a href="https://go.pipelex.com/demo"><strong>Demo</strong></a> -
    <a href="https://docs.pipelex.com/"><strong>Documentation</strong></a> -
    <a href="https://mthds.sh"><strong>Hub</strong></a> -
    <a href="https://go.pipelex.com/discord"><strong>Discord</strong></a>
  </div>
</div>

<br/>

<!-- onboarding: front-door -->
<!-- Generated from the Pipelex onboarding source; this region is replaced from https://raw.githubusercontent.com/Pipelex/.github/main/onboarding/rendered/front-door--open_source-org.md — do not edit it here. -->
## Quick start

Pipelex lets you build AI methods with your coding agent and run them anywhere: as an MCP for chatbots, as a webapp for people, or via API for your software.

**1. Sign up at [app.pipelex.com](https://app.pipelex.com).**

**2. Save your Pipelex key.** Run this once in a terminal, for every agent:

```bash
npx -y @pipelex/code-mcp@latest login
```

It opens [app.pipelex.com](https://app.pipelex.com) in your browser, creates a key for your organization and saves it on your machine, where the Pipelex tools find it in every agent. It needs Node.js 24.14.1 or later on your `PATH`, as the plugin does, so check with `node --version` first. In Windows PowerShell, type `npx.cmd` where this line says `npx`.

**3. Install the Pipelex Code plugin in your coding agent.** The plugin gives your agent the skills that build methods, run them and put them in your software, a hook that checks every edit, and the Pipelex tools.

<details open><summary><b>Claude Code</b></summary>

```bash
claude plugin marketplace add Pipelex/pipelex-plugins
claude plugin install pipelex-code@pipelex-plugins
```

The plugin loads in your next Claude Code session; in a session already open, run `/reload-plugins`. The skills, the hook that checks every edit and the Pipelex tools load with it. The Pipelex tools use the key the login saved. To have the hook validate your methods too, run `/plugin configure pipelex-code@pipelex-plugins` in a session and paste a key (create one in your console at [app.pipelex.com](https://app.pipelex.com)): Claude Code stores it in your system keychain and hands it to the hook and to the Pipelex tools, in place of the login's key. Requires Claude Code 2.1.139 or later. The plugin's hook and the Pipelex tools run on Node.js, so you need Node.js 24.14.1 or later on your `PATH`.

Claude Code also loads what you have added to your Claude account, so if you added the Pipelex MCP to Claude, Claude Code has it too. An agent with the plugin does not need the Pipelex MCP, and there is nothing to turn off: when both are present, the Pipelex MCP defers to the plugin's tools.

</details>

<details open><summary><b>Codex</b></summary>

```bash
codex plugin marketplace add Pipelex/pipelex-plugins
codex plugin add pipelex-code@pipelex-plugins
```

Then start Codex. Its first session with the plugin opens a **Hooks need review** screen, because Codex runs no hook until you trust it: choose **Review hooks** to read the Pipelex hook and trust it, or **Trust all and continue**. The Pipelex tools use the key the login saved. To have the hook validate your methods too, export a key in your shell profile, `export PIPELEX_API_KEY=plx_sk_...` (create one in your console at [app.pipelex.com](https://app.pipelex.com)): Codex hands it to the hook and to the Pipelex tools, in place of the login's key. Requires Codex 0.141 or later, on macOS or Linux. The plugin's hook and the Pipelex tools run on Node.js, so you need Node.js 24.14.1 or later on your `PATH`.

</details>

<details open><summary><b>Mistral Vibe</b></summary>

If you set `PIPELEX_HOME`, add `--env PIPELEX_HOME=<folder>` to the `vibe mcp add` line before you run it: Vibe hands the Pipelex tools none of your shell's variables, and a second `vibe mcp add pipelex-code` is refused.

```bash
# Get the plugin and link it into Vibe's plugins folder
git clone https://github.com/Pipelex/pipelex-plugins.git ~/.local/share/pipelex-plugins
mkdir -p "${VIBE_HOME:-$HOME/.vibe}/plugins"
ln -s ~/.local/share/pipelex-plugins/pipelex-code-vibe "${VIBE_HOME:-$HOME/.vibe}/plugins/pipelex-code"

# Add the Pipelex tools to Vibe
vibe mcp add pipelex-code --transport stdio --command npx --arg=-y --arg @pipelex/code-mcp@latest --startup-timeout-sec 60
```

Then start a new Vibe session, where `/plugins` lists the plugin. Vibe has no plugin marketplace, so it loads the plugin from your copy of its repository, and the Pipelex tools go in your Vibe configuration, which starts them in your project. The tools use the key the login saved; to have the hook validate your methods too, export the key in the shell you start Vibe from, `export PIPELEX_API_KEY=plx_sk_...` (create one in your console at [app.pipelex.com](https://app.pipelex.com)). Requires Mistral Vibe 3.0.4 or later, on macOS or Linux. The plugin's hook and the Pipelex tools run on Node.js, so you need Node.js 24.14.1 or later on your `PATH`.

</details>

**4. Ask your agent for the method you want.**

> Design a method that reads an invoice PDF and returns the supplier, the total and the line items. Then run it on `~/Downloads/invoice.pdf` and save it to my Pipelex account.

`/pipelex-design` writes the method, the hook checks it on every edit, `/pipelex-run` starts it and prints a run id you can come back to, and `/pipelex-catalog` saves it to your account, where your chatbot can run it too. Mistral Vibe names the plugin's skills after it: `/pipelex-code:pipelex-design` and so on.

**Run your methods from your chatbot.** The Pipelex MCP is a connector for your chatbot (ChatGPT, Claude): it gives it access to the Pipelex service, so it can list the methods saved in your account and run them right in the conversation. Your methods become your chatbot's tools. To build a method, use the Pipelex Code plugin in a coding agent such as Claude Code, Codex or Mistral Vibe, as in steps 2 to 4 above.

Add the Pipelex MCP in your chatbot's settings by the address below — in Claude, that is **Add custom connector** — then sign in with your Pipelex account when asked. Nothing to install and no key: the Pipelex MCP runs on your signed-in session.

```
https://mcp.pipelex.com/mcp
```

Then ask your chatbot:

> What methods do I have?
>
> Run the invoice method on https://raw.githubusercontent.com/Pipelex/pipelex-cookbook/main/assets/extract_proof_of_purchase/restaurant_invoice.pdf

You get a run id straight away, and you can ask for its status, its results or the files it produced at any time.

Give the file as a URL the Pipelex MCP can reach. In ChatGPT you can attach it to the conversation instead and ask for a run on it; Claude has no way yet to hand the Pipelex MCP a file you attached.

**The other two ways, built by your agent too.** Ask it for a webapp around the method, and `/pipelex-scaffold` creates a new app from the [method-app template](https://github.com/Pipelex/pipelex-sdk/tree/main/method-apps) and leaves it running on your machine. Ask it to call the method from your TypeScript or Python code, and `/pipelex-integrate` generates the method's types and one typed call that runs it, through the TypeScript SDK [`@pipelex/sdk`](https://www.npmjs.com/package/@pipelex/sdk) or the Python SDK [`pipelex-sdk`](https://pypi.org/project/pipelex-sdk/). Any other software runs a method via API through `POST /v1/start`, with any HTTP client.

**Next:** [what Pipelex is](https://go.pipelex.com/product) · [documentation](https://go.pipelex.com/docs) · [your console](https://app.pipelex.com) · [Discord](https://go.pipelex.com/discord)

Prefer to run it yourself? The [Pipelex runtime](https://github.com/Pipelex/pipelex) runs your methods from your terminal, either on the hosted Pipelex API once `pipelex login` has saved your key, or on your own machine against the model providers you choose. It and the rest of our repositories are listed below.
<!-- /onboarding -->

## What a method looks like

A method is a reusable, typed AI procedure, written in [MTHDS](https://mthds.ai/latest/), an open standard, and saved as a `.mthds` file. Each step is explicit, each output is structured, and every run is repeatable.

```toml
domain    = "articles"
main_pipe = "summarize_article"

[pipe.summarize_article]
type        = "PipeLLM"
description = "Summarize an article for a given audience"
inputs      = { article = "Text", audience = "Text" }
output      = "Text"
prompt      = "Summarize $article in three bullet points for $audience."
```

From here, Pipelex handles model routing across providers, structured output parsing, and pipeline orchestration.

## Run it yourself

The [Pipelex runtime](https://github.com/Pipelex/pipelex) runs methods from your terminal, either on the hosted Pipelex API once `pipelex login` has saved your key, or on your own machine against the model providers you choose or a local model; its README carries the install, the configuration and the first run. [`pipelex-api`](https://github.com/Pipelex/pipelex/tree/main/api), in the runtime's repository, is the runner API you host yourself, and the editor extension highlights and checks `.mthds` files, from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=pipelex.pipelex) or the [Open VSX Registry](https://open-vsx.org/extension/Pipelex/pipelex) for Cursor, Windsurf and other VS Code forks.

## Repositories

**Build and run your methods**

| Repository | Description |
|:-----------|:------------|
| [`pipelex-plugins`](https://github.com/Pipelex/pipelex-plugins) | The Pipelex Code plugin for Claude Code, Codex and Mistral Vibe: skills that build and run methods, a hook that checks every edit, and the Pipelex tools; beside it, the Pipelex plugin, which builds and runs methods through the Pipelex MCP |
| [`pipelex-code-mcp`](https://github.com/Pipelex/pipelex-code-mcp) | The local MCP server that gives your coding agent the Pipelex tools, which validate, prepare and run methods (npm: `@pipelex/code-mcp`) |
| [`pipelex-sdk/method-apps`](https://github.com/Pipelex/pipelex-sdk/tree/main/method-apps) | Template for turning a method into a webapp, with its input form and result view generated from the method |
| [`pipelex-sdk/js`](https://github.com/Pipelex/pipelex-sdk/tree/main/js) | TypeScript SDK for the Pipelex API (npm: `@pipelex/sdk`) |
| [`pipelex-sdk/python`](https://github.com/Pipelex/pipelex-sdk/tree/main/python) | Python SDK for the Pipelex API (PyPI: `pipelex-sdk`) |
| [`pipelex-starter-js`](https://github.com/Pipelex/pipelex-starter-js) | Starter template: a Next.js app that runs methods through `@pipelex/sdk`, with worked examples to copy |
| [`pipelex-starter-python`](https://github.com/Pipelex/pipelex-starter-python) | Starter template: a Python CLI that runs methods through `pipelex-sdk` |
| [`n8n-nodes-pipelex`](https://github.com/Pipelex/n8n-nodes-pipelex) | n8n community node that runs methods on a Pipelex API server (npm: `n8n-nodes-pipelex`) |

**Run it yourself**

| Repository | Description |
|:-----------|:------------|
| [`pipelex`](https://github.com/Pipelex/pipelex) | The Pipelex runtime, which runs methods from your terminal, on the hosted Pipelex API or on your own machine (PyPI: `pipelex`) |
| [`pipelex/api`](https://github.com/Pipelex/pipelex/tree/main/api) | The runner API you host yourself, the reference implementation of the MTHDS Protocol, released with the runtime (PyPI: `pipelex-api`, Docker Hub: `pipelex/pipelex-api`) |
| [`vscode-pipelex`](https://github.com/Pipelex/vscode-pipelex) | The VS Code and Cursor extension, the `plxt` formatter and linter, and the language server for `.mthds` (PyPI: `pipelex-tools`) |

**Methods and examples**

| Repository | Description |
|:-----------|:------------|
| [`methods`](https://github.com/Pipelex/methods) | The public method library: packaged methods to run by their address or to fork |
| [`pipelex-cookbook`](https://github.com/Pipelex/pipelex-cookbook) | Examples and tutorials for the Pipelex runtime |
| [`cocode`](https://github.com/Pipelex/cocode) | Codebase analysis CLI built on Pipelex: changelogs, doc updates, drift proofreading (PyPI: `cocode`) |

**The MTHDS standard**

| Repository | Description |
|:-----------|:------------|
| [`mthds`](https://github.com/mthds-ai/mthds) | The MTHDS open standard: specification and docs ([mthds.ai](https://mthds.ai)) |
| [`mthds-js`](https://github.com/mthds-ai/mthds-js) | The `mthds` CLI and SDK for any MTHDS API (npm: `mthds`) |
| [`mthds-python`](https://github.com/mthds-ai/mthds-python) | Python implementation of the MTHDS Protocol: a typed client and the base structures methods are defined in (PyPI: `mthds`) |
| [`mthds-starter-js`](https://github.com/mthds-ai/mthds-starter-js) | Starter template: a Next.js app running methods through the `mthds` SDK against any MTHDS API |

**Libraries**

| Repository | Description |
|:-----------|:------------|
| [`mthds-ui`](https://github.com/Pipelex/mthds-ui) | React graph viewer for method pipelines (npm: `@pipelex/mthds-ui`) |
| [`mthds-form`](https://github.com/Pipelex/mthds-form) | Headless form kernel and React controls for method inputs (npm: `@pipelex/mthds-form`) |
| [`kajson`](https://github.com/Pipelex/kajson) | JSON encoder and decoder for Python with pydantic v2 support, the serialization layer under `pipelex` (PyPI: `kajson`) |

## Community

- **[Discord](https://go.pipelex.com/discord)**: get help, share methods, meet the team
- **[Documentation](https://docs.pipelex.com/)**: guides and reference
- **[GitHub Issues](https://github.com/Pipelex/pipelex/issues)**: report bugs and request features
- **[security@pipelex.com](mailto:security@pipelex.com)**: security and privacy concerns

## License

The runtime and the servers that run methods — [`pipelex`](https://github.com/Pipelex/pipelex), [`pipelex-api`](https://github.com/Pipelex/pipelex/tree/main/api) and [`pipelex-code-mcp`](https://github.com/Pipelex/pipelex-code-mcp) — are source-available under the **Elastic License 2.0** (ELv2). You may embed them in your own products, including services whose features run your methods, and run them for your own team or company; what the license rules out is hosting a service that runs methods for others. The [license page](https://docs.pipelex.com/latest/license/) explains how we read it, with concrete examples. Every version of them released before the switch stays under MIT.

The SDKs, the starter templates, the public method library, the cookbook, the UI libraries, the VS Code extension, the n8n node, `cocode` and the [MTHDS open standard](https://github.com/mthds-ai/mthds) are **MIT licensed**. [`kajson`](https://github.com/Pipelex/kajson) is licensed under **Apache 2.0**. The Pipelex plugins, the Pipelex Code plugin and the Pipelex plugin in [`pipelex-plugins`](https://github.com/Pipelex/pipelex-plugins), are source-available under the **Elastic License 2.0**: use and adapt them for your own work, your team's or your company's; what the license rules out is offering them to others as a hosted service, and the code their skills write into your project is yours under MIT-0. Each repository's `LICENSE` file carries its terms.

**"Pipelex" is a trademark of Evotis S.A.S.**
