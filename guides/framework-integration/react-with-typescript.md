---
description: How to create an Electron app with React, TypeScript, and Electron Forge
---

# React with TypeScript

{% hint style="warning" %}
This page has moved to [`docs/guides/framework-integration/react-with-typescript.mdx`](https://github.com/electron/forge/blob/main/docs/guides/framework-integration/react-with-typescript.mdx) in the electron/forge repo, published at [forge.electronjs.org](https://forge.electronjs.org/guides/framework-integration/react-with-typescript/).
{% endhint %}

Adding React support to the TypeScript + Webpack template is fairly straightforward and doesn't require a complicated boilerplate to get started.

{% hint style="info" %}
The following guide has been tested with React 18, TypeScript 4.3, and Webpack 5.
{% endhint %}

### Create the app and setup the TypeScript config

Create the app with the [TypeScript + Webpack template](../../templates/typescript-+-webpack-template.md), then edit the newly created `tsconfig.json` to add the key-value entry [`"jsx": "react-jsx"`](https://www.typescriptlang.org/tsconfig#jsx) to the `"compilerOptions"` section.

### Add the React dependencies

Add the basic React packages to your `dependencies` and the corresponding types to your `devDependencies`:

```bash
npm install --save react react-dom
npm install --save-dev @types/react @types/react-dom
```

### Integrate React code

You should now be able to start writing and using React components in your Electron app. The following is a very minimal example of how to start to add React code:

{% tabs %}
{% tab title="src/app.tsx" %}
```tsx
import React from 'react';
import { createRoot } from 'react-dom/client';

const root = createRoot(document.body);
root.render(<h2>Hello from React!</h2>);
```
{% endtab %}

{% tab title="src/renderer.ts" %}
```typescript
// Add this to the end of the existing file
import './app';
```
{% endtab %}
{% endtabs %}

For more about React, see [their documentation](https://react.dev/learn/add-react-to-an-existing-project).
