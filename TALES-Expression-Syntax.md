There are some fundamental differences between path expressions in ZPT and ZPT-Java. Generally speaking, path expressions are resolved in ZPT-Java by traversing, by means of reflection, properties and methods of Java objects.

### Path Expressions

The first element in a path expression must be a variable, a class, or a literal.

#### Literals

Numeric and boolean literals are defined in the same way as in the Java language. String literals are delimited by single quotes. Some example literals:

*   `9` (integer literal)
*   `9.0` (floating point literal)
*   `32l` (long integer literal)
*   `true` (boolean literal)
*   `'foobar'` (string literal)

#### Variables

A variable is either predefined, defined via a `tal:define` attribute, or passed in to the template at runtime. The following variables are predefined:

*   `here` refers to the context object, passed in at runtime
*   `template` refers to the template object
*   `resolver` refers to an instance of `Resolver` and is used to find resources, such as other templates. see [metal:use-macro](/davidcana/ZPT-Java/wiki/METAL)
*   `repeat` see [tal:repeat](/davidcana/ZPT-Java/wiki/TAL-Statements#talrepeat)
*   `date` an instance of a [date helper](#datehelper)
*   `shell` refers to an instance of `EvaluationHelper`.

The scope of the variables defined via a `tal:define` attribute is local. An example: 

```xml
<div tal:define="a here/number">
    <span tal:replace="a">5</span>
</div>
```

At the first replace the value in `here/number` will be used. At the second replace, a `null` value (the `a` variable is out of scope).  
 The following variables are defined in ZPT but not in ZPT-Java: `options, CONTEXTS, root, container, request, user, modules`. The following variables are defined in ZPT but aren't yet implemented in ZPT-Java: `nothing, default, attrs`. If you need these, holler.

#### Classes

A class may be referred to by it's fully qualified name. This can allow calling static methods on the class. Example:

*   `java.lang.System.currentTimeMillis()`

A fully qualifed class name followed by `.class` allows you to refer to the class object itself. Example:

*   `java.lang.Integer.class/instanceof( here/number )`

#### Path traversal

Following the initial path element, path elements are either properties or methods of the preceding object. Properties are denoted as a simple name and are resolved as Java Bean properties. Example:

*   `here/name` will search for a method `getName()` in the passed context object.

Alternatively, if a parent object is a `Map` it will be treated as a dictionary and the processor will attempt a lookup with the next path element as key.

*   `here/people/suzanne` if `people` is an instance of `Map`, expression will be equivalent to the Java code: `people.get( "suzanne" )`

An arbitrary method may be called by specifying the method name followed by an argument list contained in parentheses. In the preceding example, '`here/name`' is equivalent to '`here/getName()`'. Arguments in method calls are evaluated as expressions.

*   `here/doSomething( 9, 8 )`
*   `here/values()/size()`
*   `here/getPage( request/getParameter('page') )`

Properties and methods must be publically accessible. The last element in a path expression may resolve to `null`, but if an intermediate element resolves to `null` a `NoSuchPathException` will be thrown.

#### Arrays

Array members may be accessed using the same syntax as in Java. Any number of dimensions are supported. The expression inside the array accessor may be any TALES expression and must evaluate to an integer value. If an array accessor is found modifying an object that is not an array an exception is thrown.

*   `here/people[ 2 ]`
*   `here/grid[ x ][ y ]`

### Helper Objects

In ZPT, when expressions start to get complicated, you can resort to using python expressions. Although, truly complicated logic should be encapsulated in methods in external objects, sometimes you just want write a simple boolean expression or add two numbers. ZPT-Java includes some helper objects, (`date`) and expressions which are available to the template as variables.

Helper objects were added to ZPT-Java before the author discovered [BeanShell](http://www.beanshell.org) and integrated it into ZPT-Java. This allows ZPT-Java the use of [Java expressions](#java-expressions) just like the use of Python expressions in ZPT. Anyway, using ZPT-Java expressions and helpers the need of using java expressions reduces very much.

#### DateHelper

The built-in variable `date` is a helper object with the following static method:

*   `format( _formatString_, _date_ )` format date according to format string

The format string follows the same rules used by [SimpleDateFormat](https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html). An example:

*   `date/format( 'EEE MMMM d, yyyy h:mm:ss a', here/birthday )`

### Java expressions

Java expressions are made possible in ZPT-Java by [BeanShell](http://www.beanshell.org), a scripting language that is fully compatible with the Java programming language and adds some features of its own. For the complete rundown and what you can do with BeanShell, you should visit their [website](http://www.beanshell.org). The interpreter is very light weight and makes some very cool things possible.

Java expressions work just like Python expressions in ZPT except that the Java language is used instead of Python. Any legal Java (or BeanShell) expression may be evaluated. Some examples:

*   `bsh: 4 + 5` returns the int 9
*   `bsh: random = new Random( System.currentTimeMillis() ); 1 + random.nextInt( 10 )` generates a random number between 1 and 10.

We can also use Groovy instead of BeanShell:

*   `groovy: 4 + 5` returns the int 9.
*   `groovy: true ? ( false ? sRock : sTree ) : sPrimate` returns the value of sTree.

We can also use another kind of expression:

*   `java: 4 + 5` returns the int 9.
*   `java: random = new Random( System.currentTimeMillis() ); 1 + random.nextInt( 10 )` generates a random number between 1 and 10.

The default evaluator for `java:` expressions is BeanShell. ZPT-Java also makes it easy to define any other scripting language as the default. It declares 3 very simple interfaces (`EvaluationHelper`, `Evaluator` y `Script`) that must be implemented to use a scripting language. ZPT-Java includes 2 implementations: for [BeanShell](http://www.beanshell.org) and for [Groovy](http://www.groovy-lang.org). Additional implementations can be added. Use the `void setExpressionEvaluator( Evaluator expressionEvaluator )` of the `ZPTContext` class for customizing the evaluator for java labeled expressions; to set Groovy use:

`ZPTContext.getInstance().setExpressionEvaluator( `
                    `GroovyEvaluator.getInstance() );`
      

What happens when you want to use ampersands in a java expression? You must escape them because a Java Page Template must be a well formed XML document. An example:

*   `java: condition1 &amp;&amp; condition2`. True only if both conditions are true

That code is awfull. ZPT-Java provides an alternative method to escape ampersands. Replacing ampersands with another char; the default is '_'. The previous expression transforms into:

*   `java: condition1 __ condition2`. True only if both conditions are true

If you prefer to use the '~' char use this: 

`ZPTContext.getInstance().setCharToReplaceAmpersand( '~' );`

#### Scripts

Snippets of code that are longer than a line or two can be stored externally in a script that is callable by ZPT-Java. Scripts are accessed using the `resolver` variable just like with [macros](/davidcana/ZPT-Java/wiki/METAL). The `Resolver.getScript( String uri )` method returns a Script object that is evaluated by executing the code. The return value, if not specified by a `return` statement is that last expression in the script. Example:  

```xml
<div tal:content="resolver/getScript( 'coolscript.bsh' )">
  The output of my very cool BeanShell script.
</div>
```

The kind of script depends on the extension of the file. By default file names ended by `'.bsh'` are interpreted by BeanShell and file names ended by `'.groovy'` by Groovy. ZPT-Java allows to customize this settings and to add support from more script types and file extensions. See [ZPT-Java context section](/davidcana/ZPT-Java/wiki/ZPT-context) for details.

#### Variables

Variables are shared between the page template and the shell context. So all of the variables already defined for the template are available in Java expressions or scripts. And by the same token, any new variable defined in a script or Java expression can be accessed from a path expression.

### Exists expressions

Exists expressions work more or less like in ZPT. If an expression evaluates to `null` or causes a NoSuchPathException to be thrown, the expression evaluates to `false`. Otherwise the expression evaluates to `true`.

### Not expressions

Not expressions work more or less like in ZPT. The expression to which `not:` is applied must first be cast to a boolean. The result is then negated. Casts to boolean follow these rules:

*   For numbers, `0` evaluates to `false`; any non-zero number evaluates to `true`.
*   Empty collections or maps evaluate to `false`; those containing any non-zero number of elements evaluate to `true`
*   `null` evaluates to `false`. Any non-null object evaluates to `true`, unless that object is an instance of `Boolean`, `Number`, `Collection`, or `Map`, in which case it evaluates according to the rules above.

### Math expressions

You can do some math operations using this expressions:

*   `+: x y` -> add x and y
*   `-: x y` -> subtract y from x
*   `*: x y` -> multiply x and y
*   `:: x y` -> divide x by y
*   `%: x y` -> x mod y

In all cases, _x_ and _y_ are assumed integers. You can use more than 2 values to operate. You can use parenthesis. Some examples:

*   `-: here/assets here/liabilities`
*   `*: 2 here/children`
*   `+: 1 here/number1 here/number2`
*   `+: 1 ( *: here/number1 here/number2 )`

### Boolean expressions

The built-in variable `bool` is a helper object with the following static methods:

*   `or: x y` -> boolean or of expressions x and y
*   `and: x y` -> boolean and of expressions x and y
*   `cond: x y z` -> evaluate as boolean x; if true return y, otherwise return z

All operators uses lazy evaluation. OR and AND expressions support 2 or more operators. COND expression only support 3\. An example:

*   `<p tal:condition="and: ( exists:here/pets/dog ) ( not:here/pets/dog/badDog )"> Good Dog</p>`
*   `<p tal:condition="or: isFridayNight isSaturday isSunday"> Yeah!</p>`
*   `<p tal:content="cond: isFridayNight 'Yeah!' 'Oh!'"> What?</p>`

### Comparison expressions

The 3 available comparison expressions are:

*   `equals:` Checks if 2 or more integers are equals. If the values are not numbers, it checks if they are equals.
*   `greater:` Checks if a number is greater than another.
*   `lower:` Checks if a number is lower than another.

Some examples:

*   `equals: here/assets here/liabilities anObject`
*   `greater: 10 ( +: here/children here/pets )`

### Other expressions

String expressions behave exactly as in ZPT. Python expressions are not supported in ZPT-Java.