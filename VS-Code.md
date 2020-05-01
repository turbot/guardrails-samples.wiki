## Configuring VS Code
### Margins
It is recommended to set visual margins when working with the TDK to keep you comments within 120 characters.

The following guide will explain how you can do this using VS Code.

1. Select the menu item `File > Preferences > Settings`.
2. In the `Search settings` edit box, paste in `editor.ruler` and hit <ENTER>.
3. Under `Editor:Rulers`, select link `Edit in settings.json`.
4. The editor will open and add `120` between the square brackets in the `settings.json` file.

Content to be added to `settings.json`: 
```JSON
  "editor.rulers": [
    120
  ]
```
