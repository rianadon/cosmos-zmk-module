# Cosmos Keyboards ZMK module

Starting with ZMK v0.4, I've split out board definitions for the Cosmos [Lemon microcontrollers](https://ryanis.cool/cosmos/lemon/) to their own module. You'lll need to include this module in your ZMK config if you're uploading code to oone of these microcontrollers. Putting the ZMK module in its own repository makes it easier for you to freely choose your ZMK version while ensuring Cosmos hardware is supported.

## Using the Module

Add it to your `config/deps.yml`.

```diff
  manifest:
    remotes:
+     - name: rianadon
+       url-base: https://github.com/rianadon
    projects:
+     - name: cosmos-zmk-module
+       remote: rianadon
+       revision: main
+       import: config/deps.yml
```
