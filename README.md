# @fqqz/biome-config

Personal [Biome](https://biomejs.dev/) preset.

## Install

```bash
bun add -D @biomejs/biome @fqqz/biome-config
```

## Use

`biome.json`:

```json
{
  "$schema": "https://biomejs.dev/schemas/2.3.10/schema.json",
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
  - `nursery/useSortedClasses`: on for `clsx`, `cva`, `cn`, `tw`, `tw.*`
- Assist: organize imports
- CSS: Tailwind directives

## Scripts

```json
{
  "scripts": {
    "stc": "biome lint --unsafe --write --only=nursery/useSortedClasses ./src"
  }
}
```

`stc` = sort tailwind classes. `--unsafe` because `useSortedClasses` is nursery.

## Publish

```bash
npm version patch
npm publish
```

## License

MIT
