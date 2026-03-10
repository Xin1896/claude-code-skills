---
name: webapp-testing
description: Test local web applications using Playwright for UI verification and debugging. Use when user wants to test a running web app.
allowed-tools: Read, Write, Bash(npx playwright *), Bash(npm *)
---

# Web App Testing Skill

Test local web applications using Playwright for UI verification, screenshot comparison, and interaction testing.

## Prerequisites

```bash
# Install Playwright if not present
npm init -y
npm install -D @playwright/test
npx playwright install chromium
```

## Quick Test Script

Create a test file to verify the UI:

```javascript
// test-ui.js
const { chromium } = require('playwright');

(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage();

  // Navigate to local app
  await page.goto('http://localhost:7860');

  // Wait for page to load
  await page.waitForLoadState('networkidle');

  // Take screenshot
  await page.screenshot({ path: 'screenshot.png', fullPage: true });

  // Check for elements
  const title = await page.title();
  console.log('Page title:', title);

  // Check for errors in console
  page.on('console', msg => {
    if (msg.type() === 'error') {
      console.log('Console error:', msg.text());
    }
  });

  await browser.close();
})();
```

## Common Test Scenarios

### 1. Visual Regression
```javascript
// Compare screenshots
await page.screenshot({ path: 'current.png' });
// Use pixelmatch or similar for comparison
```

### 2. Interaction Testing
```javascript
// Click buttons
await page.click('button:has-text("Submit")');

// Fill forms
await page.fill('input[name="email"]', 'test@example.com');

// Select options
await page.selectOption('select#category', 'option1');
```

### 3. Responsive Testing
```javascript
// Test mobile viewport
await page.setViewportSize({ width: 375, height: 667 });
await page.screenshot({ path: 'mobile.png' });

// Test tablet
await page.setViewportSize({ width: 768, height: 1024 });
await page.screenshot({ path: 'tablet.png' });
```

### 4. Accessibility Audit
```javascript
// Use axe-core for a11y testing
const { injectAxe, checkA11y } = require('axe-playwright');
await injectAxe(page);
await checkA11y(page);
```

## Output

After testing, provide:
1. Screenshot of the page
2. Any console errors found
3. Interaction test results
4. Accessibility issues (if checked)
5. Recommendations for fixes
