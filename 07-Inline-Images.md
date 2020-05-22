You can set inline images in a format similar to hyperlinks. In this simplest form, you can simply enclose the image URL in `[]` and place a `!` immediately after the left angle bracket.

```
[!image.png]
```

You should also set the text, which will be displayed when the image fails to be loaded. As with hypertext, you can put a space after the URL to put the text. This text is used for alt option of the img tag.

```
[!image.png image description]]
```

Inline images are assigned an ID in the form of imageN in the order they appear. where N is an integer value greater than or equal to 1.

When 2 "!"s are placed, like `[!!image.png]`, a figure tag will be added and an img tag will be placed in it.  In this case, you can place a caption text after URL with a space between it.

```
[!!image.png image description]]
```

The caption will be placed in the figure tag instead of the alt option of the img tag. Readers can find them directly below the image in question.
