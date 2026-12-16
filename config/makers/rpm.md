---
description: >-
  Create an RPM package for RedHat-based Linux distributions for your Electron
  app, using Electron Forge.
---

# RPM

{% hint style="warning" %}
This page has moved to [`docs/config/makers/rpm.mdx`](https://github.com/electron/forge/blob/main/docs/config/makers/rpm.mdx) in the electron/forge repo, published at [forge.electronjs.org](https://forge.electronjs.org/config/makers/rpm/).
{% endhint %}

The RPM target builds `.rpm` files, which is the standard package format for Red Hat-based Linux distributions such as [Fedora](https://fedoraproject.org/) and [Red Hat Enterprise Linux](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux) (RHEL).

## Requirements

You can only build the RPM target on Linux machines with the `rpm` or `rpm-build` packages installed.

On Fedora you can do something like this:

```shell
sudo dnf install rpm-build
```

While on Debian or Ubuntu you'll need to do this:

```shell
sudo apt-get install rpm
```

## Installation

```shell
npm install --save-dev @electron-forge/maker-rpm
```

## Usage

To use `@electron-forge/maker-rpm`, add it to the `makers` array in your [Forge configuration](../configuration.md):

{% code title="forge.config.js" %}
```javascript
module.exports = {
  makers: [
    {
      name: '@electron-forge/maker-rpm',
      config: {
        options: {
          homepage: 'http://example.com'
        }
      }
    }
  ]
};
```
{% endcode %}

Configuration options are documented in [`MakerRpmConfig`](https://js.electronforge.io/interfaces/\_electron\_forge\_maker\_rpm.MakerRpmConfig.html).

## Debugging

For advanced debug logging for this maker, add the `DEBUG=electron-installer-redhat*` environment variable.
