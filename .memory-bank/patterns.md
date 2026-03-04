# Code Patterns

## Vue компонент (эталон из ui-kit)

Реальный пример — md-tabs.vue:

```vue
<script setup lang="ts">
import { computed } from "vue";
import { MdText } from "../../../components"; // barrel import
import type { Props, Tag, TextColorValue } from "../model/types.ts";
import { useClassesTabs } from "../lib/useTabsClasses.ts"; // composable для классов

const props = defineProps<Props>();
const emit = defineEmits<{
  (e: "click", to: string): void;
}>();

// composable выносит логику классов из компонента
const { fill, root, tabActive, tabDefault, tabDisable } = useClassesTabs(props);

// computed возвращающий функцию — паттерн для условных вычислений с аргументами
const calculateTabClasses = computed(
  () =>
    (to: string, disabled: boolean | undefined): string[] => {
      return [root, isActiveTab(to) ? tabActive : tabDefault, disabled ? tabDisable : ""];
    },
);

const calculateColorText = computed(
  () =>
    (to: string, disabled: boolean | undefined): TextColorValue => {
      if (disabled) return "contrast-tertiary";
      return isActiveTab(to) ? "contrast-primary" : "contrast-secondary";
    },
);

// динамический тег — RouterLink или span если disabled
const renderCmp = (disabled: boolean | undefined): Tag => {
  if (disabled) return "span";
  return RouterLink;
};
</script>

<template>
  <div class="md-tabs px-xxs">
    <nav class="flex overflow-auto" :class="fill">
      <template v-for="{ to, text, disabled } in items" :key="to">
        <component
          :is="renderCmp(disabled)"
          :to="to"
          :class="calculateTabClasses(to, disabled)"
          @click="!disabled && handleClick(to)"
        >
          <md-text
            size="m"
            variant="regular"
            :color="calculateColorText(to, disabled)"
          >
            {{ text }}
          </md-text>
        </component>
      </template>
    </nav>
  </div>
</template>

<style scoped>
@import "md-tabs.css"; <!-- scoped только если нужен внешний CSS файл с токенами -->
</style>
```

### Правила Vue компонентов

- ТОЛЬКО `<script setup lang="ts">` — не Options API, не setup()
- defineProps/defineEmits — только через TypeScript generics, не через объект
- Логику классов выносить в composable (`useXxxClasses`)
- computed возвращающий функцию — паттерн для вычислений зависящих от аргументов
- `<component :is="...">` для динамических тегов (RouterLink vs span)
- scoped CSS только если есть внешний CSS файл с токенами
- Barrel import: `from "../../../components"`, не из конкретного файла компонента

## Структура компонента в ui-kit

```bash
lib/components/md-[name]/
├── ui/
│   └── md-[name].vue
├── model/
│   └── types.ts
├── lib/
│   └── use[Name]Classes.ts   # composable для классов и логики
└── index.ts
```

## Тесты — Vitest + Vue Test Utils (ui-kit)

Реальный пример из md-tabs.test.ts:

```typescript
import { shallowMount } from "@vue/test-utils";
import { describe, expect, it } from "vitest";
import MdTabs from "../ui/md-tabs.vue";
import { type Props, TabItemInterface } from "../model/types";
import { findCmpByName } from "../../../../shared/lib/unit/find-cmp-by-name";

// тестовые данные вверху файла
const fakeItems: TabItemInterface[] = [
  { text: "Home", to: "/" },
  { text: "Test", to: "/test" },
];
const currentRoutePath = "/test";

// фабрика враппера — всегда createWrapper паттерн, не создавай wrapper в каждом тесте
const createWrapper = (props: Props) =>
  shallowMount(MdTabs, { props });

describe("MD-Tabs", () => {
  const wrapper = createWrapper({ currentRoutePath, items: fakeItems });

  // snapshot тест обязателен для каждого компонента
  it("matches root cmp to the snapshot", () => {
    expect(wrapper.html()).toMatchSnapshot();
  });

  // проверка props через findCmpByName (утилита из shared/lib/unit)
  it("renders MD-TEXT with correct props", () => {
    const MD_TEXT = findCmpByName(wrapper, "md-text");
    expect(MD_TEXT.props()).toEqual({
      size: "m",
      variant: "regular",
      color: "contrast-secondary",
    });
  });

  // проверка классов
  it("renders with correct root class", () => {
    expect(wrapper.classes()).toContain("md-tabs");
  });

  // edge-case состояния — отдельный describe с новым wrapper
  describe("when item is disabled", () => {
    const wrapper = createWrapper({
      items: [{ text: "test", to: "/test1", disabled: true }],
      currentRoutePath,
    });

    it("renders with disabled class", () => {
      expect(wrapper.find("span").classes()).toContain("md-tab--disabled");
    });

    it("renders text with tertiary color", () => {
      expect(findCmpByName(wrapper, "md-text").props("color")).toBe("contrast-tertiary");
    });
  });
});
```

### Правила тестов

- `shallowMount` по умолчанию, не `mount` — изолирует дочерние компоненты
- `createWrapper` фабрика вверху файла — не создавай wrapper в каждом тесте
- `findCmpByName` из `shared/lib/unit/` — для поиска дочерних компонентов по имени
- Snapshot тест обязателен для каждого компонента
- Группируй через `describe` по смыслу (рендеринг, пропсы, состояния)
- Edge-case состояния (disabled, fill, active) — отдельный `describe` с новым wrapper

## Command/Strategy паттерн (@md/core)

Используется для аутентификации. Strategy определяет алгоритм, Command выполняет его.

```typescript
// 1. Strategy interface — контракт
interface AuthStrategy {
  authenticate(): void;
}

// 2. Конкретная стратегия
class GoogleStrategy implements AuthStrategy {
  authenticate(): void {
    const params = createGoogleParams({
      client_id: "...",
      redirect_uri: "https://example.com",
      response_type: "code",
      scope: "openid email profile",
      access_type: "offline",
      prompt: "consent",
      state: "123",
    });
    window.location.href = params;
  }
}

// 3. Command принимает стратегию — не знает про конкретную реализацию
class LoginCommand implements Command {
  constructor(private strategy: AuthStrategy) {}

  execute(): void {
    try {
      this.strategy.authenticate();
    } catch (error) {
      console.error("Login failed:", error);
    }
  }
}

// 4. Использование в app
const strategy = new GoogleStrategy(config);
const loginCommand = new LoginCommand(strategy);
loginCommand.execute();
```

### Правила Command/Strategy

- Новый провайдер = новая Strategy, Command не меняется
- Strategy не знает про Command
- Ошибки обрабатываются в Command, не в Strategy
- `createGoogleParams` — чистая функция, тестируется отдельно от стратегии

## HTTP клиент (@md/core)

```typescript
// ✅ Создание один раз в app/providers или shared/api
import { createHttpClient } from "@md/core";

const httpClient = createHttpClient({
  API_BASE_URL: import.meta.env.VITE_API_URL,
});

// ✅ Использование в сервисах
const response = await httpClient.get<UserData>("/users/me");
const result = await httpClient.post<LoginResponse>("/auth/login", payload);

// ❌ Никогда напрямую — нет interceptors и baseURL
import axios from "axios";
axios.get("/users/me");
```

### Что делает createHttpClient

- baseURL из конфига
- timeout: 15000ms
- headers: Content-Type и Accept → application/json
- подключает setupBaseInterceptor (логика на 401)

## Зависимости между пакетами

```bash
apps/* → @md/ui-kit → @md/core   ✅
apps/* → @md/core                ✅
@md/core → @md/ui-kit            ❌ запрещено (однонаправленная зависимость)
```

## Импорты между пакетами

```typescript
// ✅ Через workspace alias
import { createHttpClient, LoginCommand } from "@md/core";
import { MdButton, MdText } from "@md/ui-kit";

// ❌ Относительный путь между пакетами
import { createHttpClient } from "../../packages/core/src";
```

## Структура FSD (partner-base / apps)

```
src/
├── app/        # Инициализация, createHttpClient, провайдеры, роутер
├── pages/      # Один файл = один роут
├── widgets/    # Составные блоки (шапка, сайдбар)
├── features/   # Бизнес-фичи (логин, фильтры)
├── entities/   # Бизнес-сущности (user, account)
└── shared/
    ├── ui/     # Базовые UI-элементы
    ├── lib/    # Утилиты + unit/ для тестовых хелперов
    ├── api/    # httpClient instance
    └── config/ # Конфиги, env-переменные
```

## Changeset (версионирование пакетов)

```bash
npx changeset       # Описать изменения (выбрать пакет + тип: patch/minor/major)
npm run version     # Обновить версии в package.json
npm run release     # Собрать и опубликовать
```
