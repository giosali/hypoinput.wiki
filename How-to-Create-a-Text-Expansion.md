When you launch and run **Hypoinput** for the very first time, a file called `TextExpansions.json` will be created in your *%APPDATA%* directory. It will also be created on every launch *if* the file doesn't already exist.

> ℹ️ The specific path to the file is: `C:\Users\<username>\AppData\Roaming\Hypoinput\TextExpansions.json`

## GUI

The easiest way to add a text expansion is by using the GUI editor which is available by running a PowerShell script. In order to run this script:

1. Right-click on the application icon in the system tray to open the context menu
2. Click on `Add text expansion`

> ℹ️ This PowerShell script requires PowerShell 5.1 or higher

## Text Editor

If you'd rather manually edit the `TextExpansions.json` file or if the PowerShell script doesn't work, you can open the file by:

1. right-clicking on the application icon in the system tray to open the context menu
2. clicking on `Open file`

Clicking on `Open file` will open `TextExpansions.json` in your default text editor.

It's *crucial* that the layout of your text expansions file resembles something like the following:

```json
[
    {
        "trigger": ":hi",
        "replacement": "Hello, world!"
    },
    {
        "trigger": "$newline",
        "replacement": "First line\nSecond line\nThird line"
    },
    {
        "trigger": "&cursor",
        "replacement": "youtube-dl \"{{__CURSOR__}}\""
    }
]
```

- You ***MUST*** make sure that your text expansions are surrounded by an array `[]`
- You ***MUST*** use the words `trigger` and `replacement`
    - They are **case-sensitive**

Keep in mind that `trigger` refers to the text that you need to type to activate the text expansion and `replacement` refers to the text that will be sent out and appear.

The application will automatically update the text expansions when it detects that changes have been made to `TextExpansions.json`.