---
name: creating-shared-components
description: Use when the user says "quiero crear un nuevo componente", asks to identify repeated UI patterns, wants to extract shared components, standardize a UI element across the codebase, or is building a new feature that may need a reusable component. Also use when auditing for reusable code or checking if existing shared components cover a new use case.
---

# Creating Shared Components

## Overview

Systematic process for identifying repeated UI patterns, designing minimal shared components, applying them across the codebase, and documenting exclusions. The same process applies whether extracting from existing code or building a new feature that introduces a reusable pattern.

**Core principle:** Audit first, decide second, implement third. Never create a component without knowing exactly how many places use the pattern and what variations exist.

## Two Entry Points

```dot
digraph entry_points {
  rankdir=TB;
  "User request" [shape=doublecircle];
  "Extracting from existing code?" [shape=diamond];
  "Building new feature?" [shape=diamond];
  "AUDIT existing codebase" [shape=box];
  "CHECK existing shared components" [shape=box];
  "Shared component exists?" [shape=diamond];
  "Use it + extend if needed" [shape=box];
  "Pattern repeats 3+ times?" [shape=diamond];
  "Create shared component" [shape=box];
  "Build inline (no component)" [shape=box];
  "PRESENT findings" [shape=box];
  "DECIDE API" [shape=box];
  "CREATE component" [shape=box];
  "APPLY everywhere" [shape=box];
  "REPORT exclusions" [shape=box];

  "User request" -> "Extracting from existing code?" [label="'quiero crear\nun componente'"];
  "User request" -> "Building new feature?" [label="new feature"];
  "Extracting from existing code?" -> "AUDIT existing codebase";
  "Building new feature?" -> "CHECK existing shared components";
  "CHECK existing shared components" -> "Shared component exists?" ;
  "Shared component exists?" -> "Use it + extend if needed" [label="yes"];
  "Shared component exists?" -> "Pattern repeats 3+ times?" [label="no"];
  "Pattern repeats 3+ times?" -> "Create shared component" [label="yes"];
  "Pattern repeats 3+ times?" -> "Build inline (no component)" [label="no"];
  "AUDIT existing codebase" -> "PRESENT findings";
  "Create shared component" -> "PRESENT findings";
  "PRESENT findings" -> "DECIDE API";
  "DECIDE API" -> "CREATE component";
  "CREATE component" -> "APPLY everywhere";
  "APPLY everywhere" -> "REPORT exclusions";
}
```

---

## Phase 1: AUDIT — Find All Instances

Search the entire codebase for the pattern using Grep and Glob. Count exact occurrences. Note every variation.

**What to capture per instance:**

| Data point | Why |
|---|---|
| File path + line number | To navigate and apply later |
| Exact props/attributes used | To design the minimal API |
| Structural variations | To know which cases are "standard" vs "edge" |
| Context blockers | Non-string values, custom layout, conditional logic |

**Search strategy:**
```
1. Grep for the HTML structure (e.g. "appearance-none" for custom selects)
2. Grep for related CSS classes (e.g. "pr-9" + chevron pattern)
3. Glob for files in the target directories (pages/, components/)
4. Read each match to understand the full context
```

**Output:** A concrete number and a list.

> "This pattern appears in **17 files**, **22 total instances**. 19 are standard, 3 have variations."

### Real example: SelectField audit

```
Grep: "appearance-none" in components/ and pages/
  → 22 matches in 17 files

Variations found:
  - 19 use v-model with string values         → standard
  - 2 use :value="null" or :value="7"         → non-string, can't use component
  - 1 needs flex-1 on wrapper div             → layout conflict with inheritAttrs
```

---

## Phase 2: PRESENT — Visual HTML Report

Create an **HTML file** (not markdown) the user opens in the browser. Use Tailwind CDN.

**Why HTML and not markdown:** The user needs to SEE the pattern visually — repeated code side-by-side, the proposed component, the impact. A table in markdown doesn't communicate "this is the same 12 lines repeated 14 times" the way a visual diff does.

**Structure of the HTML:**

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <title>Audit: [Component Name]</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50 py-10 px-4">
  <div class="max-w-4xl mx-auto space-y-10">

    <!-- 1. Header: what and how many -->
    <section>
      <h1 class="text-2xl font-bold">Select con chevron custom</h1>
      <p class="text-gray-500">22 instancias en 17 archivos — 710 lineas eliminables</p>
    </section>

    <!-- 2. Side-by-side: repeated code vs proposed component -->
    <section>
      <div class="grid grid-cols-2 gap-4">
        <div>
          <h3 class="font-semibold mb-2">Codigo actual (repetido 22x)</h3>
          <pre><!-- 12 lines of repeated code --></pre>
        </div>
        <div>
          <h3 class="font-semibold mb-2">Con SelectField (2 lines)</h3>
          <pre><!-- the replacement --></pre>
        </div>
      </div>
    </section>

    <!-- 3. Proposed API: props table -->
    <section>
      <h2 class="text-lg font-semibold">API propuesta</h2>
      <table><!-- props, slots, emits --></table>
    </section>

    <!-- 4. Variations found -->
    <section>
      <h2 class="text-lg font-semibold">Variaciones encontradas</h2>
      <!-- cards for each variation with visual mockup -->
    </section>

    <!-- 5. Impact summary -->
    <section>
      <h2 class="text-lg font-semibold">Impacto</h2>
      <p>22 instancias → ~710 lineas eliminadas</p>
    </section>

  </div>
</body>
</html>
```

**Key:** The user should understand the proposal in 30 seconds by scanning the HTML.

---

## Phase 3: DECIDE — Minimal API

Design the smallest possible API that covers ALL standard instances.

### Design rules

| Rule | Example |
|---|---|
| Slots over props for complex content | `<slot />` not `:content="html"` |
| `v-model` for two-way binding | `modelValue` + `update:modelValue` |
| `inheritAttrs: false` + `v-bind="$attrs"` for wrappers | SelectField forwards class/disabled/required to the inner `<select>` |
| CSS vars for theming | `var(--color-primary)` not `bg-blue-600` |
| No props for one-off cases | If only 1 of 22 instances needs it, don't add a prop |
| Extend later, not upfront | Add slots/props only when a real instance demands it |

### Decision criteria

| Instances | Action |
|---|---|
| 3+ with same structure | Extract to shared component |
| 2 instances, 10+ lines each | Extract (complexity justifies it) |
| 2 instances, simple | Leave inline |
| 1 instance | Never extract |

### Real example: PageTable API evolution

**Initial design (covered 2/11 pages):**
```
Props: title, subtitle
Slots: #actions, #filters, default
```

**After audit revealed back-link pages couldn't use it, extended with 1 slot:**
```
Props: title, subtitle
Slots: #nav, #actions, #filters, default    ← added #nav
```

**Result:** 10/11 pages covered. The 11th (solicitudes) has a two-column layout — genuinely incompatible.

**Lesson:** Don't add all possible slots upfront. Ship the minimal version, identify what's blocked, extend only for real cases.

---

## Phase 4: CREATE — Build the Component

Write the component file. Target under 50 lines.

### Checklist

- [ ] TypeScript props with `defineProps<{}>()`
- [ ] Emits with `defineEmits<{}>()` (if applicable)
- [ ] CSS vars for theme colors
- [ ] Works with existing class patterns
- [ ] No features beyond what current instances need
- [ ] File in `components/ui/` (or appropriate directory)

### Real example: SelectField (30 lines)

```vue
<template>
  <div>
    <label v-if="label" class="label" :class="{ 'label-required': required }">
      {{ label }}
    </label>
    <div class="relative">
      <select
        v-bind="$attrs"
        :value="modelValue"
        class="input appearance-none pr-9"
        @change="emit('update:modelValue', ($event.target as HTMLSelectElement).value)"
      >
        <slot />
      </select>
      <svg class="pointer-events-none absolute right-2.5 top-1/2 -translate-y-1/2 w-4 h-4"
           style="color: var(--color-text-muted)" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
      </svg>
    </div>
  </div>
</template>

<script setup lang="ts">
defineOptions({ inheritAttrs: false })
defineProps<{
  modelValue?: string | number
  label?:      string
  required?:   boolean
}>()
const emit = defineEmits<{
  (e: 'update:modelValue', value: string): void
}>()
</script>
```

**Key decisions in this example:**
- `inheritAttrs: false` so `class`, `disabled`, `@change` go to `<select>`, not the wrapper `<div>`
- Options passed via `<slot />` (not a prop) because existing code already has `<option>` tags
- Emits `string` always (HTMLSelectElement.value is always string) — this is a known limitation documented in the exclusions

---

## Phase 5: APPLY — Migrate All Instances

Work through files systematically in batches of 3-5.

### Per-file checklist

```
1. Read the file (never edit blind)
2. Replace the pattern with the component
3. Remove now-unused imports (icons, utilities)
4. Verify the replacement is structurally correct
```

### After each batch

```
Run tests → verify count matches (e.g. 880/880)
If a test breaks → fix before continuing
```

### Patterns for different replacement types

**Simple replacement (label + input + error → FormField):**
```vue
<!-- BEFORE: 4 lines -->
<div>
  <label class="label label-required">Nombre</label>
  <input v-model="form.name" class="input" :class="{ 'input-error': errors.name }" />
  <p v-if="errors.name" class="mt-1 text-xs text-red-600">{{ errors.name }}</p>
</div>

<!-- AFTER: 3 lines -->
<FormField label="Nombre" required :error="errors.name">
  <input v-model="form.name" class="input" :class="{ 'input-error': errors.name }" />
</FormField>
```

**Wrapper replacement (page layout → PageTable):**
```vue
<!-- BEFORE: 12 lines of header -->
<div class="page-table">
  <div class="flex items-center justify-between">
    <div>
      <h1 class="text-2xl font-bold text-gray-900">Pacientes</h1>
      <p class="text-sm text-gray-500">120 registrados</p>
    </div>
    <button class="btn-primary">+ Nuevo</button>
  </div>
  <TblSearch v-model="search" />
  <!-- table content -->
</div>

<!-- AFTER: component + named slots -->
<PageTable title="Pacientes" subtitle="120 registrados">
  <template #actions>
    <button class="btn-primary">+ Nuevo</button>
  </template>
  <template #filters>
    <TblSearch v-model="search" />
  </template>
  <!-- table content -->
</PageTable>
```

**Slot migration (tabs/KPIs in default slot):**
```vue
<!-- Content that doesn't fit named slots goes in the default slot -->
<PageTable title="Consultas en curso">
  <template #actions>
    <button class="btn-secondary">Actualizar</button>
  </template>

  <!-- KPI cards in default slot (before the table) -->
  <div class="grid grid-cols-4 gap-4">
    <div class="card p-4 text-center">...</div>
  </div>

  <!-- Table in default slot (after KPIs) -->
  <div ref="tableRef" class="flex-1 min-h-0 flex flex-col gap-4">
    ...
  </div>
</PageTable>
```

### Track exclusions as you go

Keep a running list of files you skip and why. Don't try to remember at the end.

---

## Phase 6: REPORT — Document Exclusions

Present to the user a clear table of what doesn't apply and why.

### Format

| Component | File | Reason |
|---|---|---|
| SelectField | `SharePrescriptionModal.vue` | `:value="null"` and `:value="7"` — component emits string only, would break null/number logic |
| SelectField | `ScheduledReminderCard.vue` | Wrapper `<div>` needs `flex-1` — `inheritAttrs: false` puts class on `<select>`, not on wrapper |
| PageTable | `solicitudes/index.vue` | Two-column layout with side panel — not a table page |
| PageTable | `payments/index.vue` | Uses `p-6 space-y-5` (scrollable card list), not `page-table` (fixed-height table) |
| ToggleSwitch | `patients/[id]/edit.vue` | Custom pink `bg-pink-500` toggle for pregnancy — semantic color, not standard blue |
| FormField | Radio buttons, DatePicker | Non-standard input structure — FormField slot expects a single input element |

### Visual report (optional, for complex audits)

For audits with many exclusions, create a second HTML file showing:
- Each exclusion with a visual mockup of WHY it breaks
- Interactive demos where possible (e.g. select emitting wrong type)
- Side-by-side comparison: "with component (broken)" vs "current code (correct)"

---

## Entry Point B: New Feature Check

When building a new feature, BEFORE writing any UI:

```dot
digraph new_feature {
  "Building new UI" -> "Does a shared component exist for this pattern?";
  "Does a shared component exist for this pattern?" -> "Use it" [label="yes"];
  "Does a shared component exist for this pattern?" -> "Will this pattern repeat 3+ times?" [label="no"];
  "Will this pattern repeat 3+ times?" -> "Create shared component first" [label="yes"];
  "Will this pattern repeat 3+ times?" -> "Build inline" [label="no"];
  "Use it" -> "Does it need extension?" ;
  "Does it need extension?" -> "Add slot/prop to cover new case" [label="yes"];
  "Does it need extension?" -> "Done" [label="no"];
}
```

### Checklist for new features

1. **Check `components/ui/`** for existing shared components
2. **If one exists** — use it. If it's 90% right but missing a slot/prop, extend it (like adding `#nav` to PageTable)
3. **If none exists** — check if the new pattern will appear in 3+ places in the feature. If yes, create the component first
4. **If building inline** — write it cleanly so it's easy to extract later if the pattern proliferates

### Real example: extending PageTable for back-links

**Situation:** PageTable existed with `#actions` and `#filters`. New inventory pages needed a back-link before the title.

**Fix:** Added one slot (`#nav`) to PageTable — 3 lines of code:
```vue
<!-- Added to PageTable.vue -->
<slot name="nav" />
```

**Result:** 5 more pages could now use PageTable instead of manual layout.

---

## Common Mistakes

| Mistake | Fix |
|---|---|
| Creating component before auditing | Audit first — you'll design the wrong API without seeing all variations |
| Over-engineering the API upfront | Start with 2-3 props. Extend when real instances demand it |
| Skipping the visual presentation | The HTML file aligns expectations before writing code |
| Forcing edge cases into the component | Some instances should stay custom. Document why. |
| Not running tests between batches | A typo in file 3 is easier to find than one in file 15 |
| Adding slots/props "for the future" | Only add what current instances need |
| Forgetting to remove unused imports | After replacing a pattern, check if the file still needs ChevronDown, etc. |
| Not checking existing components first | When building new features, always check `components/ui/` before writing inline |
