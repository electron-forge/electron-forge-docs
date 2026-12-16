# Bitbucket

{% hint style="warning" %}
This page has moved to [`docs/config/publishers/bitbucket.mdx`](https://github.com/electron/forge/blob/main/docs/config/publishers/bitbucket.mdx) in the electron/forge repo, published at [forge.electronjs.org](https://forge.electronjs.org/config/publishers/bitbucket/).
{% endhint %}

The Bitbucket publish target allows you to publish your artifacts directly to Bitbucket where users will be able to download them.

{% hint style="warning" %}
This publish target is for [Bitbucket Cloud](https://bitbucket.org) only and will not work with self hosted Bitbucket Server instances.
{% endhint %}

## Installation

```bash
npm install --save-dev @electron-forge/publisher-bitbucket
```

## Usage

To use `@electron-forge/publisher-bitbucket`, add it to the `publishers` array in your [Forge configuration](../configuration.md):

{% code title="forge.config.js" %}
```javascript
module.exports = {
  // ...
  publishers: [
    {
      name: '@electron-forge/publisher-bitbucket',
      config: {
        repository: {
          owner: 'myusername',
          name: 'myreponame'
        },
        auth: {
          username: process.env.BITBUCKET_USERNAME, // string
          appPassword: process.env.BITBUCKET_APP_PASSWORD // string
        }
      }
    }
  ]
};
```
{% endcode %}

Full configuration options are documented in [`PublisherBitbucketConfig`](https://js.electronforge.io/interfaces/\_electron\_forge\_publisher\_bitbucket.PublisherBitbucketConfig.html).

{% hint style="info" %}
Your artifacts can be found under the `Downloads` tab of your Bitbucket repository.
{% endhint %}
