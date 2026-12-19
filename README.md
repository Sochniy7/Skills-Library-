# AI Skills Library

Навыки для работы с AI-агентами, проектирования агентских систем и CG-продакшена.

## Skills

| Skill | Назначение | Совместимость |
| --- | --- | --- |
| [Thinking Agent System Builder](.claude/skills/thinking-agent-system-builder/) | Самостоятельное решение задач, делегирование, изоляция контекста и проверка результата. | Универсальный |
| [Agent System Architecture](.claude/skills/agent-system-architecture/) | Проектирование ролей, процессов, инструментов и архитектуры агентных систем. | Универсальный |
| [Task Framing Integrity](.claude/skills/task-framing-integrity/) | Постановка задач без искажения исходного намерения и требований. | Универсальный |
| [Motion Design Judgment](.claude/skills/motion-design-judgment/) | Композиция, камера, движение, тайминг и оценка анимации. | Универсальный |
| [Motion Production Pipeline](.claude/skills/motion-production-pipeline/) | Производство моушн-роликов: от аниматика до сдачи. | Универсальный |
| [Fable 5.2 Operator](.claude/skills/fable52-operator/) | Исследования, код, документы и CG-продакшен. | Claude Fable 5.2 |

Практическое тестирование навыков в целевых средах пока не подтверждено.

## Установка в Codex

Откройте нужный skill из каталога, скопируйте ссылку на его папку и передайте её в Codex вместе с `$skill-installer`.

Например:

```text
$skill-installer
Установи thinking-agent-system-builder из:
https://github.com/Sochniy7/Skills-Library-/tree/main/.claude/skills/thinking-agent-system-builder
```

После установки вызовите `$thinking-agent-system-builder` и опишите свою задачу.

[Skill Installer — документация](https://github.com/openai/skills/blob/main/skills/.system/skill-installer/SKILL.md)

## Claude Code

Скопируйте папку нужного навыка в `.claude/skills/` своего проекта или в `~/.claude/skills/` для использования в разных проектах. Сохраняйте `SKILL.md` и все дополнительные файлы навыка.
