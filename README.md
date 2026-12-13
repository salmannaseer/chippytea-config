# ChippyTea config

`models.json` is the curated model list the ChippyTea app downloads (at most every 12 hours). Edit it here and phones pick it up on their next launch. No secrets go in this repo: it is public.

- `shortlist`: the Semi auto cards (`id`, `label`, `blurb`, `provider`, `model`, `good` tasks: chat, vision, document, image).
- `auto`: ranked models per task for Full auto, written `provider:model`. The app uses the first one the user has a key for.
- `imageWords`: words that make the app ask "Make an image?".
- `imageModels`: patterns for models that create images (`*` matches anything).
- `schema` must stay `1`. If the file doesn't parse, or `minAppVersion` is newer than the installed app, the app ignores it and keeps its last good copy.

Providers: `openai`, `anthropic`, `gemini`, `deepseek`, `openrouter`.
