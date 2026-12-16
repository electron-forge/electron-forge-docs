---
description: Configure Code Signing with Electron Forge
---

# Code Signing

{% hint style="warning" %}
This page has moved to [`docs/guides/code-signing/index.mdx`](https://github.com/electron/forge/blob/main/docs/guides/code-signing/index.mdx) in the electron/forge repo, published at [forge.electronjs.org](https://forge.electronjs.org/guides/code-signing/).
{% endhint %}

Code signing is a security technology that you use to certify that an app was created by you. If you are building an Electron app that you intend to package and distribute, it should be code signed so it does not trigger any operating system security checks. This step is _highly recommended_ if you want to distribute your app publicly as code signing is an important security concept on both macOS and Windows.

This guide is split into two separate pages because there is a separate process for each platform:

{% content-ref url="code-signing-macos.md" %}
[code-signing-macos.md](code-signing-macos.md)
{% endcontent-ref %}

{% content-ref url="code-signing-windows.md" %}
[code-signing-windows.md](code-signing-windows.md)
{% endcontent-ref %}
