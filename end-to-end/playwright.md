# Playwright

## Install

## Test

### Retry

You can set it globally
```js
export default defineConfig({
  retries: 3,
});
```

Or at a test level
```js
test.describe.configure({ retries: 2 });
```

[Reference](https://playwright.dev/docs/test-retries)