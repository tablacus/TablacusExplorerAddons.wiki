# X-Finder

_(This is a stub page, more info will be added)_

X-Finder is an older file management software previously [created by Gaku](https://github.com/tablacus).

X-Finder add-on allows you to use the built-in commands of X-Finder.

[X-Finder's instructions](https://www.eonet.ne.jp/~gakana/xf.html) are in Japanese only.

## Usage

The X-Finder add-on exposes a lot of variables that can be used elsewhere throughout Tablacus in menus, paths and scripting



## Variables

| Variable | Description |
| - | - |
| `%X-Finder%` | Current folder where Tablacus Explorer is installed and running from (for portable use) |
| `%Focused%` | Currently focused item path |
| `%FocusedName%` | Currently focused item name (except extension) |
| `%Other%` | Other folder (for split pane) |
| `%SendTo%` | Send To menu items path |
| `%FileContents%` | File contents of currently focused item |
| `%Clipboard%` | Clipboard |
| `%Clipboard1%` | Clipboard (Except line breaks) |
| `%Attrib%` | Attributes of currently focused item |
| `%TabName%` | Current tab name |
| `%TabColor%` | Current tab color |
| `%DateTime:date time format% (%DateTime:yyyyMMddHHmmss%)` | Date time string of now |
| `%TimeStamp:date time format% (%TimeStamp:yyyyMMddHHmmss%)` | Date time currently focused item |
| `%inputdata%` | For external command "Input:" and "ChooseFolder:" |

## Commands

Commands available for buttons, menu entries and keyboard shortcuts

|Command|Description|
|-|-|
|`Change: Option name Status`|Change the state of options|
|`ChangeTab: Filter`|Go to the tab corresponding to the filter|
|`ChangeTab: Path`|Move to the tab specified by the path|
|`ChangeTab:@値`|Move to the specified tab|
|`ChooseFolder: Initial folder name filter`|Folder selection|
|`Close: Filter`|Close the tab corresponding to the filter|
|`Columns: column name, width ...`|Column settings|
|`Columns: Column number = width`|Column setting 2|
|`Confirm: "Title", "Message"`|Verification|
|`Copy: [Item]… / t [Destination] [Option]`|copy|
|`Delete: [Item]… [Option]`|Delete|
|`Drop: Drop mode, filter`|Filter and drop output destination|
|`Extract: "Compressed file" "Folder to extract"`|Decompressing compressed files|
|`Foreach: Command% Variable%`|Execute selection items one by one|
|`Include: Script type [/ t Timeout] [File name] [/ r Function name [Argument]…]`|Loading script|
|`Input: "Title", "Message 1", "Message 2", "Initial value"`|input|
|`Load: Configuration file path`|Load settings|
|`Move: [Item]… / t [Destination] [Option]`|mobile|
|`New Folder: New folder name`|Create folder|
|`NewFile: new file name`|File creation|
|`Numbering: "Pattern", Start value, Increment, String to replace, String after replacement`|Serialization (replacement)|
|`Preview: Menu [Size]`|Menu preview|
|`Save: Configuration file path`|Save settings|
|`Script: Script type [/ t timeout] [filename] [/ r function name [argument]…]`|Script execution|
|`Select: * Filter to select`|Filter of choice|
|`SendKeys: key names to send, ....`|Send key|
|`Set: option name = value to change`|Change options (environment variables)|
|`Sleep: Wait time`|Wait for processing|
|`Sort: [-] Column name to sort`|sort|
|`Split: Split ratio%`|Setting the split ratio|
|`Swap: Option name 1, Option name 2`|Swapping options (environment variables)|
|`Thumbnail: command`|Create / delete reduced cache|
|`Unlock: [pathname]`|Unmonitor folders and unplug plugins|