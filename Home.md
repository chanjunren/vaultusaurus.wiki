## 🌱 Setup
1. Install `vaultusaurus`

```bash
npm i vaultusaurus
```

2. Adding `remarkVaultusaurus` to `docusaurus.config.ts`
> This module is responsible for converting Obsidian's markdown syntax to Docusaurus's markdown syntax

```typescript
import {
  docusaurusPluginVaultusaurus,
  docusaurusThemeVaultusaurus,
  remarkVaultusaurus,
} from "vaultusaurus";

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

3. Adding `docusaurusPluginVaultusaurus` to `docusaurus.config.ts`
> This module generates internal links between documents, enabling graph rendering.
> 
> You can skip this step if you don’t plan to use the graph feature.

```typescript
const config: Config = {
  ...
  plugins: [
    ... 
    [
      docusaurusPluginVaultusaurus,
      {
        ignoredGraphTags: ["wip", "backend"],
        graphStyle: {
          graphBg: "#232136",
          defaultColor: "#e0def4",
        },
      } satisfies VaultusaurusPluginOptions,
    ],
  ],
  ...
}
```

> You can refer to a working example at https://github.com/chanjunren/chanjunren.github.io/blob/master/www/docusaurus.config.ts

4. Rendering Local Graph

> [!TIP]
> You can render the graph wherever you like
> 
> For my setup, I [swizzled](https://docusaurus.io/docs/swizzling) the Docusaurus Table of Contents (TOC) component and added the graph there.

```typescript
import BrowserOnly from "@docusaurus/BrowserOnly";
import type { WrapperProps } from "@docusaurus/types";
import TOC from "@theme-original/TOC";
import type TOCType from "@theme/TOC";
import VaultusaurusGraph from "@theme/VaultusaurusGraph";

type Props = WrapperProps<typeof TOCType>;

export default function TOCWrapper(props: Props): JSX.Element {
  return (
    <>
      <BrowserOnly>{() => <VaultusaurusGraph />}</BrowserOnly>
      <TOC {...props} />
    </>
  );
}
```

> [!IMPORTANT]
>
> `VaultusaurusGraph` must be wrapped in Docusaurus's [BrowserOnly](https://docusaurus.io/docs/docusaurus-core#browseronly) component



## ⚙️ Configurations

```json
{
  ignoredGraphTags: ["wip"],
  graphStyle: {
    graphBg: "#232136",
    defaultColor: "#e0def4",
  },
}
```

| Configuration       | Description                                         |
|---------------------|-----------------------------------------------------|
| `ignoredGraphTags`  | Tags to exclude from rendered graph                 |
| `graphStyle`        | Overriding the default colors of the rendered graph |
| `enableGlobalGraph` | Global graph button flag                            |

> There are additional custom properties included in this plugin, tailored to my personal use cases
