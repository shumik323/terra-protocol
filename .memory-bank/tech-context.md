# Tech Context

## Стек

- Node: npm@11.3.0 (ТОЛЬКО npm — не yarn, не pnpm)
- Monorepo: Turborepo с npm workspaces
- ui-kit: Vue 3.5 + TypeScript 5.7 + Vite 6 + Vitest
- core: TypeScript + Rollup (не Vite)
- apps: Vue 3 + FSD архитектура
- Тесты ui-kit: Vitest (unit) + Playwright (UI/snapshot)
- Storybook: v8 для ui-kit
- Стили: TailwindCSS 3 + кастомные токены
- Линтинг: ESLint (legacy config в ui-kit: ESLINT_USE_FLAT_CONFIG=false)

## Сборка

- ui-kit: `vue-tsc --emitDeclarationOnly && vite build` → dist/
- core: `rollup -c` → dist/
- Точки входа экспортируются через "exports" в package.json

## Команды (из корня монорепо)

```bash
npm run build          # Собрать все пакеты через Turbo
npm run dev            # Dev-серверы всех пакетов
npm run lint           # ESLint по всем пакетам
npm run lint:fix       # Автофикс
npm run type-check     # TypeScript проверка
npm run test           # Все тесты
npm run test:coverage  # С покрытием
```

## Команды (внутри пакета)

```bash
# ui-kit
cd packages/ui-kit
npm run dev            # Vite dev с HMR
npm run test:unit      # Vitest unit тесты
npm run storybook      # Storybook на порту 6006

# core
cd packages/core
npm run build          # Rollup сборка
npm run test           # Vitest
```

## Архитектурные правила

1. `<script setup lang="ts">` — только Composition API с setup синтаксисом
2. defineProps/defineEmits — только через TypeScript generics
3. Зависимости однонаправленные: apps → ui-kit → core (core не знает про ui-kit)
4. Barrel exports: импортируй из index, не из конкретных файлов компонентов
5. TailwindCSS: только utility классы, кастомные токены в tailwind.config.ts

## Особенности которые выглядят странно

- ESLint в ui-kit запускается с `ESLINT_USE_FLAT_CONFIG=false` — это легаси конфиг, не баг
- core использует Rollup, ui-kit использует Vite — разные бандлеры специально (разные задачи)
- `tsconfig.build.json` в ui-kit отдельно от `tsconfig.json` — для сборки без тестовых типов
- `type: "module"` в обоих пакетах — ESM only, CommonJS не поддерживается
