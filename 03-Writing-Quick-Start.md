# Let's start writing - plain text and paragraphs

It is finally time to start the composition.

Launch the editor and write a sentence about whatever it is. In principle, just write ordinary, ordinary sentences as usual. For ease of use and convenience of editing, use line breaks as appropriate. You don't have to think about the final output yet.

However, when you want to revise a paragraph, you should always put at least one "blank line". This means that two or more line breaks are inserted in a row.

Tags in HTML5 can be inserted freely.

The symbols, "<", ">", "{", "}", "[", "]", "&", and "|", should not be written in outside of HTML5 tags. Other symbols (such as "#" and "!") can be written in the middle of a line, but they should not be placed at the beginning of the line. These are "markup characters" and have a special way of being written. For now, you can write them with a numeric character reference or a character entity reference (The correct way to write them is explained later). If you are a bit of HTML or CGI tinkerer, you've probably experienced to type "&lt;" for the meaning of '<'. That's an example of a character entity reference.

Here is a simple WINI text example.

```
The first sentence of the first paragraph.
The second sentence of the first paragraph.

The first sentence of the second paragraph.

WINI text is a kind of plain text basically, while some symbols, such as '&lt;', cannot be typed as is. 
```

Let's save this text as a plain text named 'abc.wini'. 
Then execute Perl as we did in the previous step:

```
perl wini.pm < abc.wini > abc.html
```
And you can create an HTML5 file named 'abc.html'.

This file can be used for further processing -- You may want to insert this product as a built-in text to other existing documents. However, this file is just the output of the part corresponding to the markup you entered, and it is not complete as HTML (it probably does not contain any HTML tags, head tags, or body tags). You may have problems to view this file in your web browser as it is.

If you want to get an entire and self-contained HTML file that can be displayed in a web browser without any problem, you should do the following:

```
perl wini.pm --whole < abc.wini > abc.html
```

Now, the header and footer are correctly added, and it becomes a complete HTML5 file by itself. This shouldn't cause any problems in the browser.

