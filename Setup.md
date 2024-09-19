## Install `vaultusaurus`
```bash
npm i vaultusaurus
```

## Updating `docusaurus.config.ts` or `docusaurus.config.js`

Import necessary modules
```typescript
import {
  docusaurusPluginVaultusaurus,
  docusaurusThemeVaultusaurus,
  remarkVaultusaurus,
} from "vaultusaurus";
```

Add `remarkVaultusaurus` to `beforeDefaultRemarkPlugins`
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

Add `docusaurusThemeVaultusaurus` to `themes` and `docusaurusPluginVaultusaurus` to `plugins`
```typescript
const config: Config = {
  ...
  plugins: [
    ...
    docusaurusPluginVaultusaurus,
  ]
  themes: [docusaurusThemeVaultusaurus],
  ...
}
```

> You can refer to a working example at https://github.com/chanjunren/chanjunren.github.io/blob/master/www/docusaurus.config.ts

## Rendering Local Graph

> [!IMPORTANT]
> 
> You can render this whereever you like, for me, I [swizzled](https://docusaurus.io/docs/swizzling) docusaurus's TOC component and added the graph there

```typescript
import type { Props } from "@theme/TOC";
import TOCItems from "@theme/TOCItems";
import clsx from "clsx";

import useDocusaurusContext from "@docusaurus/useDocusaurusContext";
import { LocalGraph } from "@site/vaultusaurus/src/theme/components";
import styles from "./styles.module.css";

// Using a custom className
// This prevents TOCInline/TOCCollapsible getting highlighted by mistake
const LINK_CLASS_NAME = "table-of-contents__link toc-highlight";
const LINK_ACTIVE_CLASS_NAME = "table-of-contents__link--active";

export default function TOC({ className, ...props }: Props): JSX.Element {
  useDocusaurusContext;
  return (
    <div className={clsx(styles.tableOfContents, "thin-scrollbar", className)}>
      <LocalGraph />
      <TOCItems
        {...props}
        linkClassName={LINK_CLASS_NAME}
        linkActiveClassName={LINK_ACTIVE_CLASS_NAME}
      />
    </div>
  );
}
```