![Ensemble UI — One system. Many frameworks.](./assets/ensemble-ui-banner.png)

# Ensemble UI

**One system. Many frameworks.**

Ensemble UI (EUI) is a framework-independent UI component library and design system developed by **ILECY**. It brings a shared set of components, interaction patterns and design tokens to native Web Components, Angular, React and Vue.

Our goal is simple: build the interface once, preserve its behavior and visual identity, and let developers choose the framework that fits their application.

## Discover Ensemble

- **One component foundation:** Stencil Web Components with TypeScript contracts and generated framework integrations.
- **A consistent design language:** reusable controls, typography, spacing, semantic colors and component-level tokens.
- **Adaptable interfaces:** light, dark and system color schemes, runtime branding, scoped themes and right-to-left layouts.
- **Practical components:** inputs, selection controls, feedback, navigation, calendars and date pickers, including Gregorian and Persian/Jalali calendar support.
- **Developer experience:** typed properties and events, optional forms adapters, component metadata and interactive playgrounds.
- **Quality-conscious development:** source tests, compiled browser verification, framework integration tests, accessibility checks and performance budgets.

## Repositories

| Repository | Purpose |
| --- | --- |
| [Ensemble-ui](https://github.com/Ensemble-UI/Ensemble-ui) | Core library, design system, icons, framework integrations, documentation, build and test tooling. |
| [Ensemble-angular](https://github.com/Ensemble-UI/Ensemble-angular) | Angular playground using generated standalone Angular wrappers and forms examples. |
| [Ensemble-angular-web](https://github.com/Ensemble-UI/Ensemble-angular-web) | Angular playground using native EUI Web Components through the Stencil loader. |
| [Ensemble-react](https://github.com/Ensemble-UI/Ensemble-react) | React playground using generated React wrappers. |
| [Ensemble-vue](https://github.com/Ensemble-UI/Ensemble-vue) | Vue playground using generated Vue wrappers. |

The playground repositories are independent applications for exploring and developing the same library. They are not separate npm distributions.

## Technology

| Layer | Technologies |
| --- | --- |
| Component foundation | Stencil, Web Components, TypeScript |
| Design system | SCSS, CSS custom properties, design tokens |
| Framework integrations | Angular, React, Vue, generated Stencil adapters |
| Playground tooling | Angular CLI, Vite |
| Positioning and calendars | Floating UI, Jalali Moment |
| Verification | Node.js test runner, TypeScript, Puppeteer and Playwright |

## Get started

Install the single public package from the ILECY npm organization:

```bash
npm install @ilecy/ensemble-ui
```

Choose the native, Angular, React or Vue integration. Styles, theme utilities and optional form adapters are available through package subpaths; no separate EUI installation is required.

- [Core source and getting started guide](https://github.com/Ensemble-UI/Ensemble-ui)
- [npm package](https://www.npmjs.com/package/@ilecy/ensemble-ui)
- [GitHub organization](https://github.com/Ensemble-UI)

## Open-source licensing and attribution

The core Ensemble UI library is distributed under the MIT license. The [core repository](https://github.com/Ensemble-UI/Ensemble-ui) contains its authoritative `LICENSE` file (copyright notice dated 2024), `THIRD-PARTY-NOTICES.md` and third-party asset licenses.

Heroicons-derived artwork is credited under its MIT license; the bundled Hubot Sans font is distributed under the SIL Open Font License 1.1. Third-party dependencies and assets retain their respective licenses and attributions. The MIT license for the library does not automatically grant rights to unrelated artwork, brand marks or proprietary fonts. Refer to the applicable license and notice files for each repository.

**Ensemble UI is a product developed by ILECY.** The GitHub organization hosts the Ensemble project; its npm distribution belongs to the ILECY scope.

## Get involved

Explore the source, try a playground, report reproducible issues in the relevant repository and discuss improvements. For core component or public API issues, use the Ensemble-ui repository. Please include the package version, framework version, reproduction steps and expected behavior.

---

Made for developers and designers who believe a consistent interface should not depend on a single framework.
