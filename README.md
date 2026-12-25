<div align="center">
  <img src="assets/plugin-icons/atshift-user-profile-fields-icon-256.png" width="128" height="128" alt="atshift User Profile Fields">
  <h1>atshift User Profile Fields</h1>
  <p><strong>Turn the WordPress user profile screen into a clean, practical editing experience.</strong></p>
  <p>
    <a href="https://plugins.at-shift.net/en/user-profile-fields/">Official Website</a> ·
    <a href="https://plugins.at-shift.net/en/guide/">Setup Guide</a> ·
    <a href="https://plugins.at-shift.net/en/output/">Reference</a> ·
    <a href="https://plugins.at-shift.net/en/pro/">7-Day Pro Trial</a> ·
    <a href="https://wordpress.org/plugins/atshift-user-profile-fields/">WordPress.org</a> ·
    <a href="https://plugins.at-shift.net/user-profile-fields/">日本語</a>
  </p>
</div>

## Overview

atshift User Profile Fields lets WordPress administrators add the profile information their sites need and organize it together with the standard WordPress user fields.

Remove unnecessary settings, arrange fields in a natural order, and configure labels, descriptions, required input, field types, and layout for everyday user management. The result is a cleaner screen for adding and editing users without replacing WordPress's user system.

## Features

- Text, textarea, email, URL, phone, number, and image fields
- Checkboxes, radio buttons, and select menus
- Reordering and visibility controls for standard WordPress profile fields
- Groups, boxes, conditional sections, and accordions
- Required fields, field-specific validation, and descriptions
- Drag-and-drop ordering for fields and field sets
- Support for both Add New User and Edit User screens
- JSON export and import for reusable field sets
- Bundled interface translations and WordPress profile presets for 15 locales

## Requirements

- WordPress 6.0 or later
- PHP 7.4 or later

## Installation

1. Install the plugin from [WordPress.org](https://wordpress.org/plugins/atshift-user-profile-fields/)
2. In WordPress, open **Plugins > Add Plugin > Upload Plugin** and upload the ZIP.
3. Activate the plugin.
4. Open **atshift User Profile Fields > Field Management** in the WordPress admin menu.

See the [setup guide](https://plugins.at-shift.net/en/guide/) for the complete workflow.

## Getting Started

The Field Management screen offers three ways to begin:

1. Build a field set from scratch.
2. Start with a bundled WordPress profile preset.
3. Import a field set exported from another site.

After saving the field set, open **Users > All Users** or **Users > Add User** and confirm that labels, descriptions, inputs, required indicators, and ordering appear as intended.

## Screenshots

![Field Management screen with draggable grouped profile fields.](screenshots/field-manage_en-US.png)

![New field editor showing custom, group, and default WordPress field types.](screenshots/new-fields_en-US.png)

![Add User screen rendered from a saved field set.](screenshots/add-user_en-US.png)

![Display Settings screen for hiding unused default WordPress profile items.](screenshots/display_settings.png)

## Retrieving Saved Values

Values added by the plugin can be retrieved with the provided helper or the standard WordPress user meta API.

```php
$value = atshift_upf_get_user_field( 'company', $user_id );
```

Most admin-only workflows do not require any custom output code. When displaying user information in a directory, public profile, or another frontend view, see the [display and output reference](https://plugins.at-shift.net/en/output/).

## Pro Add-on

The optional Pro add-on extends the field sets created with the free plugin. It is installed alongside this free base plugin and is not included in this repository.

**MCP integration requires the Pro add-on (version 1.4.0 or later).** With WordPress 6.9 or later, the official MCP Adapter, and a compatible AI client, you can search and count users using selected custom fields created with the free plugin. AI can also propose profile and classification changes for administrator approval. MCP access is off by default and is available during the 7-day Pro trial.

Pro adds user classifications, visibility and editing permissions, public profiles, user directories, and CSV workflows.

- [Pro add-on features](https://plugins.at-shift.net/en/pro/)
- [Pro add-on pricing](https://plugins.at-shift.net/en/price/)
- [Pro shortcode reference](https://plugins.at-shift.net/en/shortcodes/)

## Documentation

| Topic | English | 日本語 |
| --- | --- | --- |
| Official website | [plugins.at-shift.net/en/user-profile-fields](https://plugins.at-shift.net/en/user-profile-fields/) | [plugins.at-shift.net/user-profile-fields](https://plugins.at-shift.net/user-profile-fields/) |
| Adding and arranging fields | [Setup guide](https://plugins.at-shift.net/en/guide/) | [導入ガイド](https://plugins.at-shift.net/guide/) |
| Retrieving and displaying values | [Display and output](https://plugins.at-shift.net/en/output/) | [表示・出力](https://plugins.at-shift.net/output/) |
| Pro Add-on | [Try for 7 days or purchase](https://plugins.at-shift.net/en/pro/) | [7日間試す・購入](https://plugins.at-shift.net/pro/) |
| Pro shortcodes | [Shortcode reference](https://plugins.at-shift.net/en/shortcodes/) | [リファレンス](https://plugins.at-shift.net/shortcodes/) |

## Related Projects

- [atshift Freeform Login](https://wordpress.org/plugins/atshift-freeform-login/) designs the WordPress login screen and provides a matching login form shortcode for site pages.
- [at-shift Fields](https://wordpress.org/plugins/atshift-fields-maintenance-for-custom-field-suite/) brings a similar field-building experience to posts and custom post types.
- [atshift Feed Builder](https://wordpress.org/plugins/atshift-feed-builder/) creates purpose-specific RSS 2.0 and JSON Feed 1.1 feeds from structured WordPress content, including atshift User Profile Fields values.

## Reporting Issues

Please use [GitHub Issues](https://github.com/at-shift/atshift-user-profile-fields/issues) and include reproduction steps together with your WordPress, PHP, and plugin versions.

## License

[GPL-2.0-or-later](LICENSE)
