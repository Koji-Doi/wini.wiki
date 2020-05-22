# Sentence structure

## Heading for part, chapter or section

A line with a sentence beginning with '!' is a "heading".  Texts starting with a single exclamation mark are  "main headings". The number of exclamation marks corresponds to numbers in  <h?> tag.

```
! Large heading
!! Medium heading
!!! Small heading
```

If a half-width alphanumeric character string is put after `#` immediately after the headline markup character `!`, the string becomes the class of the headline. Similarly, if a half-width alphanumeric character string is placed after `.`, the character string is the ID of the heading. No space should be put in anywhere. If you put in a space, everything after that will be treated as a heading title.

The class specification can coexist with the ID specification. In addition, only one ID can be specified per heading (if multiple IDs are attempted, only the last ID is valid), but multiple classes can be specified at the same time.

Whether or not such an explicit class is specified, the class name `wini` is always given in the heading.

For example,

```
!#articletitle#mx-auto Article Title
```

is translated as `<h1 class="wini articletitle mx-auto">Article Title</h1>`.

Also,

```
!#articletitle#mx-auto.id1.id2 Article Title
```

is translated as `<h1 class="wini articletitle mx-auto" id="id2">Article Title</h1>`.

## Itemized list

Lines with a sentence beginning with `#` are treated as a numbered list. Similarly, lines with `*` at the beginning of a sentence are treated as an unnumbered list. Lines beginning with `:` and lines beginning with `;` are paired together to form a "definition list". These correspond to  `<ol>... </ol>`, `<ul>... </ul>`, `<dl>... </dl>`, respectively.

Note that you can also express nested bullets by stacking the symbols.

```
# Numbered list item 1.
# Numbered list item 2.
## Nested Numbered List Items 2-1
## Nested Numbered List Items 2-2

* Un-numbered list item 1
* Unnumbered list item 2

; Definition list item 1
: definition list item 1 description
; Definition list item 2
: definition list item 2 description
```