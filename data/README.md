# Theme inputs

- tokyonight-palette.json: semantic source for GUI, Shiki and TUI.
  Base colours come from the Tokyo Night palette:
  https://github.com/tokyo-night/tokyo-night-vscode-theme. UI surface and secondary
  label ramps are derived in sRGB, explicitly stored so generation is offline.
  Dark surface0/1/2 mix the documented terminal black towards the background;
  mantle/base use 10%/20% terminal black; crust is the exact Night/Storm background.
  Light surfaces mix the foreground towards the documented Light background.
  Synonyms (mauve, peach, etc.) are adapter slots, not Catppuccin palette values.
- dsw-tokens.json: parsed with scripts/parse-dsh-tokens.cjs from DSH
  **0.2.2-rc.5**'s `packages/client/ui-theme/src/styles/design-platform.css`
  (228 tokens per scheme). Taken from the installed Desktop build
  (`resources/app.asar/dsh/node_modules/@deepseek-ai/dsh-client-ui-theme/src/styles/design-platform.css`);
  the release tag is recorded, the commit SHA was not — do not claim one until
  it is read from the upstream repository. The 0.2.1-rc.2 snapshot this replaced
  (pin `639ed015397290b3745d163aafe02ffee4aa3f84`, 190 tokens per scheme) lacked
  the whole `--dsw-alias-hovercard-*` family, `--dsw-alias-toast-action`,
  `--dsw-alias-tooltip-label`, `--dsw-alias-card-*`, `--dsw-alias-chart-*`,
  `--dsw-alias-illustration-*`, `--dsw-alias-json-tree-*`,
  `--dsw-alias-state-done-primary`, `--dsw-alias-trajectory-accent` and
  `--dsw-alias-border-selected`, which is why those surfaces fell back to stock
  colours. Platform-specific overrides are not included.

Run pnpm gen:all. Palette generation has no external cache/network dependency.
