# Folder settings

## Function
Apply a specific view to a specific folder based on folder name pattern
Memorize listview settings and automatically restores them. A very powerful help for daily work.

By default, TE adheres to the current tab view when you navigate. This add-on lets TE adhere to the rules you specified, regardless of the currently used view.

Windows Explorer can save this settings too, but with this addon feel free to manually fine tune, [filter with wildcards](https://github.com/tablacus/TablacusExplorer/wiki/Filters-and-Queries) (e.g. C:\Windows*) and add many more presets (e.g. Tiles view with picture dimensions for your picture folders, audio details for your music folders ...)

## Usage

1. Design things like column selection, width of columns, view mode, column order, sort order, zoom level (Ctrl+MouseWheel)etc. ...
2. Open the _Options_ dialog and navigate to of add-on _Folder Settings_ select _Use current folder view_
3. Accept with _Ok_ button
4. You get the current full path as filter in list (left and top right) and all saved settings in listbox (middle right)
5. You can optionally change the full path in the _Filter_ field into a generic filter with wildcards to make it match several folders of the same type, rather that just the current one.
5. Don't forget to accept with _Ok_ button on bottom.

### Recommended procedures

1. First set up a view for general file folders (use `*` as [filter](https://github.com/tablacus/TablacusExplorer/wiki/Filters-and-Queries)).
2. Then set up the views for common exceptions.
3. Lastly setup specific views for particular cases

### Notes

* Separate multiple filter rules per entry with a semicolon `;` like `*Photos*;Images\*;D:\Pictures;Graphics\Media*`
* To include only subfolders use `E:\Folder\*`
* To exclude subfolders use `E:\Folder`
* To include folder and subfolders use `E:\Folder;E:\Folder\*`
* In case of multiple conflicting entries, if a folder matches multiple filters the last matching one in list order takes precedence. Filters are analyzed from top, last matching entry overrides all previous ones.

## Config file
`foldersettings.xml`

## Quickly access settings.

If you find yourself frequently setting up folder view settings, and need a convenient way to quickly access this addon settings you can set up a new menu entry or toolbar button to access them by adding a new entry to the desired menu or toolbar, setting it to _JScript_ and under options entering `AddonOptions("foldersettings")`

## Similar Add-ons
* [Remember folder view settings](https://github.com/tablacus/TablacusExplorerAddons/wiki/remember)
* [Take over folder view settings](https://github.com/tablacus/TablacusExplorerAddons/wiki/takeoverfoldersettings)
***

# Japanese
## フォルダ設定
 任意のフォルダを常に同じ表示になるように設定する。
 (メニュー＞ツール＞このフォルダーのカスタマイズの使用には、このアドオンが必要)
 
:link:[フォルダ設定の使い方](http://tablacus.hatenablog.com/entry/2015/01/29/210111)  
:link:[カラムの保存方法の選択](http://tablacus.hatenablog.com/entry/2015/02/05/225055)
