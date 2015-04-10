This page describes some edge cases that it's hard to test for automatically. These should be tested with major new browser versions, or when altering code that might affect these functions.

### Shader error highlighting

Check that each browser displays the shader highlight properly, both in the editor gutter and on non-selected menu tabs.

The error icon in the gutter should show a tooltip when you mouse over it.

### Scrolling

Do the containers scroll nicely in all browsers when you add:

1. many lines to a code editor
2. many lines to the config > inputs editor
3. many inputs in the control drawer


### Command comment reformatting

Enter command comments into the shader editor, e.g.

```
uniform float foo; //! slider 0 1
```

When you move your mouse off the comment, it should reformat into canonical form if it has no errors:

```
uniform float foo; //! slider: min 0, max 1
```