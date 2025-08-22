## Locators:

- by Tag name:  &nbsp;  page.locator('tagName')

- by ID:  &nbsp;  page.locator('#id')

- by Class value:  &nbsp;  page.locator('.class-name')

- by Class value [full]:  &nbsp;  page.locator('[class="fullValue"]')

- by Attribute:  &nbsp;  page.locator('[placeholder="value"]')

- by Xpath - NOT GOOD/REC for Playwright:  &nbsp;  page.locator('//*[@id="value"]')

- by partial text match:  &nbsp;  page.locator(':text("someText")')

- by exact text match:  &nbsp;  page.locator(':text-is("exactText")')