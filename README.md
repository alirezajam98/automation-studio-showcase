# Automation Studio

> A complete test-automation platform — author, run and report mobile tests from one place.

**Automation Studio** (current release: **v0.4.6**) is a full test-automation platform I designed and built: a web panel, a desktop app for **macOS and Windows**, visual test authoring, parallel multi-device execution, team access and licensing — everything a QA team needs to run mobile automation without stitching tools together.

---

## What it does

### Visual authoring
- **Page Studio** — build Page Objects visually: inspect elements, capture locators and organize screens without hand-writing boilerplate.
- **Test Writer** — compose tests visually from page actions, with **locator ranking** that scores candidate locators by stability so fragile selectors are caught before they flake.
- Generates clean, maintainable automation code (Python · Appium · pytest · Page Object Model) instead of locking tests inside a proprietary format.

### Execution at scale
- **Parallel multi-device runs** across a device farm.
- **Remote agents** — execution nodes can live anywhere (lab machines, office devices, CI runners) and report back to the panel.
- Run history, live progress and per-device results in one dashboard.

### Reporting
- **Allure** reports generated automatically for every run.
- Failure screenshots, logs and step traces attached to results, so a red build explains itself.

### Team-ready
- **Team login with OIDC** — sign in with your organization's identity provider.
- Roles and shared workspaces for QA teams.
- **Licensing & payments** built in, with per-seat activation for commercial use.

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        WEB["Web panel<br/>(FastAPI)"]
        DESK["Desktop app<br/>macOS · Windows"]
    end
    WEB & DESK --> API["Automation Studio core<br/>authoring · scheduling · results"]
    API --> AUTH["Team login / OIDC<br/>licensing & payments"]
    API --> AG1["Remote agent<br/>device lab"]
    API --> AG2["Remote agent<br/>CI / office"]
    AG1 & AG2 --> DEV["Android · iOS devices<br/>(parallel execution)"]
    DEV --> REP["Allure reports<br/>screenshots · logs · traces"]
    REP --> API
```

## Highlights

| Area | Details |
|---|---|
| Authoring | Visual Page Studio + Test Writer, locator stability ranking |
| Platforms | Web panel (FastAPI) + desktop app (macOS, Windows) |
| Execution | Parallel multi-device farm, remote agents |
| Reporting | Allure, screenshots, logs, step traces |
| Access | Team login, OIDC, roles/workspaces |
| Commercial | Licensing and payments, per-seat activation |
| Current release | **v0.4.6** |

## Why I built it

After building a cross-platform automation framework (Android · iOS · PWA) at blu Bank, the bottleneck stopped being the tests themselves — it was everything around them: authoring speed, device management, reporting and team access. Automation Studio turns that whole workflow into one product, so a QA team can go from idea to a reported, parallel device run without maintaining a pile of scripts and spreadsheets.

## Built by

**Alireza Jamshidi** — QA Engineer at blu Bank, specializing in cross-platform mobile test automation (Android · iOS · PWA) and automation tooling.
[LinkedIn](https://linkedin.com/in/alireza-jamshidi-qa)

