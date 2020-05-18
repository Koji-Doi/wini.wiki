# Sentence structure

## Main heading, middle heading, sub-heading or part, chapter, section

A line with a sentence beginning with '!' is a "heading".  Texts starting with a single exclamation mark are  "main headings". The number of exclamation marks corresponds to numbers in  <h?> tag.

```
! big headline
!! middle heading
!!! Subheading.
```

## Itemized list

Lines with a sentence beginning with `#` are treated as a numbered list. Similarly, lines with `*` at the beginning of a sentence are treated as an unnumbered list. Lines beginning with `:` and lines beginning with `;` are paired together to form a "definition list". These correspond to  `<ol>... </ol>`, `<ul>... </ul>`, `<dl>... </dl>`, respectively.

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