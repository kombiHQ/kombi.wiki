Kombi comes with a built-in script editor, which can be particularly helpful in applications that either lack an integrated script editor or have a very limited one.

Use `<ctrl>` + `<enter>` to run the code. In case there is a selection in place only the selected code will be performed.

Hit the python button to add a script-editor tab to the main interface. These tabs and their contents remain consistent across sessions:

<img src="https://github.com/kombiHQ/kombi/blob/master/data/doc/kombi-script-editor-button.png?v=1"/>
<br/><br/>

You can adjust the panel size as needed. The color scheme is inspired by [VIM preferences](https://github.com/paulondc/prefs/blob/master/vimNotes.md):

<img src="https://github.com/kombiHQ/kombi/blob/master/data/doc/kombi-script-editor.png?v=2"/>


The script editor can interact with the main window through the `mainWindow()`, which is automatically defined for the script editor session for convenience. For instance:
```python
print(mainWindow().elementListWidget().elements())
print(mainWindow().elementListWidget().selectedElements())
```