## [DOM - Based]

#### by Tag name:  &nbsp;  page.locator('tag')

#### by ID:  &nbsp;  page.locator('#id')

#### by Class value:  &nbsp;  page.locator('.className')

#### by full Class value:  &nbsp;  page.locator('[class="exactClassName"]')

#### by Attribute:  &nbsp;  page.locator('[attr="value"]')

#### by combining different selectors:  &nbsp;  page.locator('tag[attr="value"][attr2]')

#### by XPath - NOT RECOMMENDED for Playwright:  &nbsp;  page.locator('//*[@id="value"]')

## [User facing locators]

#### by partial text match:  &nbsp;  page.locator(':text("partialText")')
#### by exact text match:  &nbsp;  page.locator(':text-is("exactText")')
#### by role:  &nbsp;  page.getByRole('roleName',{name:'accessibleName'})
#### by label:  &nbsp;  page.getByLabel('labelText')
#### by placeholder:  &nbsp;  page.getByPlaceholder('placeholderText')
#### by visible text:  &nbsp;  page.getByText('visibleText')
#### by test ID (data-testid):  &nbsp;  page.getByTestId('testIdValue')
#### by title:  &nbsp;  page.getByTitle('pageTitle')


