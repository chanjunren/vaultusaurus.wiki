1. Install `vaultusaurus`
```bash
npm i vaultusaurus
```

2. Add the following to your `docusaurus.config.js` or `docusaurus.config.ts`

```typescript
{
    ...
    presets: [
    [
      "classic",
      {
        docs: {
          ...
          beforeDefaultRemarkPlugins: [
            [convertToDocusaurusMdx, { customReplacers: [dateTagReplacer] }],
          ],
        },
        ...
      } satisfies Preset.Options,
    ],
  ],
  ...
}
```

