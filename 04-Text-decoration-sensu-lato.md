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

The following is a list of macros that can be used to modify characters. For your reference,  I will also include synonymous markup in the wiki and markdown.

<table id="winitable1" class="winitable" style="width:80vw; height:32rem; background:white;">
<tr><th colspan="5" style="text-align:center;border-right:solid 0px;border-left:solid 0px;">Text decoration </th></tr>
<tr><th style="width:60em;">Function </th><th>WINI </th><th>wiki </th><th>markdown </th><th>HTML5 </th></tr>
<tr><th rowspan="2">bold </th><th style="background-color:white;">{{b&#x7c;bold text}} </th><td rowspan="2">&apos;&apos;bold text&apos;&apos; </td><td rowspan="2">&#x2a;&#x2a;bold text** </td><td rowspan="2">&lt;span style="font-weight:bold;">bold text&lt;/span> </td></tr>
<tr><th>{{*&#x7c;bold text}} </th></tr>
<tr><th rowspan="2">italic </th><th>{{i&#x7c;italic text}} </th><td rowspan="2">&apos;&apos;italic text&apos;&apos; </td><td rowspan="2">&#x2a;italic text* </td><td rowspan="2">&lt;span style="font-style:italic;">italic text&lt;/span> </td></tr>
<tr><th>{{/&#x7c;italic text}} </th></tr>
<tr><th rowspan="2">underline </th><th>{{u&#x7c;underline}} </th><td rowspan="2">&lt;u>underline&lt;/u> </td><td rowspan="2">&lt;u>underline&lt;/u> </td><td rowspan="2">&lt;span style="border-bottom: solid 1px;">underline&lt;/span> </td></tr>
<tr><th>{{_&#x7c;underline}} </th></tr>
<tr><th rowspan="2">strike </th><th>{{s&#x7c;strike}} </th><td rowspan="2">&lt;s>strike&lt;/s> </td><td rowspan="2">&#x7e;&#x7e;strike&#x7e;&#x7e;~~ </td><td rowspan="2">&lt;span style="text-decoration: line-through;">strike&lt;/span> </td></tr>
<tr><th>{{-&#x7c;strike}} </th></tr>
<tr><th colspan="5" style="text-align:center;border-right:solid 0px;border-left:solid 0px;">Semantics </th></tr>
<tr><th>Function </th><th>WINI </th><th>wiki </th><th>markdown </th><th>HTML5 </th></tr>
<tr><th>b </th><th>{{B&#x7c;keyword}} </th><td>&lt;b>keyword&lt;/b> </td><td>&lt;b>keyword&lt;/b> </td><td>&lt;b>keyword&lt;/b> </td></tr>
<tr><th>i </th><th>{{I&#x7c;voice of the heart}} </th><td>&lt;i>voice of the heart&lt;/i> </td><td>&lt;i>voice of the heart&lt;/i> </td><td>&lt;i>voide of the heart&lt;/i> </td></tr>
<tr><th>s </th><th>{{S&#x7c;incorrect or unrelated text}} </th><td>&lt;s>incorrect or unrelated text&lt;/s> </td><td>&lt;s>incorrect or unrelated text&lt;/s> </td><td>&lt;s>incorrect or unrelated text &lt;/s> </td></tr>
<tr><th>strong </th><th>{{&#x2a;&#x2a;&#x7c;import text}} </th><td>&lt;strong>import text &lt;/strong> </td><td>&lt;strong>import text &lt;/strong> </td><td>&lt;strong>import text &lt;/strong> </td></tr>
</table>

One trick that WINI can do, but wikis and markdowns can't, is to be able to "nest" character modifiers and semantic designations. That is, it is possible to write {{{b|bold part of the text in {{i| further italicized}}} and so on.