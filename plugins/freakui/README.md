# FreakUI

Build a single-target, multi-platform native Swift application for iPhone, iPad, and macOS from one prompt. FreakUI establishes a robust clean architecture foundation with dependency injection, programmatic navigation, MVVM, and platform-specific root views. Its custom theme initialization, precision-focused components, utilities, and extensions give the interface a distinct and consistent identity. Beyond project creation, dedicated FreakUI skills help shape interface sections, add components, and evolve the interface as the app grows.

## What it does

- **Create a FreakUI app** (`create-app`): turn one confirmed brief into a single-target project for iPhone, iPad, macOS, or all three, with MVVM, dependency injection, typed navigation, platform-specific root views, a custom theme, and local example content already in place.
- **Build a FreakUI dashboard** (`build-dashboard`): compose metrics, progress, charts, breakdowns, and activity into one adaptive product screen.
- **Add a FreakUI component** (`add-component`): replace generic SwiftUI with a focused FreakUI control, row, chart, feedback state, layout, or navigation surface.

App generation requires a FreakUI account with generation access. Dashboard and component work run locally against the open-source FreakUI package. The plugin may explain that generation is unavailable, but it never shows plans, starts checkout, manages a subscription, or recommends a purchase.

## Output

The normal result is deliberately short:

- **Ready** when the project was created and every selected platform was verified.
- **Created — verification incomplete** when the project exists but the local environment stopped verification.
- **Could not complete** when generation, materialization, or verification failed.

## Boundaries

- The generator creates a new project only; it never merges into an existing project.
- If the authenticated generator connection is unavailable, project creation stops without writing files. It never substitutes a local foundation, example project, dashboard workflow, or component workflow for service generation.
- Dashboard and component skills make focused local changes only when you ask for implementation.
- Supports exact FreakUI Core `0.5.0-beta` for generated projects.

## What it connects to, runs, and downloads

- **Remote service:** `create-app` signs in to `https://www.freakui.com/mcp` and sends a normalized app request and a retry ID. For custom fonts, the request includes family names, file names, PostScript names, and checksums. The destination path, your repository, the original prompt history, font files, and generated source are not sent.
- **Local scripts:** bundled Node.js scripts write the returned project into a new or empty folder and verify it. A bundled Swift script reads metadata from font files you choose.
- **Build tools:** `create-app` uses Xcode command-line tools on your Mac to resolve packages and compile the generated project. It does not sign, archive, deploy, or publish the app.
- **Downloads:** package resolution downloads FreakUI from `https://github.com/valzubkov/FreakUI`.

`build-dashboard` and `add-component` work on your local project and do not call the FreakUI generation service. The plugin does not launch, sign, archive, deploy, publish, or configure App Store delivery.

## Policies

- [Privacy Policy](https://www.freakui.com/privacy)
- [Terms and Conditions](https://www.freakui.com/terms)
- [Refund Policy](https://www.freakui.com/refund)
