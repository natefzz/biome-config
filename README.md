# @fqqz/biome-config

Personal [Biome](https://biomejs.dev/) preset.

Requires Biome 2.6.4 or newer.

## Install

```bash
bun add -D @biomejs/biome @fqqz/biome-config
```

## Use

`biome.json`:

```json
{
  "$schema": "https://biomejs.dev/schemas/xxx/schema.json",
  "extends": ["@fqqz/biome-config"]
}
```

Match `$schema` to the installed Biome version.

Override:

```json
{
  "extends": ["@fqqz/biome-config"],
  "formatter": { "indentWidth": 4 }
}
```

## What's set

- VCS: git, reads `.gitignore`
- Formatter: 2 spaces
- JS: single quotes, `asNeeded` semicolons, all trailing commas
- Linter: `recommended`
  - `suspicious/noUnknownAtRules`: off (Tailwind `@apply`, `@variant`, …)
  - `nursery/useTailwindSortedClasses`: error
  - Uses Biome's default Tailwind functions, including `clsx`, `cn`, `tw`
    (also `tw.div`), `cva`, and `tv`
- Assist: organize imports
- CSS: Tailwind directives

For custom Tailwind theme values, utilities, or variants, set the stylesheet in
the consuming project's `biome.json`:

```json
{
  "extends": ["@fqqz/biome-config"],
  "tailwind": {
    "stylesheet": "./src/app.css"
  }
}
```

Replace the path with your project's Tailwind CSS entry file. Custom function
names can be configured through `tailwind.mergeFunctions` and
`tailwind.variantFunctions`; each list replaces Biome's defaults.

## Scripts

```json
{
  "scripts": {
    "stc": "biome lint --unsafe --write --only=nursery/useTailwindSortedClasses ./src"
  }
}
```

`stc` = sort Tailwind classes. `--unsafe` is required because this rule's fix is
classified as unsafe.

## Publish

```bash
npm version patch
npm publish
```

## License

MIT
