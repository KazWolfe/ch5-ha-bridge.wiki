# Project Troubleshooting

### The frame isn't loading due to an `ERR_BLOCKED_BY_RESPONSE` error

Ensure that you have the following set in your Home Assistant `configuration.json`:

```yml
http:
  use_x_frame_options: false
```

Note that disabling this may open you up to [security vulnerabilities](https://github.com/home-assistant/core/security/advisories/GHSA-935v-rmg9-44mw). Please be aware of what this setting does!

### I can log in, but HA never loads!

Ensure that you've compiled the [polyfill](../blob/main/homeassistant/polyfill_localstorage.ts) and added it to your `extra_module_url` list:

```yml
frontend:
  extra_module_url:
    - /local/crestron/polyfill_localstorage.js
```

Also ensure that you've set your Dashboard URL to `coldboot.html` (hosted somewhere in `http://YOUR_HOMEASSISTANT_INSTANCE/local`) to ensure the polyfill loads before HA.

