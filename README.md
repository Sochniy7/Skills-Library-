# AI Skills Library

Приватная библиотека AI-навыков для рабочих LLM-агентов.

**Принцип:** каждый Skill хранится в собственной папке; исходные инструкции — на английском, краткие описания и навигация — на русском. GitHub хранит исходники и историю изменений, [каталог в Notion](https://app.notion.com/p/415725810afc81f59512c9861c1b27a5) — карточки навыков.

## Каталог навыков

| Платформа | Skill | Что делает | Статус |
| --- | --- | --- | --- |
| Claude Fable 5.2 | **[Fable 5.2 Operator](.claude/skills/fable52-operator/)** | Исследования, код, документы, CG-продакшен, проверка результата | Готов по структуре; не проверен в Claude |
| Universal | **[Motion Design Judgment](.claude/skills/motion-design-judgment/)** | Визуальные решения для моушн-дизайна: камера, переходы, тайминг, композиция и критика анимации | Структура проверена; практический тест не проводился |
| Universal | **[Thinking Agent System Builder](.claude/skills/thinking-agent-system-builder/)** | Построение думающих агентских систем: минимальный контекст, сохранение намерения, самостоятельное мышление, независимая проверка и обучение | Структура проверена; практический тест не проводился |
| Universal | **[Task Framing Integrity](.claude/skills/task-framing-integrity/)** | Постановка и аудит задач: сохранение намерения, требований, границ делегирования и критериев результата | Структура проверена; испытание на целевой модели не проводилось |
| Universal | **[Agent System Architecture](.claude/skills/agent-system-architecture/)** | Архитектурное проектирование до реализации: требования, исследование, выбор подхода, роли, workflow, инструменты, структура и приёмка | Структура проверена; практический тест не проводился |
| Universal | **[Motion Production Pipeline](.claude/skills/motion-production-pipeline/)** | Производство моушн-ролика: общий аниматик, объекты, камера, визуальный проход, технический контроль и сдача | Структура проверена; практический тест Skill не проводился |

## Где лежат файлы

```text
Skills-Library-/
├── README.md                              ← этот общий каталог
└── .claude/
    └── skills/
        ├── fable52-operator/              ← отдельный Skill
        │   ├── SKILL.md
        │   └── references/
        │       ├── workflows.md
        │       ├── prompt-patterns.md
        │       └── provenance.md
        ├── motion-design-judgment/       ← отдельный Skill
        │   ├── SKILL.md
        │   └── references/                ← 8 тематических справочников
        ├── thinking-agent-system-builder/
        │   └── SKILL.md
        ├── agent-system-architecture/
        │   └── SKILL.md
        ├── task-framing-integrity/
        │   ├── SKILL.md
        │   └── agents/
        │       └── openai.yaml
        └── motion-production-pipeline/
            ├── SKILL.md
            └── references/
                └── browser-rendering-qa.md
```

[Открыть основной файл Skill](.claude/skills/fable52-operator/SKILL.md)

## Как библиотека будет расти

- **Один Skill = одна собственная папка** с `SKILL.md` и, если нужно, `references/` и `scripts/`.
- Новые навыки для Claude размещаются рядом, внутри `.claude/skills/`. Это удобно для проектов Claude Code, но **не устанавливает** навыки автоматически в Claude.ai.
- Для других агентских сред отдельные каталоги и правила обнаружения добавляются только при появлении реальных навыков, без пустых папок и дублирования файлов.
- В этот `README.md` добавляется **одна строка на новый Skill**, а не его полное описание.
- Перед публикацией проверяются права и статус **Private**; тестирование модели указывается только после реального теста.

**Важно:** репозиторий приватный; доступ к нему определяется настройками GitHub и списком коллабораторов.
