# Codex Feature Dev Plugin

## Русский

Это плагин для Codex, который добавляет skill `$feature-dev`.

Он помогает разрабатывать фичи по понятному процессу:

1. понять задачу;
2. изучить код проекта;
3. задать уточняющие вопросы;
4. предложить архитектуру;
5. реализовать фичу;
6. проверить качество;
7. кратко подвести итог.

Плагин адаптирован для Codex на основе `feature-dev` из репозитория
`anthropics/claude-plugins-official`.

### Самая простая установка

Открой Codex и вставь этот запрос:

```text
Установи этот Codex-плагин:
https://github.com/igor-batrakov/codex-feature-dev-plugin

Добавь репозиторий как plugin marketplace, установи `feature-dev@boost-tools`,
потом проверь установку командой `codex plugin list`.
```

Codex должен сам выполнить нужные команды. После установки перезапусти Codex
или открой новый чат.

### Установка вручную

Если хочешь установить через терминал:

```bash
codex plugin marketplace add https://github.com/igor-batrakov/codex-feature-dev-plugin.git
codex plugin add feature-dev@boost-tools
codex plugin list
```

После установки перезапусти Codex или открой новый чат.

### Как пользоваться

Пиши в Codex:

```text
Use $feature-dev to add a habit tracker dashboard to this Next.js project.
```

Или по-русски:

```text
Используй $feature-dev, чтобы добавить в этот проект дашборд трекера привычек.
```

Также можно выбрать `feature-dev` через команду `/skills`.

### Необязательно: дополнительные agents

Плагин работает без этого шага. Это необязательно.

Если хочешь улучшить параллельное исследование кода, архитектурное планирование
и ревью, можно скопировать дополнительные Codex custom agents:

```bash
git clone https://github.com/igor-batrakov/codex-feature-dev-plugin.git /tmp/codex-feature-dev-plugin
mkdir -p ~/.codex/agents
cp /tmp/codex-feature-dev-plugin/optional-agents/*.toml ~/.codex/agents/
```

После копирования перезапусти Codex.

---

## English

This is a Codex plugin that adds the `$feature-dev` skill.

It helps build features through a structured workflow:

1. understand the task;
2. explore the codebase;
3. ask clarifying questions;
4. propose architecture;
5. implement the feature;
6. review quality;
7. summarize the result.

The plugin is adapted for Codex from Anthropic's `feature-dev` plugin in
`anthropics/claude-plugins-official`.

### Easiest install

Open Codex and paste this prompt:

```text
Install this Codex plugin:
https://github.com/igor-batrakov/codex-feature-dev-plugin

Add the repository as a plugin marketplace, install `feature-dev@boost-tools`,
then verify it with `codex plugin list`.
```

Codex should run the setup commands for you. After installation, restart Codex
or open a new chat.

### Manual install

If you prefer terminal commands:

```bash
codex plugin marketplace add https://github.com/igor-batrakov/codex-feature-dev-plugin.git
codex plugin add feature-dev@boost-tools
codex plugin list
```

After installation, restart Codex or open a new chat.

### How to use

Write in Codex:

```text
Use $feature-dev to add a habit tracker dashboard to this Next.js project.
```

You can also select `feature-dev` from `/skills`.

### Optional custom agents

The plugin works without this step. It is optional.

For better parallel code exploration, architecture planning, and review, copy
the optional Codex custom agents:

```bash
git clone https://github.com/igor-batrakov/codex-feature-dev-plugin.git /tmp/codex-feature-dev-plugin
mkdir -p ~/.codex/agents
cp /tmp/codex-feature-dev-plugin/optional-agents/*.toml ~/.codex/agents/
```

Restart Codex after copying the agents.

## License

Apache-2.0. This Codex adaptation is derived from Anthropic's Apache-2.0
`feature-dev` plugin.
