## Check Merged tsconfig Configuration

When working with multiple TypeScript configuration files that use `extends`, it can be difficult to know the final merged configuration that TypeScript uses.

The `--showConfig` option displays the resolved TypeScript configuration after applying all inherited configs.

## Usage

Run:

```bash
npx tsc -p tsconfig.ng-doc.json --showConfig
```

## Check TypeScript run project error

If the error is not clear or the tsconfig file has error like paths would not be resolvable at runtime try this command

```bash
npx tsc -p tsconfig.json --noEmit
```
