## Install `vaultusaurus`

```bash
npm i vaultusaurus
```

## Updating `docusaurus.config.ts` or `docusaurus.config.js`

1. Import necessary modules

```typescript
import {
  docusaurusPluginVaultusaurus,
  docusaurusThemeVaultusaurus,
  remarkVaultusaurus,
} from "vaultusaurus";
```

2. Add `remarkVaultusaurus` to `beforeDefaultRemarkPlugins`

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
            [remarkVaultusaurus],
          ],
        },
        ...
      } satisfies Preset.Options,
    ],
  ],
  ...
}

```

> [!NOTE]
> Refer to https://docusaurus.io/docs/markdown-features/plugins for more details

3. Add `docusaurusPluginVaultusaurus` to `plugins`

```typescript
const config: Config = {
  ...
  plugins: [
    ...
    docusaurusPluginVaultusaurus,
  ]
  ...
}
```

> You can refer to a working example at https://github.com/chanjunren/chanjunren.github.io/blob/master/www/docusaurus.config.ts

## Rendering Local Graph

> [!TIP]
>
> You can render this whereever you like, for me, I [swizzled](https://docusaurus.io/docs/swizzling) docusaurus's TOC component and added the graph there

> [!IMPORTANT]
>
> `LocalGraph` must be wrapped in Docusaurus's [BrowserOnly](https://docusaurus.io/docs/docusaurus-core#browseronly) component

```typescript
import BrowserOnly from "@docusaurus/BrowserOnly";
import type { WrapperProps } from "@docusaurus/types";
import TOC from "@theme-original/TOC";
import LocalGraph from "@theme/LocalGraph";
import type TOCType from "@theme/TOC";

type Props = WrapperProps<typeof TOCType>;

export default function TOCWrapper(props: Props): JSX.Element {
  return (
    <>
      <BrowserOnly>{() => <LocalGraph />}</BrowserOnly>
      <TOC {...props} />
    </>
  );
}
```
