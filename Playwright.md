## 1️⃣ Playwright + TypeScript 

### Защо Playwright + TypeScript е „правилният“ избор 🔥

* **Type safety** → по-малко runtime простотии
* **Autocomplete / IntelliSense** → по-бързо писане, по-малко грешки
* **Enums, interfaces, types** → стабилен и четим framework
* **По-enterprise** → това се очаква на интервю и в сериозни проекти

### Какво реално трябва да владееш 

> Фокус: **реално владеене**, не copy–paste automation.

#### 🧱 Core Playwright Fundamentals

* `test`, `expect`, `Page`, `BrowserContext`
* Разлика между **page-level** и **context-level** state
* Auto-waiting механизма на Playwright (и защо НЕ ти трябват implicit waits)

#### 🧩 Fixtures (custom test context)

* Built-in fixtures (`page`, `context`, `request`)
* **Custom fixtures** чрез `base.extend()`
* Fixture lifecycle (`scope: test | worker`)
* Dependency injection между fixtures

> 👉 Това е „DI контейнерът“ на Playwright

#### 🏗️ POM + Composition (НЕ inheritance като в C#)

* Page Object = **thin abstraction**, не business logic dump
* **Composition**: Page използва други Page-и / Components
* Component-based POM (Card, Modal, Header)
* Без `new Page()` в test → идва от fixture

> ❌ Anti-pattern: огромни Page класове

#### 🎯 Locators & Assertions

* `locator()` vs `getByRole` / `getByTestId`
* **Web-first assertions**
* `expect.poll()` за async state
* **Soft assertions** (`expect.soft`) → multiple failures

#### 🔌 API Testing (`request`)

* `APIRequestContext`
* API setup / teardown за UI tests
* Hybrid tests: **API arrange → UI assert**
* Auth/token bootstrapping през API

#### 🔐 StorageState (Auth без login)

* `storageState.json`
* Multi-user auth states
* Auth като fixture
* Кога НЕ е добра идея

#### 🧭 test.step() (репорти & дебъг)

* Семантични стъпки
* По-добри HTML / Allure репорти
* Четими CI логове

#### ⚙️ Parallelism & Sharding

* `fullyParallel`
* Worker-и vs tests
* Sharding за големи test suites
* Flaky test isolation

#### 📊 Custom Reporters

* HTML
* Allure
* Custom JSON reporters
* Reporters за CI

---

## 2️⃣ Playwright MCP (Model Context Protocol) – какво е това животно 🧠⚙️

Това е **ново и advanced**, и все още малко хора реално го разбират.

### MCP накратко

**MCP = стандарт за това как AI модели (LLMs) работят с реални инструменти и контекст**.

В твоя случай:

```
AI ↔ Playwright ↔ Browser ↔ App under test
```

Тоест AI-то **не само „генерира код“**, а:

* вижда DOM
* клика
* чете текст
* валидира състояние
* взима screenshots
* взима logs

🔥 Държи се като **intelligent test agent**.

---

## 3️⃣ Как MCP се връзва с Playwright

Playwright е перфектен за MCP, защото:

* има стабилен API
* може да работи headless
* може да се контролира програмно
* има директен access до `page`, `locators`, `network`

### Какво прави MCP + Playwright

1. AI казва:

   > „Отвори страницата, логни се, намери бутона **Submit**, виж дали е disabled“
2. Playwright изпълнява
3. Резултатът се връща обратно в модела
4. Моделът **взима решение какво да прави след това**

➡️ **Feedback loop**, не еднопосочно script execution.

---

## 4️⃣ Реални use cases (много важно)

### 🧪 1. AI-assisted test creation

* AI минава през UI
* сам открива flows
* генерира test cases
* превръща ги в Playwright tests

⚠️ **Не replace-ва QA**, а го speed-ва ×5.

---

### 🧪 2. Self-healing tests (тук става яко)

* Locator се чупи ❌
* AI:

  * гледа DOM
  * сравнява semantic meaning
  * намира новия елемент
  * предлага fix

👉 **Future-level automation**.

---

### 🧪 3. Exploratory testing с AI

Вместо:

> „Щракай тук, щракай там“

Имаш:

> „Explore critical paths for checkout flow and report anomalies“

AI + Playwright =

* кликове
* неочаквани състояния
* JS errors
* network failures

---

### 🧪 4. Debugging failed tests

* Test пада в CI
* AI:

  * чете trace
  * screenshots
  * console errors
  * network calls
* казва:

  > „Test failed because API X returned 500 after retry“

🔥 **Зверски time saver**.

---

## 5️⃣ Трябва ли ти това СЕГА?

Честно и QA-to-QA:

* ❌ Не за daily work още
* ✅ Да го знаеш концептуално – **ДА**
* 🔥 За future-proof senior profile – **АБСОЛЮТНО**

На интервю:

> „Работя с Playwright + TypeScript и следя MCP / AI-driven automation подходи“

= **+100 аура**.

---

## 6️⃣ Разширен Playwright Roadmap (TypeScript-first)

> Цел: **от beginner → confident senior-level automation engineer**

---

### 🟢 Фаза 0 – TypeScript & JS Fundamentals (задължително)

> ⚠️ Това е критично, ако идваш от C#

#### TypeScript специфики (MUST KNOW)

* `type` vs `interface`
* Union / Literal types (`'admin' | 'user'`)
* Optional chaining (`?.`)
* Nullish coalescing (`??`)
* Enums (и кога да НЕ ги ползваш)
* Generics (`<T>`)
* Async / Await (Promise mental model)

#### JavaScript поведение (често чупи тестове)

* Truthy / Falsy
* `undefined` vs `null`
* Reference vs Value
* Closures (callbacks в retries)

---

### 🟢 Фаза 1 – Playwright Core & Clean Tests

* Playwright config (`playwright.config.ts`)
* Projects (multi-browser, mobile)
* Auto-waits & retries
* Screenshots / video / traces
* Stable locators стратегия

#### Архитектура

* Tests = **business flow**
* Pages = **UI abstraction**
* Fixtures = **context & setup**

---

### 🟡 Фаза 2 – POM, Components & E2E

#### POM Best Practices

* Малки Page класове
* Component Objects (Button, Modal, Table)
* Reusable assertions

#### E2E стратегия

* Happy paths
* Critical paths
* NO over-mocking
* API preconditions

---

### 🟡 Фаза 3 – API + UI Hybrid Testing

* Auth през API
* Data seeding
* Backend validation
* Contract-level asserts

---

### 🟠 Фаза 4 – Debugging & Stability

* Traces (local + CI)
* Flaky test analysis
* Test isolation
* Deterministic data

---

### 🟠 Фаза 5 – Reporting & CI/CD

* HTML / Allure reports
* GitHub Actions / GitLab CI
* Artifacts (screenshots, traces)
* Parallel execution в CI

---

### 🔴 Фаза 6 – Advanced / Senior Level

* Custom fixtures architecture
* Multi-repo test strategy
* Cross-env execution
* Performance smoke tests
* AI-assisted testing (MCP-ready)

---

### 🧠 Mental Model (най-важното)

* Tests описват **какво**, не **как**
* Page Objects скриват UI детайли
* Fixtures контролират state
* Playwright чака вместо теб – ако му позволиш

👉 Ако това ти е ясно – вече си **над 80% от QA automation пазара**.
