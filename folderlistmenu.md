# Folder list menu

## Function
Show a menu of folders listed in a text file

## Settings

When installing folder list menu "Folder list menu" is added to type.

![Settings](https://github.com/tablacus/TablacusExplorerAddons/wiki/images/folderlistmenu/1.png)

Specify a text file in which the folder list is stored as an option.

### Basic

menu.cfu
```
C:\Program Files
C:\Windows
C:\Windows\System32
```
![Display name](https://github.com/tablacus/TablacusExplorerAddons/wiki/images/folderlistmenu/2.png)

### Display name

menu.cfu
```
C:\Program Files
#EXTINF:-,Windows folder
C:\Windows
System folder	C:\Windows\System32
```

![Basic](https://github.com/tablacus/TablacusExplorerAddons/wiki/images/folderlistmenu/3.png)

### Hierarchical menu

menu.cfu
```
C:\Program Files
C:\Program Files
#EXTINF:-,Windows/Windows folder
C:\Windows
Windows/System folder	C:\Windows\System32
```
![Hierarchical menu](https://github.com/tablacus/TablacusExplorerAddons/wiki/images/folderlistmenu/4.png)

### Splitter

menu.cfu
```
C:\Program Files
-
#EXTINF:-,Windows/Windows folder
C:\Windows
Windows/System folder	C:\Windows\System32
```

### Icon

menu.cfu
```
#EXTIMG:C:\bin\te\menu\xf.png,16
C:\Program Files
#EXTIMG:...
C:\
#EXTIMG:*.png
C:\
#EXTIMG:icon:general,3
C:\
#EXTIMG:icon:shell32.dll,31
C:\
#EXTIMG:font:Segoe UI Emoji,0x1f383
C:\
#EXTIMG:bitmap:ieframe.dll,697,24,0,16
C:\
```

### Execute

menu.cfu
```
`calc.exe`
```

### JavaScript

menu.cfu

```
JavaScript javascript:alert(1);
```

```
#EXTINF:-,JavaScript2
javascript:alert("OK");
```
