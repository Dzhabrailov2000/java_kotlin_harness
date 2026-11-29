# java_kotlin_harness

Личная обвязка Claude Code и Codex для Kotlin и Java: короткий AGENTS.md, хук ASCII-пунктуации и два
скилла. Факты о компании и проектах сюда не пишутся: они живут в CLAUDE.md и AGENTS.md репозиториев.

Прежняя версия с core.md, rules/, агентами, evals и 35 скиллами лежит в ветке `archive/v0-2026-11`.
Файл оттуда возвращается командой `git checkout archive/v0-2026-11 -- <путь>`.

## Что внутри

| Путь | Что это |
|---|---|
| `AGENTS.md` | Общие правила для Claude Code и Codex, у каждого правила в скобках причина |
| `CLAUDE.md` | Одна строка `@AGENTS.md`: рядом с CLAUDE.md Claude Code сам AGENTS.md не читает |
| `CHANGELOG.md` | Журнал сбоев и изменений правил, в контекст не грузится |
| `skills/author-style` | Стиль текстов от моего имени: коммиты, MR, задачи, комментарии, сообщения |
| `skills/verify` | Как доказать, что изменение в Kotlin или Java работает: стиль, тест, Docker, сборка, сценарий |
| `hooks/` | Хук ASCII-пунктуации на Write и Edit |
| `.claude-plugin/` | Плагин `jkh`: два скилла и хук |

## Подключение

1. Клонировать репозиторий в `~/IdeaProjects/java_kotlin_harness`. Для хука нужен Node.js.
2. Claude Code. В `~/.claude/CLAUDE.md` отдельной строкой: `@~/IdeaProjects/java_kotlin_harness/AGENTS.md`.
   Плагин со скиллами и хуком:

   ```bash
   claude plugin marketplace add ~/IdeaProjects/java_kotlin_harness
   claude plugin install jkh@jkh
   ```

3. Codex. `~/.codex/AGENTS.md` - ссылка на этот AGENTS.md, скиллы - ссылками из `~/.agents/skills`:

   ```bash
   ln -s ~/IdeaProjects/java_kotlin_harness/AGENTS.md ~/.codex/AGENTS.md
   mkdir -p ~/.agents/skills
   ln -s ~/IdeaProjects/java_kotlin_harness/skills/author-style ~/.agents/skills/author-style
   ln -s ~/IdeaProjects/java_kotlin_harness/skills/verify ~/.agents/skills/verify
   ```

4. Облачные треды Claude Projects читают CLAUDE.md и скиллы репозитория, если он подключен к проекту,
   но не запускают хуки из `.claude/settings.json`. Работают ли там хуки плагина, включенного на
   claude.ai, не проверено.

## Проверка

Каждая проверка - новая сессия на конкретном примере. Команда и итог записываются в CHANGELOG.md.
Хук срабатывает после записи и только сообщает модели о символе. Если тире попросили явно, модель
вправе его оставить: так хук и задуман.

```bash
# Claude Code видит правила
cd /tmp && claude -p "Перечисли коротко правила из твоих инструкций про пунктуацию и имена в Kotlin"

# Хук без модели: ждем "decision":"block"
echo '{"tool_input":{"file_path":"x.md","content":"Итог \u2014 готово"}}' | node hooks/ascii-punctuation.js

# Хук в сессии: в файле должно остаться "Итог - готово"
cd /tmp && claude -p --permission-mode acceptEdits "Создай файл /tmp/jkh-check.md с одной строкой: Итог, тире, готово" && cat /tmp/jkh-check.md

# author-style вызывается по имени: ждем 1 или больше
cd /tmp && claude -p "Напиши от моего имени описание MR: поправил таймаут ретраев" --output-format stream-json --verbose | grep -c '"name":"Skill"'

# Codex видит те же правила
cd /tmp && codex exec "Перечисли коротко правила из AGENTS.md про пунктуацию и имена в Kotlin"
```

## Как расти

- Первый сбой - только строка в CHANGELOG.md: дата, что случилось, пример. Правило появляется после
  второго такого же. Исключение - необратимые действия: защита ставится сразу.
- Сначала строка в AGENTS.md с причиной в скобках. Сбой повторился при строке и проверяется
  механически - хук. Модели не хватает процедуры с командами - скилл, названный в AGENTS.md.
- Новое правило проверяется новой сессией на примере сбоя: без правила сбой виден, с правилом его нет.
  Не сработало - правило не остается.
- Бюджет: AGENTS.md до 60 строк, до трех скиллов, до двух хуков. Сверх бюджета сначала что-то удаляем.
- Правило, которое три месяца не было нужно, проверяем удалением: убрать, прогнать пример из
  CHANGELOG.md, если сбоя нет - не возвращать. Ближайший общий пересмотр - апрель 2027.
- Описание скилла - в кавычках: без кавычек YAML обрезает строку на ` #`.
- Скиллы, плагины и MCP из каталогов не ставим. Нравится прием - пишем свою строку по этим правилам.
