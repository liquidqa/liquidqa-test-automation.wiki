# Locators Reference

## [DOM-Based Locators]

| Locator Type                   | Syntax Example                                 | Description                             |
|-------------------------------|-----------------------------------------------|---------------------------------------|
| By Tag name                   | `page.locator('tag')`                          | Select by HTML tag                     |
| By ID                         | `page.locator('#id')`                          | Select by element ID                   |
| By Class value                | `page.locator('.className')`                   | Select elements containing class      |
| By full Class value           | `page.locator('[class="exactClassName"]')`    | Select elements with exact class attr |
| By Attribute                  | `page.locator('[attr="value"]')`               | Select elements by attribute           |
| By combining selectors        | `page.locator('tag[attr="value"][attr2]')`     | Combine multiple attribute selectors   |
| By XPath (not recommended)   | `page.locator('//*[@id="value"]')`             | Select by XPath (avoid if possible)    |

---

## [User-Facing Locators]

| Locator Type                 | Syntax Example                                   | Description                            |
|-----------------------------|-------------------------------------------------|--------------------------------------|
| By partial text match        | `page.locator(':text("partialText")')`          | Match elements containing text       |
| By exact text match          | `page.locator(':text-is("exactText")')`         | Match elements with exact text        |
| By visible text             | `page.getByText('visibleText')`                    | Match element by visible text         |
| By role                     | `page.getByRole('roleName', { name: 'accessibleName' })` | Match by ARIA role and accessible name |
| By label                   | `page.getByLabel('labelText')`                    | Match input by associated label       |
| By placeholder             | `page.getByPlaceholder('placeholderText')`        | Match input by placeholder text       |
| By test ID (data-testid)    | `page.getByTestId('testIdValue')`                  | Match by `data-testid` attribute       |
| By title                   | `page.getByTitle('pageTitle')`                      | Match element by title attribute       |