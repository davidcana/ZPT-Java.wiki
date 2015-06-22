All TAL statements behave almost exactly as in ZPT, except for `tal:no-call` which is not yet implemented (if you need it, holler). `tal:condition` and `tal:omit-tag` must cast their expression to a boolean, which follows the rules described for [Not expressions](/davidcana/JPT/wiki/TALES-Expression-Syntax#not-expressions).

### tal:repeat

There are a few minor variations for `tal:repeat`. The repeat expression must evaluate to an array, an `Iterator` or a `Collection`. If the expression evaluates to an `Iterator` the repeat variable `length` is undefined. The repeat variables `Letter` and `Roman` have been changed in JPT to `capitalLetter` and `capitalRoman`, to avoid confusion with Java case conventions.

### tal:tag

This tag does not exist in ZPT. It allows to set an expression as the tag name ignoring the tag name in the template, unless it evaluates to `null`. Some examples:

```xml
<tal:block tal:define="condition true">
    <p tal:tag="cond: condition 'div' 'span'">
        The tag is div.
    </p>
</tal:block>
<tal:block>
    <p tal:tag="null">
        The tag is p.
    </p>
</tal:block>
```