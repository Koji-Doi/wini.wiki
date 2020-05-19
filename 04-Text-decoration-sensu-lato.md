# Superscript and subscript characters

If you put two underscores followed by braces, such as `__{abc}`, that text is treated as a subscript. If braces are omitted, only the character immediately after `__` becomes a subscript.

Also, if you put text in two hats followed by braces, such as `^^{abc}`, that text is treated as a superscript. If braces are omitted, only the character immediately after `^^` becomes a superscript.

```
The chemical formula for water is H__2O.

The area of a square of 10 cm per side is 100 cm^^^2.

Uranium 235 (^^{235}U) is one of the isotopes of uranium.
```

The features mentioned in this section are supported in ver. 0 rel. 20200102 or later.

# Character highlighting/modification

Character modification is done by macros in principle. For example, if you write `{{b|the string you want to emphasize}}`, the "string you want to emphasize" will be bold.