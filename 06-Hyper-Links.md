# Hyper links
Hyperlinks to other texts are probably the most fundamental feature of "hypertext" HTML.

I've made it possible for WINI to write this in a very simple format.

## Basic syntax

```
[http://example.com]
```

You can create a link just by wrapping the URL in square brackets like this. In this simplest form, the URL itself is the link text. You probably want to use a little more nifty link text. This can be accomplished in the following way.

```
[http://example.com flyby title]
```

In this way, if you add a posteriori text after a URL with a space between it, the posterior text is used as the link text.

Intra-document links are also possible, of course. Set the ID for the place you want to fly to, and write as follows.

## Options

In the WINI hyperlink specification, you can specify the target of the link by appending "option string" after `|` immediately after the URL.

* `@@` -- which translates to `target="_blank"`. When you click-tap a link generated with this option, a new window will be generated and the link will be displayed in the new window.
* `@windowName` -- translates to `target="WindowName"`. When the generated link is clicked or tapped, the linked content is displayed on the window with the name specified as WindowName. If the named window is existing, the content in the window will be erased and overwritten with the newly specified content. If there is no window with the name, a new window is created.

WindowName can be any string consisting of alphanumeric characters or `_`. 
