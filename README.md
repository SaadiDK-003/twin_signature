<h1 align="center" style="position: relative;">
  <br>
    <img src="./assets/shoppy-x-ray.svg" alt="logo" width="200">
  <br>
  Shopify Skeleton Theme
</h1>

A minimal, carefully structured Shopify theme designed to help you quickly get started. Designed with modularity, maintainability, and Shopify's best practices in mind.

<p align="center">
  <a href="./LICENSE.md"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License"></a>
  <a href="./actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Shopify/skeleton-theme/actions/workflows/ci.yml/badge.svg"></a>
</p>

## Getting started

### Prerequisites

Before starting, ensure you have the latest Shopify CLI installed:

- [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) – helps you download, upload, preview themes, and streamline your workflows

If you use VS Code:

- [Shopify Liquid VS Code Extension](https://shopify.dev/docs/storefronts/themes/tools/shopify-liquid-vscode) – provides syntax highlighting, linting, inline documentation, and auto-completion specifically designed for Liquid templates

### Clone

Clone this repository using Git or Shopify CLI:

```bash
git clone git@github.com:Shopify/skeleton-theme.git
# or
shopify theme init
```

### Preview

Preview this theme using Shopify CLI:

```bash
shopify theme dev
```

## Theme architecture

```bash
.
├── assets          # Stores static assets (CSS, JS, images, fonts, etc.)
├── blocks          # Reusable, nestable, customizable UI components
├── config          # Global theme settings and customization options
├── layout          # Top-level wrappers for pages (layout templates)
├── locales         # Translation files for theme internationalization
├── sections        # Modular full-width page components
├── snippets        # Reusable Liquid code or HTML fragments
└── templates       # Templates combining sections to define page structures
```

To learn more, refer to the [theme architecture documentation](https://shopify.dev/docs/storefronts/themes/architecture).

### Templates

[Templates](https://shopify.dev/docs/storefronts/themes/architecture/templates#template-types) control what's rendered on each type of page in a theme.

The Skeleton Theme scaffolds [JSON templates](https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates) to make it easy for merchants to customize their store.

None of the template types are required, and not all of them are included in the Skeleton Theme. Refer to the [template types reference](https://shopify.dev/docs/storefronts/themes/architecture/templates#template-types) for a full list.

### Sections

[Sections](https://shopify.dev/docs/storefronts/themes/architecture/sections) are Liquid files that allow you to create reusable modules of content that can be customized by merchants. They can also include blocks which allow merchants to add, remove, and reorder content within a section.

Sections are made customizable by including a `{% schema %}` in the body. For more information, refer to the [section schema documentation](https://shopify.dev/docs/storefronts/themes/architecture/sections/section-schema).

### Blocks

[Blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks) let developers create flexible layouts by breaking down sections into smaller, reusable pieces of Liquid. Each block has its own set of settings, and can be added, removed, and reordered within a section.

Blocks are made customizable by including a `{% schema %}` in the body. For more information, refer to the [block schema documentation](https://shopify.dev/docs/storefronts/themes/architecture/blocks/theme-blocks/schema).

## Schemas

When developing components defined by schema settings, we recommend these guidelines to simplify your code:

- **Single property settings**: For settings that correspond to a single CSS property, use CSS variables:

  ```liquid
  <div class="collection" style="--gap: {{ block.settings.gap }}px">
    ...
  </div>

  {% stylesheet %}
    .collection {
      gap: var(--gap);
    }
  {% endstylesheet %}

  {% schema %}
  {
    "settings": [{
      "type": "range",
      "label": "gap",
      "id": "gap",
      "min": 0,
      "max": 100,
      "unit": "px",
      "default": 0,
    }]
  }
  {% endschema %}
  ```

- **Multiple property settings**: For settings that control multiple CSS properties, use CSS classes:

  ```liquid
  <div class="collection {{ block.settings.layout }}">
    ...
  </div>

  {% stylesheet %}
    .collection--full-width {
      /* multiple styles */
    }
    .collection--narrow {
      /* multiple styles */
    }
  {% endstylesheet %}

  {% schema %}
  {
    "settings": [{
      "type": "select",
      "id": "layout",
      "label": "layout",
      "values": [
        { "value": "collection--full-width", "label": "t:options.full" },
        { "value": "collection--narrow", "label": "t:options.narrow" }
      ]
    }]
  }
  {% endschema %}
  ```

## CSS & JavaScript

For CSS and JavaScript, we recommend using the [`{% stylesheet %}`](https://shopify.dev/docs/api/liquid/tags#stylesheet) and [`{% javascript %}`](https://shopify.dev/docs/api/liquid/tags/javascript) tags. They can be included multiple times, but the code will only appear once.

### `critical.css`

The Skeleton Theme explicitly separates essential CSS necessary for every page into a dedicated `critical.css` file.

## Contributing

We're excited for your contributions to the Skeleton Theme! This repository aims to remain as lean, lightweight, and fundamental as possible, and we kindly ask your contributions to align with this intention.

Visit our [CONTRIBUTING.md](./CONTRIBUTING.md) for a detailed overview of our process, guidelines, and recommendations.

## License

Skeleton Theme is open-sourced under the [MIT](./LICENSE.md) License.
# twin_signature

## Managing the client collection

The active collection contains Royal Aura, Black Dynasty, Crown Elite, Queenéa,
and Her Majesty. Each has one Size option, 50 mL. The opening quantity of five
per product is test stock; replace it with the client's actual inventory before
launch. The former eight placeholder products are archived in Shopify.

Manage prices, inventory, descriptions and photos in Shopify **Products**.
The pinned product metafields **Inspired by**, **Original retail price** (whole
PKR), and **Gender** supply the fragrance details. The approximate original
fragrance reference is shown only on full product pages and is separate from
Shopify's selling price and compare-at price. Blank metafields are hidden.

The **Women Perfumes**, **Men Colognes**, and **Unisex Perfumes** tags populate
their respective collections automatically.

In the theme editor, the homepage's Signature slideshow, Brand story, Perfume
carousel and Collection links sections can be edited, reordered, shown or hidden.
The Editorial campaign image layout preserves the full photo proportions, using
the desktop artwork on tablet/desktop and the portrait artwork below 600 px.
Empty headings, descriptions and button labels remove their markup. The earlier
photo-heavy sections are disabled and remain available for future use.

Campaign artwork and generation prompts are saved in `demo/brand-artwork/`.
Native Shopify Files supply responsive versions of those images on the store.

The homepage also includes **Fragrance ritual** and **Homepage FAQ** sections.
Edit their heading fields and individual step/question blocks in the theme
editor. FAQ entries require both a question and an answer; incomplete entries
are omitted. Completely empty story, ritual and FAQ sections take up no space.
Brand story offers a **Use dark and gold presentation** setting. Editorial
stories with only a heading or body automatically use a single column.

The collection displays up to five products together on wide desktop screens.
At narrower widths, use the visible previous/next controls or swipe the product
row. Product prices and collection link captions share aligned baselines.
Responsive layout checks are recorded in `demo/homepage-responsive-audit.json`
and empty-field checks in `demo/homepage-empty-settings-audit.json`.

Each **Collection links > Collection** block now includes a **Campaign image**
picker. These photographs are independent of product photos and collection
covers. Clear the image to use a text-only card. The default artwork uses rose
and silk for For Her, wood and leather for For Him, and amber glass and stone
for For Everyone. These are campaign moods, not fragrance ingredient claims.
Desktop and tablet use aligned image cards; phones use compact image/text rows.
The mobile campaign hero trims excess headroom while preserving both bottles.
The source artwork and built-in generation prompt set are saved in
`demo/brand-artwork/collection-prompts-v1.json` and adjacent PNG files.
