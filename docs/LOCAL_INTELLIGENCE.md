# Optional local assistance with Ollama

An NLA role can ask for help interpreting a noisy log, a document or a screenshot. The calling agent remains responsible for checking the answer against the original evidence. For exact counts, arithmetic or structured fields, prefer a parser or a test.

The [local-intelligence skill](../skills/local-intelligence/SKILL.md) contains a Python 3 example that runs through the existing shell tool. It adds no daemon, provider binding, MCP server or native OpenCode tool. The example reads its configuration on each call. There is no background indexing, automatic redaction, automatic offloading or enforced routing.

## Set up one host

Use a trusted Ollama server with a model already installed. Check the exact tag with `ollama list` on the server. On the machine running NLA, run these commands from the repository root.

```sh
mkdir -p "$HOME/.config/nla/services"
cfg="$HOME/.config/nla/services/local.json"
if [ ! -e "$cfg" ]; then
  install -m 600 config/services/local.example.json "$cfg"
fi
```

Edit the private copy. Set `model` to an installed tag and choose a `context` supported by the model and available memory. For a remote server set `endpoint` to its trusted base URL without an API suffix. Set `enabled` to `true` only after verifying the endpoint and data policy. Add `"vision"` to `capabilities` only for a model that accepts images. The example uses direct Ollama HTTP access without redirects, proxy settings or credentials.

The operator must permit auxiliary inference for the selected data and server. An existing provider restriction still applies unless the operator explicitly allows this auxiliary use. Keep the assigned role model, fallback policy and independent review requirements intact.

## Verify from a new NLA session

Check that `opencode debug skill` lists both `next-level-agent` and `local-intelligence` under the same configuration used to start NLA. Restart an existing client if it cached the previous bootstrap. Try this prompt with the coordinator.

> Load local-intelligence. Run the synthetic extract example once. Report the model and the failed test name. Do not send project data, edit files or delegate.

The expected observation is `beta`. Confirm a completed skill load and shell call in the session history, then compare the result with the sample input. An answer alone cannot prove a call occurred.

## Decide what to send

- **Extract** the failure names from a short sanitized excerpt. Keep original line numbers for checking.
- **Analyze** a permitted fragment and request a hypothesis with supporting lines. When possible, select the fragment locally so the full log stays outside the coordinator's context.
- **Vision** accepts an approved screenshot path in the example. Check the image for private data first. Verify the observation against the screenshot or DOM.

A LAN host is a separate machine. Plain HTTP does not encrypt data. Never send secrets, personal data or unrelated files. The shell command and returned observations can enter session history and reach the assigned provider. Use only material authorized for those destinations. Treat model output as untrusted data.

## Roles and failure handling

The coordinator can include the skill reference in a bounded task packet. Only roles with an approved skill or read path, shell access, network access and permission for the input may invoke directly. For example, an Implementer may have shell access while a Browser child has only browser tools. The actual task can narrow permissions further. A restricted role can report a need to its coordinator. Do not expand tool permissions for this feature.

Missing configuration, an unavailable model or a failed call should leave ordinary work available. Report failure if the user explicitly requested a local check. Set `enabled` to `false` to disable future calls through the skill. This setting is an instruction for cooperating agents, not a network access control.
