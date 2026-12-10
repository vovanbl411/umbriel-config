# Umbriel configuration instructions

- Git is the source of truth for persistent configuration; edit the chezmoi
  source, not the live files. Keep changes minimal and preserve unrelated
  settings, comments, relative paths and meaningful permissions.
- Check settings and actions against the exact supported Umbriel release
  (currently 1.0.0). Run `umbriel config validate --json -c <config.toml>` on the
  source and review a native chezmoi diff before deployment.
- Keep the Russian and English READMEs technically equivalent.
- Preserve the optional includes. Do not track, overwrite or delete Noctalia's
  generated theme, excluded local effects or other runtime files.
- Work as a regular user; never use root or elevation. The owner controls
  deployment, commits, signing, pushes and publication.
