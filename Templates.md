# Templates

With MarginNote Companion, you can import three types of data from MarginNote: selection in document, existing notes, and note hierarchy tree (with TOC mode enabled in obsidian-bridge), each of which has a bunch of syntax available, allowing you to customize imported Markdown text with templates.

## Setting up Templates

You can find settings for each type of data in `Templates` section of the setting tab.

![template setting](assets/template-settings-1.png)

In each section, there is a `default` template, which is used when no template is specified, like pasting or using general `insert data` command.

You can add template with `Add New Template` button, change template name in `Template Name` box, or remove template (except default one) with `Remove Template` button.

To check how the data will be rendered, you can use `Preview with input` to render the cached data with the corresponding template in a popup window, meaning you can select a note inside MarginNote, then using this button to see what Markdown text the template will produce.

You can click on the entry of template to check detailed settings for each template. In all types of templates, there are two general setting available:

![template general settings](assets/template-settings-2.png)

You can find explanations for other specific settings in [Syntax Manual](./Template-Syntax).

## Use Templates

You can use the following ways to insert data with the specific template:

1. Context menu in editor (only available on desktop, shown when data is available): ![context-menu-templates](assets/template-settings-3.png)
2. Command palette: ![command-templates](assets/template-settings-4.png)
3. Hotkeys: check [obsidian help](https://help.obsidian.md/Customization/Custom+hotkeys) for setup guide
