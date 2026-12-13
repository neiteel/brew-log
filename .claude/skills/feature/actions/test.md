# Test Action

This project has no committed test suite. Verify features end-to-end in a real browser.

1. Read current-feature.md to understand what was implemented and each step's "done when"
2. Make sure `pnpm dev` is running
3. Drive the affected flows with the Playwright MCP:
   - Check behavior, not just rendering: submit forms, confirm state changes, check the a11y tree for semantics
   - Check desktop and a 375px viewport for UI changes
   - Use a throwaway route or script if needed; delete it afterwards
4. If assertions also need the database, write a one-off script with the `puppeteer` devDependency that drives the browser and queries the DB in one run; delete it afterwards
5. Never write credentials into any file. Delete any test data you created
6. Run `pnpm lint` and `pnpm build`
7. Record what was verified (and what could not be, and why) under "驗證方式" in current-feature.md, so it carries into the history file on complete
