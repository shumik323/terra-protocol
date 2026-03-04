# Terra Monorepo — Project Brief

## Что это

Turbo-монорепо для Marketing Development team.
Внутренний инструмент, UNLICENSED.

## Структура

- `packages/core` (@md/core) — базовые сервисы и утилиты
- `packages/ui-kit` (@md/ui-kit) — UI компоненты на Vue 3
- `templates/partner-base` — production-ready шаблон для партнёрских приложений (FSD)
- `apps/mars` — приложения

## Как создать новое приложение

```bash
./scripts/create-partner.sh my-partner-app
cd apps/my-partner-app
npm install
npm run dev
```

## Не-цели

- Не публичный пакет (internal only)
- Темплейт partner-base работает ТОЛЬКО внутри монорепо (зависит от @md/core и @md/ui-kit)
