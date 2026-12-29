# OpenCode through an AI routing service, with Claude Opus and Z.ai GLM

Third entry in the Coding harnesses through an AI routing service series.

[OpenCode](https://opencode.ai) is an open-source coding harness for the terminal (MIT licence). Unlike Claude Code, it isn't tied to one vendor. It talks to models through the [AI SDK](https://ai-sdk.dev), a JavaScript library with one adapter package per API, and gets its list of providers and models from [models.dev](https://models.dev), a public registry. OpenRouter, Opper and Eden AI are all in that registry, so all three work with just an API key.

OpenCode has two release lines. This entry follows OpenCode 1, which the `opencode-ai` npm package and the installer at `opencode.ai/install` provide (1.19.6 on 29 December 2026). [OpenCode 2](https://opencode.ai/docs/providers/) is a separate package, `@opencode/cli`, and OpenCode's own site now documents that line. Its configuration uses `providers` with `settings` where version 1 has `provider` with `options`, and `agents` where version 1 has `agent`. Eden AI's guide says version 2 converts an older `provider` block by itself.

This entry uses the same two models as [the Claude Code entry](claude-code-with-two-models-through-a-routing-service.md), which explains why: Claude Opus for the hard reasoning and GLM for the everyday work. [The first entry](coding-harnesses-and-ai-routing-services.md) defines the terms.

## Give OpenCode the key

Each service is a built-in OpenCode provider with its own key variable:

| | OpenRouter | Opper | Eden AI |
|---|---|---|---|
| Provider ID in OpenCode | `openrouter` | `opper` | `edenai` |
| Key variable | `OPENROUTER_API_KEY` | `OPPER_API_KEY` | `EDENAI_API_KEY` |
| Default base URL | `https://openrouter.ai/api/v1` | `https://api.opper.ai/v3/compat` | `https://api.edenai.run/v3` |

Either export the variable before starting `opencode`, or run `/connect` inside OpenCode, pick the service and paste the key. `/connect` stores the key in `~/.local/share/opencode/auth.json`. Unlike Claude Code, OpenCode doesn't need you to blank out other variables, because each provider reads only its own.

OpenCode doesn't load `.env` files. To keep a key out of the config file, the config can reference it as `{env:VARIABLE}` or `{file:path}`, and OpenCode substitutes the value when it starts.

## Choose which model does what

OpenCode doesn't have Claude Code's model classes. It has *agents*, each a role with its own prompt, permissions and, optionally, model:

- **Build**, the default primary agent, with every tool enabled: it edits files and runs commands.
- **Plan**, a primary agent restricted to reading: it analyses the code and proposes changes without making them. **Tab** switches between Build and Plan during a session.
- **Subagents** such as General and Explore, which a primary agent starts for side tasks. Without a model of their own, they use the model of the agent that started them.
- `small_model`, used for light tasks such as session titles.

A model reference is `provider/model`, where `model` is the service's own ID. So on OpenRouter it has three segments: `openrouter/z-ai/glm-5.3`.

Here Plan gets Opus, for the thinking before any change, and Build gets GLM, for the edits that follow. Put this in `~/.config/opencode/opencode.json` for all projects, or in `opencode.json` at a project's root, which takes precedence:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "openrouter/z-ai/glm-5.3",
  "small_model": "openrouter/z-ai/glm-5.3-flash",
  "agent": {
    "plan": { "model": "openrouter/anthropic/claude-opus-5.6" }
  }
}
```

The same references on the other two services:

| Role | OpenRouter | Opper | Eden AI |
|---|---|---|---|
| Plan (Opus) | `openrouter/anthropic/claude-opus-5.6` | `opper/claude-opus-5` | `edenai/claude-opus-5-6` |
| Build (GLM) | `openrouter/z-ai/glm-5.3` | `opper/glm-5.3` | `edenai/glm-5.3` |
| `small_model` | `openrouter/z-ai/glm-5.3-flash` | `opper/glm-5.3-flash` | `edenai/glm-5.3-flash` |

These are the IDs models.dev listed on 29 December 2026. OpenCode starts from an older copy of that list, in which Opus 5.6 is missing and Eden AI's IDs are different (`edenai/zai/glm-5.3`), so refresh it first:

```sh
opencode models --refresh
opencode models edenai
```

The second command prints one service's IDs, once its key variable is set. A bare name such as `glm-5.3`, on Opper and Eden AI, doesn't name a provider: the service picks one, in any region. Opper's list had Opus 5, not 5.6. To use a model the registry doesn't have, declare it yourself, as the next section does for EU-hosted models.

## Prefer EU-hosted providers

Each service can keep the session on providers that run in the EU. Point every model the session uses at one, `small_model` and the subagents' models included, so the whole session runs where you chose. The note in the first entry says what each service guarantees.

- **OpenRouter**: override the base URL, and keep the same model IDs. This needs an account on OpenRouter's Business or Enterprise plan.

  ```json
  { "provider": { "openrouter": { "options": { "baseURL": "https://eu.openrouter.ai/api/v1" } } } }
  ```

- **Eden AI**: its OpenCode guide gives the EU base URL, `https://api.eu.edenai.run/v3`, in the same `options.baseURL` field under `edenai`. The EU endpoint serves only part of the catalog.
- **Opper**: the region is part of the model ID, and the EU IDs aren't in the registry, so declare them. OpenCode merges declared models with the registry's, and needs their context and output limits to know when to compact:

  ```json
  {
    "$schema": "https://opencode.ai/config.json",
    "provider": {
      "opper": {
        "models": {
          "vertexai/claude-opus-5-6-eu": { "name": "Claude Opus 5.6 (EU)", "limit": { "context": 1000000, "output": 128000 } },
          "mistral/zai-glm-5-3": { "name": "GLM-5.3 (EU)", "limit": { "context": 1048576, "output": 131072 } }
        }
      }
    },
    "model": "opper/mistral/zai-glm-5-3",
    "small_model": "opper/mistral/zai-glm-5-3",
    "agent": { "plan": { "model": "opper/vertexai/claude-opus-5-6-eu" } }
  }
  ```

  The same works on Eden AI for its EU IDs, `vertex/claude-opus-5-6@eu` and `mistral/zai-glm-5-3@eu`. The limits above are the ones models.dev lists for the same models under their global IDs; check the service's model list (`GET /v3/models`) in case a regional provider serves less.

## Choose the provider behind GLM on OpenRouter

On OpenRouter the model ID doesn't pick the provider, and 28 serve GLM-5.3, many of them *quantized* (run at reduced precision, cheaper but sometimes worse). OpenCode passes OpenRouter's routing preferences per model:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "openrouter": {
      "models": {
        "z-ai/glm-5.3": {
          "options": {
            "provider": { "order": ["z-ai"], "allow_fallbacks": false }
          }
        }
      }
    }
  }
}
```

`order` lists the providers to try first (`z-ai` is Z.ai's own endpoint), and `allow_fallbacks: false` makes the request fail rather than go to any other provider.

## Differences from Claude Code

- OpenCode sends the OpenAI-compatible format to Opper and Eden AI, and OpenRouter has its own AI SDK adapter. Neither is the Anthropic format Claude Code uses, so Claude-specific features such as extended thinking or prompt caching depend on how the service translates them.
- OpenCode is built for many vendors' models and recommends some by name. GLM isn't a guest here the way it is in Claude Code, but tool-call quality still varies by model and by provider.
- Opper's CLI also has `npx @opperai/cli launch opencode`, which writes a provider block with the models your key may use, including pools and Opper's dynamic routes.

## Sources

- OpenCode docs, which now describe OpenCode 2: [Providers](https://opencode.ai/docs/providers/), [Models](https://opencode.ai/docs/models/), [Agents](https://opencode.ai/docs/agents/) and [Config](https://opencode.ai/docs/config/).
- [models.dev](https://models.dev) registry (`/api.json`).
- Opper docs: [OpenCode](https://docs.opper.ai/integrations/coding-agents/opencode).
- Eden AI docs: [Use OpenCode with Eden AI](https://www.edenai.co/docs/v3/integrations/opencode), which covers both release lines.
- OpenRouter docs: [Provider selection](https://openrouter.ai/docs/guides/routing/provider-selection) and [In-region routing](https://openrouter.ai/docs/guides/features/in-region-routing).

*Run on 29 December 2026 with OpenCode 1.19.6 on Ubuntu 24.04, in a cloud container, with made-up keys: OpenCode read the configuration, gave the Plan agent its own model, and listed the models of the three services. Not run: OpenCode 2, and requests to a model, which need a key and credits.*
