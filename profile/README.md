<div align="center">
  <a href="https://palmui.github.io/">
    <img src="https://avatars.githubusercontent.com/u/353765730?v=4" width="104" alt="Palm UI logo">
  </a>
  <h1>Palm UI</h1>
  <p>One visual system. Native JavaScript components and Vue 3.5+ adapters.</p>
  <p><a href="https://palmui.github.io/"><strong>Explore the interactive gallery</strong></a> · <a href="https://github.com/palmui/palmui.github.io/tree/main/docs/components">Component guides</a> · <a href="https://github.com/palmui/vue">Vue packages</a></p>
</div>

Palm UI provides themed web controls, interactive components and independent TypeScript models. Use the CSS with native HTML, mount the DOM bindings in a JavaScript application, or integrate the Vue adapters. The gallery lets you compare the available renderers, adjust component options and copy usage examples.

## Choose a package

| Foundations | Purpose |
| --- | --- |
| [Tokens](https://github.com/palmui/tokens) | Eight themes, CSS custom properties and typed token values |
| [Styles](https://github.com/palmui/styles) | Buttons, fields, typography, avatars, surfaces and other CSS primitives |
| [Core](https://github.com/palmui/core) | Stores, subscriptions and DOM lifecycle utilities |
| [Vue](https://github.com/palmui/vue) | Vue 3.5+ component adapters |

| Component family | Controls |
| --- | --- |
| [Forms](https://github.com/palmui/forms) | Text, number, currency, email, phone, OTP, password, search, tags and mentions |
| [Select](https://github.com/palmui/select) | Single, multiple and cascading selection, country and time-zone selection |
| [Choice](https://github.com/palmui/choice) · [Slider](https://github.com/palmui/slider) | Chips, ratings, tones, category scrolling, elastic and track sliders |
| [Date picker](https://github.com/palmui/date-picker) · [Booking](https://github.com/palmui/booking) | Date/time/period selection, availability and appointment selection |
| [Modal](https://github.com/palmui/modal) · [Popover](https://github.com/palmui/popover) | Dialogs, drawers, dropdowns, tooltips and link previews |
| [Navigation](https://github.com/palmui/navigation) · [Disclosure](https://github.com/palmui/disclosure) | Tabs, pagination, trees, menus, accordions and swap panels |
| [Upload](https://github.com/palmui/upload) · [Table](https://github.com/palmui/table) · [Filters](https://github.com/palmui/filters) | File selection and transfers, tabular data and typed filter expressions |
| [Feedback](https://github.com/palmui/feedback) | Consent, tours, timelines, polls, checklists, indicators and notifications |
| [Cards](https://github.com/palmui/cards) · [Color picker](https://github.com/palmui/color-picker) | Avatars, profile cards and color selection |
| [Carousel](https://github.com/palmui/carousel) · [Media](https://github.com/palmui/media) | Carousels, image galleries, video and audio playback views |

Mention fields, audio and notifications integrate the independent [MentionJS](https://github.com/Shelamkoff/mentionjs), [Audio](https://github.com/Shelamkoff/audio) and [Notifys](https://github.com/Shelamkoff/notifys) engines.

## Apply a theme

After obtaining compatible source-built packages, load the tokens and shared CSS in a CSS-aware application:

```ts
import '@palmui/tokens/palm.css';
import '@palmui/styles/index.css';
```

```html
<section class="palm-ui" data-palm-theme="midnight">
  <button type="button" class="palm-ui-button palm-ui-button--primary">Save</button>
</section>
```

Themes: midnight, graphite, ember, slate, carbon, smoke, porcelain and paper. Adjust density and radius independently using the [token package](https://github.com/palmui/tokens).

The gallery runs a pinned set of source-built packages. See each package for its API, requirements and license; registry availability is not assumed.
