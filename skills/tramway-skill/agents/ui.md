# UI Rules

Load this file when the task touches pages, views, components, Tailwind, Haml markup, buttons, tables, flashes, titles, or layout containers.

## Stack And Templates

- Prefer Haml for views unless a component template already uses ERB.
- Keep JavaScript minimal. Use Stimulus if needed and avoid SPA patterns unless explicitly requested.
- If `config/importmap.rb` exists, use importmap for JavaScript. Do **not** introduce `package.json`, `node_modules`, or any npm/yarn/bun toolchain.
- Reusable UI should be implemented as ViewComponents.
- Do not add JavaScript or CSS code to Ruby helper files under `app/helpers/`. Put UI markup in views or ViewComponents, JavaScript in Stimulus or separate `.js` files, and CSS in Tailwind or separate `.css` files.
- Components should inherit from `Tramway::BaseComponent`.
- Render components with the `component` helper, not with `render ComponentClass.new(...)`.
- Do not run ORM queries or association loading in Haml views, partials, or component templates. If a view needs records or ordered collections, fetch them in the controller or in the Ruby class backing the ViewComponent before rendering. Example: `dashboard_widgets = current_user.dashboard_widgets.ordered` belongs in the controller or component Ruby file, not in the view.

```haml
-# Correct
= component 'exercises/choose_exercise', word: @choose_word

-# Wrong
= render Exercises::ChooseExerciseComponent.new(word: @choose_word)
```

## Tramway UI Helpers

- Use `tramway_navbar` for every navbar or primary navigation block unless the existing Tramway component API explicitly requires another Tramway Navbar invocation form. Do not use raw `<nav>` markup, do not use `<div>`/link groups styled as navbars, and do not build custom navbar components for standard navigation. Include at least Login and Logout links when relevant.
- The navbar brand (title, icon, link) is configured with `config.navbar = { title:, icon:, title_link: }` in `config/initializers/tramway.rb` (Tramway branch `5.0.0.1`+); icons are Font Awesome 6 classes (`fa-solid fa-heart`). Never override the brand with CSS or a copied layout. See `agents/tramway.md`.
- `with_entities:` only controls the auto-generated items derived from `config.entities`. It does **not** suppress plugin nav items (`config.plugins` entries always render, regardless of `with_entities`), and it does **not** replace custom `nav.item` calls — any items added inside the `tramway_navbar` block are merged alongside whatever `with_entities` produces, never instead of it.
- `show_version:` (default `true`, Tramway 5.0.1+) shows the Tramway gem version at the bottom of the navbar and the mobile menu; pass `show_version: false` to hide it.
- Whenever the task adds custom `nav.left { nav.item ... }` / `nav.right { nav.item ... }` items to `tramway_navbar`, pass `with_entities: false` explicitly so the auto config.entities items don't also render mixed in with the custom ones. Still expect plugin items to appear even with `with_entities: false` — that's expected, not a bug.
- Use Tramway Flash for notifications.
- Use `tramway_table` for tabular data whenever a table is needed.
- Use `tramway_row href:` for row links instead of placing a link inside a table cell.
- **NEVER place `link_to` or a raw `<a>` tag inside a `tramway_row` that already has an `href:` attribute.** The row itself is the link. If a secondary link action is needed inside the row, use `tramway_button` instead.
- Keep `preview: true` on rows unless the request explicitly needs it disabled.
- Use `tramway_button` for every button unless the existing Tramway component API explicitly requires another Tramway Button invocation form. Do not use `button_to`, do not use `<a>`/link markup with button classes, and do not use raw `<button>` markup for buttons. Always specify `color:` or `type:`.
- When placing two or more `tramway_button`s next to each other in a row, add a gap between them with `.space-x-2` on their wrapping container — the same gap the `Edit` and `Destroy` buttons use on `entities#show` (`tramway/actions_buttons_container_component.html.haml` renders its buttons inside `.flex.justify-end.mt-2.space-x-2`).
- Use `tramway_title` for the main page title.
- Use `tramway_container` for page containers.
- Use `tramway_main_container` in layouts instead of custom wrapper divs when a standard container is needed.

Flash example:

```haml
= tramway_flash text: flash[:notice], type: :hope
= tramway_flash text: 'Double check your data', type: :greed, class: 'mt-2', data: { turbo: 'false' }
```

## Forms In Views

- Use `tramway_form_for`.
- Supported helpers include `text_field`, `email_field`, `number_field`, `text_area`, `password_field`, `file_field`, `check_box`, `select`, `date_field`, `datetime_field`, `time_field`, `tramway_select`, and `submit`.
- Use `autocomplete: true` when autocomplete behavior is needed.
- Do not combine `autocomplete: true` and `multiselect: true` on the same select.
- `tramway_form_for` supports `horizontal: true`.
- To add a hint to an input inside `tramway_form_for` or `TramwayForm#fields`, pass `placeholder:` (short hints) or `hint:` (long hints) as an option to that field's helper — these keys must be used with a field, not on the form itself.

## Tailwind And Haml

- Keep `config/tailwind.config.js` managed by the generator.
- If dynamic classes are introduced, update the safelist instead of rewriting the config structure.
- Add imports to `app/assets/tailwind/application.css`.
- Avoid inline `<style>` blocks.

### MANDATORY: Dot Notation For Classes

**ALWAYS use Haml dot notation (`.class1.class2.class3`) for elements with only plain CSS/Tailwind classes. NEVER use `%div{ class: 'class1 class2 class3' }` hash syntax when all classes are plain (no square brackets).**

Correct:

```haml
.flex.items-center.gap-4
  %span.text-sm.font-medium Hello
```

Wrong — NEVER use hash syntax for plain classes:

```haml
-# BAD
%div{ class: 'flex items-center gap-4' }
  %span{ class: 'text-sm font-medium' } Hello
```

### MANDATORY: Arbitrary Values In Haml

**ALWAYS use `content_tag` with a hash when any Tailwind class contains square brackets (arbitrary values like `w-[42rem]`, `top-[10px]`, `bg-[#fff]`, etc.).**

Square brackets are Haml attribute syntax. Writing them inline will produce broken markup or a parse error. This rule has NO exceptions.

Correct:

```haml
= content_tag :div, 'Example', { class: 'w-[42rem] bg-slate-100/80' }
= content_tag :span, text, { class: 'top-[10px] left-[4px] text-[#333]' }
```

Wrong — NEVER write arbitrary Tailwind values inline in Haml:

```haml
-# BROKEN — square brackets break Haml parsing
.w-[42rem].bg-slate-100 Example
%span.top-[10px] #{text}
```

When an element has a mix of plain classes and arbitrary-value classes, use `content_tag` for the whole element:

```haml
-# All classes go into content_tag when any one of them has square brackets
= content_tag :div, 'Example', { class: 'flex items-center w-[42rem] bg-slate-100' }
```

Apply both rules to every tag you write, including ViewComponent templates.
