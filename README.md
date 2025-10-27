# Setting up Prettier in a Node.js Project

This guide explains how to set up Prettier in a basic Node.js project and configure it to format your code on save in Visual Studio Code.

## 1. Install Prettier

First, install Prettier as a development dependency in your project.

```bash
npm install --save-dev prettier
```

## 2. Create a Prettier Configuration File

Create a `.prettierrc.json` file in the root of your project to specify your formatting preferences. This file tells the Prettier extension how to format your code.

Create a file named `.prettierrc.json` with the following content:

```json
{
  "experimentalTernaries": false,
  "printWidth": 130,
  "tabWidth": 2,
  "useTabs": false,
  "semi": true,
  "singleQuote": true,
  "quoteProps": "as-needed",
  "jsxSingleQuote": false,
  "trailingComma": "es5",
  "bracketSpacing": true,
  "bracketSameLine": false,
  "arrowParens": "always"
}
```

## 3. Create a Prettier Ignore File

Create a `.prettierignore` file in the root of your project to specify files and directories that Prettier should not format. This is useful for ignoring things like build output, dependency directories, and lock files.

Create a file named `.prettierignore` with the following content:

```
# Ignore artifacts:
build
coverage

# Ignore dependencies:
node_modules

# Ignore lock files:
package-lock.json
yarn.lock
pnpm-lock.yaml
```

## 4. Configure VS Code to Format on Save

To have VS Code automatically format your files every time you save, you'll need to do two things:

### a. Install the Prettier - Code Formatter Extension

If you don't already have it, install the official Prettier extension from the Visual Studio Code Marketplace.

-   [Prettier - Code Formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

### b. Enable Format on Save

You can enable format on save in VS Code through the settings UI:

1.  Open VS Code settings by pressing `Cmd + ,` (or `Ctrl + ,` on Windows).
2.  In the search bar, type "Format On Save" and make sure the checkbox is checked.
3.  Next, search for "Default Formatter" and select "Prettier - Code Formatter" from the dropdown list.

This will ensure that Prettier formats your files automatically each time you save.

Alternatively, you can configure this in your `settings.json` file by adding the following lines:

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true
}
```

Now, whenever you save a file, Prettier will automatically format it according to the rules in your `.prettierrc.json` file.
