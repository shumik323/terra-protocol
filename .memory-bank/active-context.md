# Active Context

## Текущая задача

- Интеграция claude-code-spinner в terra-protocol

## Контекст и ограничения

- claude-code-spinner — конфиг-набор для Claude Code (spinner phrases + stop hook)
- Интегрирован как поддиректория `spinner/` в terra-protocol
- `.claude/commands/` на уровне корня для работы slash-команд

## Что сделано

- Создана директория `spinner/` с `spinners.json`, `hooks.json`, `assets/`, `sounds/`
- Созданы `.claude/commands/install-spinner.md` и `install-hook.md` с обновлёнными путями
- Добавлена секция Spinner в README.md

## Что осталось

- Нет

## Риски и блокеры

- Нет

## Проверки

- Визуальная проверка структуры — OK

## Примечания

- Звуковой хук работает только на macOS (afplay)
