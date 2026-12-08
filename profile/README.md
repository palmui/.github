<div align="center">
  <a href="https://palmui.github.io/">
    <img src="https://avatars.githubusercontent.com/u/353765730?v=4" width="104" alt="Palm UI logo">
  </a>

  <h1>Palm UI</h1>
  <p><strong>One design system. Independent components. Multiple renderers.</strong></p>
  <p>Design foundations and thoughtfully crafted UI components for the modern web.<br>Native JavaScript at the core, Vue 3 where you need it.</p>

  <p>
    <a href="https://palmui.github.io/"><strong>Explore the gallery</strong></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/palmui/palmui.github.io/tree/main/docs/components">Component documentation</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/palmui/vue">Vue adapters</a>
  </p>
  <p><code>TypeScript</code> &nbsp; <code>Vanilla JS</code> &nbsp; <code>Vue 3.5+</code> &nbsp; <code>CSS custom properties</code></p>
</div>

---

## Designed as a system, built as libraries

Palm UI separates visual foundations, component behavior and framework rendering. Use the tokens and CSS on their own, enhance native HTML with independent TypeScript libraries, or compose your application with Vue components.

The goal is a consistent visual language without coupling the entire design system to a single framework.

| Foundation | What it means |
| :--- | :--- |
| **Shared visual language** | Semantic design tokens and reusable CSS keep components consistent across renderers. |
| **Framework-independent behavior** | State, algorithms and native DOM bindings live outside the Vue layer. |
| **Composable packages** | Use the component families and styles your application needs instead of adopting everything at once. |
| **Typed interfaces** | TypeScript contracts, explicit lifecycle management and separation of rendering from behavior. |
| **Interaction quality** | Keyboard navigation, focus management, semantic markup and accessibility are part of component design. |

## Architecture

```text
              Application
          ┌─────────┴─────────┐
          │                   │
       Native DOM         Vue adapters
          │                   │
          └─────────┬─────────┘
             Component libraries
                      │
                     Core

   Tokens ──→ Shared CSS ──→ Component styles
```

The Vue adapters reuse the independent packages rather than maintaining a second implementation of their underlying algorithms. The same separation leaves room for future framework adapters without rewriting the design foundations.

### Foundations & framework integration

| Repository | Purpose |
| :--- | :--- |
| [**tokens**](https://github.com/palmui/tokens) | Semantic design tokens, eight themes, CSS variables and typed token metadata. |
| [**styles**](https://github.com/palmui/styles) | Framework-independent CSS for typography, buttons, fields, selection controls, surfaces, avatars and more. |
| [**core**](https://github.com/palmui/core) | Shared TypeScript state, subscription and lifecycle primitives. |
| [**vue**](https://github.com/palmui/vue) | Vue 3.5+ adapters, independently organized workspaces and the aggregate Vue entry point. |

### Component libraries

| Repository | Components and responsibilities |
| :--- | :--- |
| [**forms**](https://github.com/palmui/forms) | Input behavior, number and currency formatting, email, phone, OTP, password, search, tags and MentionJS-powered mention fields. |
| [**select**](https://github.com/palmui/select) | Single and multiple selection, asynchronous options, search, pagination and virtual rows. |
| [**choice**](https://github.com/palmui/choice) | Choice chips, ratings, tone selection and category scrolling. |
| [**slider**](https://github.com/palmui/slider) | Elastic and track sliders, decimal-safe stepping and range controls. |
| [**date-picker**](https://github.com/palmui/date-picker) | Civil dates, calendar, wheel, time and period picker adapters. |
| [**booking**](https://github.com/palmui/booking) | Appointment selection, availability contracts and time-slot controls. |
| [**modal**](https://github.com/palmui/modal) | Dialogs, drawers, native top-layer integration and modal lifecycle. |
| [**popover**](https://github.com/palmui/popover) | Anchored popovers, dropdown menus, tooltips and link previews. |
| [**navigation**](https://github.com/palmui/navigation) | Tabs, pagination, tree views and navigation menus. |
| [**disclosure**](https://github.com/palmui/disclosure) | Accordions, collapsible panels and animated swap panels. |
| [**upload**](https://github.com/palmui/upload) | File and image upload, dropzones, validation, queues, progress and cancellation. |
| [**table**](https://github.com/palmui/table) | Data tables, stable sorting, row selection and bulk actions. |
| [**filters**](https://github.com/palmui/filters) | Typed filter expressions, nested conditions, serialization and data-filter editors. |
| [**feedback**](https://github.com/palmui/feedback) | Consent, guided tours, timelines, polls, checklists, progress and Notifys-powered toast notifications. |
| [**cards**](https://github.com/palmui/cards) | Avatar, avatar group and profile card presentation models and native rendering. |
| [**color-picker**](https://github.com/palmui/color-picker) | Color selection, opacity and CSS color input. |
| [**carousel**](https://github.com/palmui/carousel) | Image carousel, looping, transitions and navigation controls. |
| [**media**](https://github.com/palmui/media) | Video cards, embeds and playlists, image reveal, expanding galleries and Audio-powered playback views. |

The MentionJS, Audio and Notifys integrations keep their original engines independent. Palm UI supplies themed styles and native/Vue lifecycle adapters; the engines retain ownership of editing, playback and notification behavior.

## Make it yours

The visual system is driven by CSS custom properties, with independent controls for theme, density and corner radius.

| Dark themes | Light themes |
| :--- | :--- |
| Midnight · Graphite · Ember · Slate · Carbon · Smoke | Porcelain · Paper |

After installing the foundation packages from their source builds, import the token stylesheet before the shared CSS:

```ts
import '@palmui/tokens/palm.css';
import '@palmui/styles/index.css';
```

```html
<section class="palm-ui"
         data-palm-theme="midnight"
         data-palm-density="compact"
         data-palm-radius="smooth">
  <button type="button" class="palm-ui-button palm-ui-button--primary">
    Save changes
  </button>
</section>
```

No Vue runtime is needed for these foundational styles. Interactive component packages provide their own bindings and styles where applicable.

## Explore the components

The [**interactive gallery**](https://palmui.github.io/) is the central showcase for Palm UI. It brings the component catalog, configurable playgrounds, code examples and API documentation together.

- Compare Vue and Vanilla JS implementations where both renderers are available.
- Explore themes, density, radius and responsive preview widths.
- Inspect component states, interaction options and generated examples.
- Read [component API documentation](https://github.com/palmui/palmui.github.io/tree/main/docs/components) directly from the source.

The gallery includes production-build browser tests and Vue/Vanilla visual regression checks for covered scenarios. These help keep behavior, geometry and styling consistent as components move into independent packages.

## Development & availability

Palm UI is under active development. Components are being extracted into independent repositories and integrated into the gallery; coverage varies by package and renderer. Until npm releases are available, follow each package's build instructions or use pinned source revisions and locally packed archives.

To run the gallery from source, install Git, Node.js 24 and npm:

```sh
git clone https://github.com/palmui/palmui.github.io.git
cd palmui.github.io
npm run bootstrap
npm run dev
```

The bootstrap script builds dependencies from pinned public commits. See the [gallery repository](https://github.com/palmui/palmui.github.io) for production build and test commands.

Report issues or propose improvements in the repository responsible for the relevant component. Consult each repository for its license and contribution details.

---

<div align="center">
  <strong>Independent by architecture. Consistent by design.</strong>
  <br>
  <a href="https://github.com/orgs/palmui/repositories">All repositories</a>
  &nbsp;·&nbsp;
  <a href="https://palmui.github.io/">Palm UI gallery</a>
</div>
