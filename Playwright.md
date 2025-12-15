## 1) Playwright + TypeScript (накратко, ама важно)

**защо TypeScript е „правилният“ избор**.

### Защо Playwright + TypeScript е 🔥

* **Type safety** → по-малко runtime простотии
* **Autocomplete / IntelliSense** → по-бързо писане, по-малко грешки
* **Enums, interfaces, types** → стабилен и четим framework
* **По-enterprise** → това се очаква на интервю и в сериозни проекти

### Какво реално трябва да владееш (не теория)

* `Fixtures` (custom test context)
* **POM + composition** (не наследяване като в C#)
* `expect.poll`, **soft assertions**
* **API testing** с `request`
* **StorageState** (auth без login всеки път)
* `test.step()` (много важно за репорти)
* **Parallelism + sharding**
* **Custom reporters**
---
## 2) Roadmap (как бих го подредил)

### Фаза 1

* Playwright + TypeScript (solid)
* Clean POM + fixtures
* API + UI combo

### Фаза 2

* Traces
* Custom reporters
* CI/CD (GitHub Actions / GitLab)

### Фаза 3 (advanced / future)

* MCP concepts
* AI-assisted test generation
* Smart debugging
