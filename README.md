# NHR File Manager

A modern, React-powered file manager for WordPress administrators. Browse and edit plugin, theme, and wp-content files with a sleek, fast interface.

## Features

- **React-Powered UI** – Modern, fast, and responsive interface built with React
- **File Tree Navigation** – Browse through your plugins, themes, and wp-content directories
- **Built-in Code Editor** – Edit files with tab support and syntax highlighting
- **Instant Search** – Quickly find files using the built-in search functionality
- **Real-time Save** – Save files with Ctrl+S (Cmd+S on Mac) keyboard shortcut
- **Security First** – Only administrators can access, with REST API nonce verification

## Installation

1. Upload the plugin to `/wp-content/plugins/nhrrob-file-manager/`
2. Run `composer install` to generate autoload files
3. Activate the plugin through the WordPress admin
4. Navigate to **Tools → File Manager**

## Development

```bash
# Install dependencies
composer install

# Build for production
composer build
```

## Contributing

Want to help? Pick an issue labelled [`help wanted`](https://github.com/nhrrob/nhrrob-file-manager/labels/help%20wanted): those are checked and ready. Other issues are still ideas, so ask on the issue before you start. New issues without `help wanted` get `needs-triage` on their own (`.github/workflows/triage.yml`). On the merge into `dev`, the issue a pull request closes gets `merged-to-dev` and stays open until the release (`.github/workflows/merged-to-dev.yml`). Pull requests go into `dev` and are reviewed with the [`review-pr` skill](https://github.com/nhrrob/.github/tree/main/plugins/nhrrob-wp/skills/review-pr) shared by the nhrrob plugins; a "no" is explained on the issue. Releases follow its [`plugin-release` skill](https://github.com/nhrrob/.github/tree/main/plugins/nhrrob-wp/skills/plugin-release).

## License

GPL-2.0-or-later
