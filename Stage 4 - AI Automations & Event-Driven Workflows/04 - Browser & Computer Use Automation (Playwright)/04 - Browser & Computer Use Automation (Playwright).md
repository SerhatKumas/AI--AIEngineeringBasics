# Element 4.4 — Browser & Computer Use Automation (`Playwright`)

> **Core Question:** *How do AI agents automate legacy web portals with zero APIs without breaking every time a CSS class name changes?*

---

## 1. Under the Hood: Accessibility Trees (`AXTree`) vs. CSS Selectors
Modern web apps bundle obfuscated CSS (`div.sc-kLwhQv.f39a`). Any script relying on brittle XPath/CSS breaks on the next frontend deploy.
- **Semantic ARIA & Accessibility Tree:** Screen readers and modern AI browser agents (`Playwright` + `browser-use`) inspect the browser's **Accessibility Tree** (`button "Submit Order"`, `textbox "Email"`), which stays stable across CSS refactors!
- **Set-of-Mark (SoM) Vision Fallback:** For canvas/unlabeled UIs, draw numbered bounding boxes `[1]`, `[2]`, `[3]` over interactive elements on a screenshot so a vision LLM simply picks `"click element [14]"`.

---

## 2. Production Reliability Tips
- Save login sessions (`storage_state="auth.json"`) so workers don't re-login on every run.
- Prefer **deterministic Playwright** for known steps (login, navigation) and invoke LLM reasoning *only* for dynamic extraction or changing forms.
- Never attempt to bypass CAPTCHAs or anti-bot gates—route those cleanly to human intervention.

---

## 3. Watch, Read & Do
- **Watch:** YouTube — Search *"Playwright Python crash course"* or *"Browser Use AI agent Python tutorial"* (10–20 min).
- **Read:** [Playwright Python Docs](https://playwright.dev/python/) (*Aria Snapshots, Locators, Auth Storage State*).
- **Do:** Write an async Playwright script using semantic `get_by_role()` / `aria_snapshot()` locators to navigate a JS-rendered demo site and extract a table into a Pydantic model.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
