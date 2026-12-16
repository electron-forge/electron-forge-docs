---
description: >-
  Check for misconfigurations and security anti-patterns with the
  Electronegativity tool.
---

# Electronegativity Plugin

{% hint style="warning" %}
These docs have moved to [forge.electronjs.org](https://forge.electronjs.org/config/plugins/electronegativity/). This site is no longer updated.
{% endhint %}

The Electronegativity plugin integrates Doyensec's [Electronegativity tool](https://github.com/doyensec/electronegativity#electronegativity) into the Electron Forge workflow. After packaging your Electron app, it identifies any known misconfigurations and security anti-patterns.

## Installation

```shell
npm install --save-dev @electron-forge/plugin-electronegativity
```

## Usage

Add this plugin to the [`plugins`](../configuration.md#plugins) array in your Forge configuration. All [programmatic options for Electronegativity](https://github.com/doyensec/electronegativity#programmatically), except for `input` and `electronVersion`.

### Example

{% code title="forge.config.js" %}
```javascript
module.exports = {
  // ...
  plugins: [
    {
      name: '@electron-forge/plugin-electronegativity',
      config: {
        isSarif: true
      }
    }
  ]
  // ...
};
```
{% endcode %}
