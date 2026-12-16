---
description: Create a new Electron app with Webpack
---

# Webpack

{% hint style="warning" %}
This page has moved to [`docs/templates/webpack-template.mdx`](https://github.com/electron/forge/blob/main/docs/templates/webpack-template.mdx) in the electron/forge repo, published at [forge.electronjs.org](https://forge.electronjs.org/templates/webpack-template/).
{% endhint %}

To get you up and running as fast as possible with the [webpack](https://webpack.js.org) bundler, we provide a template that makes use of the [`@electron-forge/plugin-webpack` module](../config/plugins/webpack.md), plus some preset webpack configuration options.  This is by far the quickest way to getting a working webpack setup with Electron.

```bash
npx create-electron-app@latest my-new-app --template=webpack
```

Once you've initialized the template, you'll need to run `npm start` in the generated directory. See the [Webpack Plugin](../config/plugins/webpack.md) documentation for Electron Forge-specific configuration options.
