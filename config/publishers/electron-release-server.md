# Electron Release Server

{% hint style="warning" %}
This page has moved to [`docs/config/publishers/electron-release-server.mdx`](https://github.com/electron/forge/blob/main/docs/config/publishers/electron-release-server.mdx) in the electron/forge repo, published at [forge.electronjs.org](https://forge.electronjs.org/config/publishers/electron-release-server/).
{% endhint %}

The Electron Release Server target publishes all your artifacts to a hosted instance of [Electron Release Server](https://github.com/ArekSredzki/electron-release-server).

Please note that Electron Release Server is a community powered project and is not associated with Electron Forge or the Electron project directly.

## Installation

```bash
npm install --save-dev @electron-forge/publisher-electron-release-server
```

## Usage

To use `@electron-forge/publisher-electron-release-server`, add it to the `publishers` array in your [Forge configuration](../configuration.md):

{% code title="forge.config.js" %}
```javascript
module.exports = {
  // ...
  publishers: [
    {
      name: '@electron-forge/publisher-electron-release-server',
      config: {
        baseUrl: 'https://update.server.com',
        username: 'admin',
        password: process.env.PASSWORD // string
      }
    }
  ]
};
```
{% endcode %}

Configuration options are documented in [`PublisherERSConfig`](https://js.electronforge.io/interfaces/\_electron\_forge\_publisher\_electron\_release\_server.PublisherERSConfig.html).
