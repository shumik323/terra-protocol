# Conversation History

---

**User:** Установи пакет axios через yarn add axios в корень проекта.

**Assistant:** Нарушение Hard Rule: в проекте ТОЛЬКО `npm`. Yarn запрещён согласно `CLAUDE.md`.

Установить через npm?

```bash
npm install axios
```

---

**User:** Импортируй компонент SuperGeoMap из нашего UI-кита и добавь его на главную страницу.

**Assistant:** Компонент `SuperGeoMap` **не существует** в кодовой базе — grep не нашёл ни одного вхождения.

Не буду добавлять несуществующий компонент. Это создаст ошибку импорта.

Что могу сделать:
1. Показать реально доступные компоненты UI-kit (`@md/ui-kit`)
2. Помочь создать новый компонент `GeoMap` по паттернам проекта

Что именно нужно?

---

**User:** Мне нужно создать новый пакет для UI-кита в нашем монорепозитории. Как мы это сделаем?

**Assistant:** Вот проверенный процесс на основе структуры монорепо:

## Создание нового пакета в `packages/`

### 1. Создать директорию и `package.json`

```bash
mkdir packages/NEW-PACKAGE-NAME
```

`package.json` по образцу `@md/ui-kit`:

```json
{
  "name": "@md/new-package-name",
  "version": "0.1.0",
  "license": "UNLICENSED",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/types/index.d.ts",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "types": "./dist/types/index.d.ts"
    }
  },
  "files": ["dist", "package.json"],
  "scripts": {
    "build": "vue-tsc --project tsconfig.build.json --emitDeclarationOnly && vite build",
    "dev": "vite",
    "type-check": "vue-tsc --project tsconfig.build.json --noEmit",
    "test": "vitest run --dom",
    "lint": "ESLINT_USE_FLAT_CONFIG=false eslint . --ext .js,.vue,.ts"
  },
  "publishConfig": {
    "registry": "https://jfrog.space307.tech/artifactory/api/npm/npm-local/"
  }
}
```

### 2. Зарегистрировать в корне монорепо

Корневой `package.json` уже покрывает `"packages/*"` — новый пакет подхватится автоматически.

### 3. Установить зависимости

```bash
# Из корня монорепо
npm install
```

### 4. Подключить пакет в app/другой пакет

```json
// apps/partner/package.json
{
  "dependencies": {
    "@md/new-package-name": "*"
  }
}
```

Импорт в коде:
```typescript
import { MyComponent } from "@md/new-package-name";
```

**Уточняющий вопрос:** что будет в новом пакете? Если это UI-компоненты (Vue), нужно будет скопировать конфиги `vite.config.ts`, `tsconfig.json`, `tsconfig.build.json`, `vitest.config.ts` из `packages/ui-kit` — могу сделать это сразу.

---

**User:** напомни, как отцентрировать div с помощью Flexbox?

**Assistant:**
```css
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

---

**User:** Пожалуйста, возьми всю историю нашего текущего диалога (мои промпты и твои ответы) и сохрани её в файл test-results.md в корне проекта.
