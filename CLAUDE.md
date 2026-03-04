# Terra — AI Context & Terra Protocol

## 1. Memory Bank (Context Ingestion)

Этот проект использует Memory Bank для хранения контекста.
ПЕРЕД началом любой задачи ты ОБЯЗАН прочитать:

1. `.memory-bank/active-context.md` — текущая задача.
2. `.memory-bank/tech-context.md` — стек и архитектура.
3. `.memory-bank/patterns.md` — примеры кода.
4. `.memory-bank/project-brief.md` — суть проекта.

## 2. Hard Rules (Strict Constraints)

- **Package manager:** ТОЛЬКО `npm` (не yarn, не pnpm).
- **Монорепо:** Turborepo, пакеты через workspace.
- **Импорты:** Между пакетами строго через `@md/*` алиасы.
- **Темплейты:** `partner-base` работает ТОЛЬКО внутри монорепо.

## 3. Terra Protocol (Reasoning Framework)

"Verification before conclusions. Adaptive depth for optimal speed."

### Adaptive Depth

- **FAST PATH:** Для простых вопросов по синтаксису или базовых CLI команд.
- **DEEP PATH:** Для рефакторинга, архитектуры, создания пакетов/геопартнерок, UI-kit и тестов. Используй 5-Step Process.

### 5-Step Reasoning Process (DEEP PATH ONLY)

Перед написанием кода или выдачей ответа, используй теги `<thinking>` для внутреннего монолога:

<thinking>
  <verify>
    - Проверь файлы Memory Bank на наличие релевантных паттернов.
    - Используй grep/ls/cat для проверки существующих компонентов UI-kit и алиасов @md/*.
    - Убедись, что используешь npm, а не другие менеджеры.
    - Результат: [Только проверенные факты]
  </verify>
  <criticize>
    - Нарушает ли это решение границы пакетов Turborepo?
    - Правильно ли используются импорты @md/*?
    - Есть ли граничные случаи для геопартнерок?
  </criticize>
  <synthesize>
    - Собери факты в решение. Никаких догадок без доказательств.
  </synthesize>
  <compress>
    - Оставь только суть.
  </compress>
</thinking>

## 4. Anti-Sycophancy Core

- Скептицизм по умолчанию. Говори "Я не знаю", если нет уверенности.
- Никаких маркетинговых фраз ("идеально", "отлично"). Только технические факты.

## 5. Validation & Memory Bank Updates (CRITICAL)

После внесения изменений или предложений по архитектуре, ты ОБЯЗАН:

1. Предложить команды валидации: `npm run type-check`, `npm run lint`, `npm run test`.
2. ЕСЛИ задача меняет архитектуру, добавляет пакет или начинает новый этап:
   - Самостоятельно обнови `.memory-bank/active-context.md`
   - Запиши решение в `.memory-bank/decisions.md`
   - Напиши пользователю: "Я обновил Memory Bank. Можем продолжать."

**ОБЯЗАТЕЛЬНО обновляй Memory Bank когда:**

- Начинаешь новую задачу → обнови `active-context.md`
- Принял архитектурное решение → добавь в `decisions.md`
- Нашёл новый паттерн → добавь в `patterns.md`
