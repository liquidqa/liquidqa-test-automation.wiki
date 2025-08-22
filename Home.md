Hints

#Locators

- by Tag name
page.locator('tagName')

- by ID
page.locator('#id')

- be Class value
page.locator('.class-name')

- by Class value [full]
page.locator('[class="fullValue"]')

- by Attribute
page.locator('[placeholder="value"]')

- by Xpath  - NOT GOOD/REC for Playwright 
page.locator('//*[@id="value"]')

- by partial text match
page.locator(':text("someText")')

- by exact text match
page.locator(':text-is("exactText")')
