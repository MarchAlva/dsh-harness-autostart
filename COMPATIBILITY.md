# Compatibility

This is a fork of [lolitakawayi/dsh-harness-autostart](https://github.com/lolitakawayi/dsh-harness-autostart)
under the upstream MIT License. See `README.md` for attribution.

## 1.0.3

Simplified the three DSH peer ranges to `>=0.2.0-rc.1 <0.5.0-0`. This keeps the same effective
coverage as 1.0.2 (DSH 0.2.x / 0.3.x / 0.4.x, including prereleases) while excluding 0.5.0
prereleases. No functional changes.

## 1.0.2

Widened the three DSH peer ranges again to include the `0.4.0` line:

```
>=0.2.0-rc.1 <0.2.1-0 || >=0.2.1-rc.1 <0.2.2-0 || >=0.2.2-rc.1 <0.3.0-0 || >=0.3.0-rc.1 <0.4.0-0 || >=0.4.0-alpha.1 <0.5.0-0
```

This fixes the incompatibility warning on DSH `0.4.0-rc.1`. The plugin's host/client API usage
is unchanged; the host half imports, applies, registers `dsh_autostart`, and serves the settings
route on `0.4.0-rc.1`.

## 1.0.1

Widened the three DSH peer ranges to include the `0.3.0` line:

```
>=0.2.0-rc.1 <0.2.1-0 || >=0.2.1-rc.1 <0.2.2-0 || >=0.2.2-rc.1 <0.3.0-0 || >=0.3.0-rc.1 <0.4.0-0
```

This fixes the “incompatible with dsh 0.3.0-rc.1/…/0.3.0-rc.4” warning from app-boot's
`evaluatePluginCompatibility`. The plugin's host/client API usage is unchanged and was verified
against DSH 0.3.0-rc.4: the host half imports and applies cleanly, registers `dsh_autostart`,
serves the settings route, and the enable/disable lifecycle works.

Older 0.2.x ranges are kept so the plugin remains installable on earlier DSH releases.
