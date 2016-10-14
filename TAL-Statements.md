All TAL statements behave almost exactly as in ZPT. `tal:condition` and `tal:omit-tag` must cast their expression to a boolean, which follows the rules described for [Not expressions](/davidcana/ZPT-Java/wiki/TALES-Expression-Syntax#not-expressions).

### tal:repeat

There are a few minor variations for `tal:repeat`. The repeat expression must evaluate to an array, an `Iterator` or a `Collection`. If the expression evaluates to an `Iterator` the repeat variable `length` is undefined. The repeat variables `Letter` and `Roman` have been changed in ZPT-Java to `capitalLetter` and `capitalRoman`, to avoid confusion with Java case conventions.

### Lists expressions

A list is defined as an enumeration of items in brackets. Some examples:

*   `[1 2 3]` evaluates as 1,2,3
*   `[1 2 3 number1]` evaluates as 1,2,3,1 (if the value of `number1` is 1)

You can iterate through lists using loops:

*   `tal:repeat="c [10 20 30]"` iterates using `c` through 10, 20 and 30
*   `tal:repeat="mixed ['yes!' 'no!' aNumber]"` iterates using `mixed`

Another ways of using lists is as range expressions:

*   `tal:repeat="c [1:5]"` iterates using `c` through 1,2,3,4 and 5
*   `tal:repeat="c [1:7:2]"` iterates using `c` through 1,3,5 and 7
*   `tal:repeat="c [:5]"` iterates using `c` through 0,1,2,3,4 and 5

Lists are very versatile:

*   `[1:3 10]` evaluates to 1,2,3 and 10
*   `[4 1:3 10]` evaluates to 4,1,2,3 and 10

...and can be used in arithmethic operations:

*   `+: [1:3 10]` evaluates to 1+2+3+10 = 16
*   `+: [4 1:3 10]` evaluates to 4+1+2+3+10 = 20

Don't forget to not use spaces inside ranges!

*    `[ 1 : 3 ]` will not work!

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