METAL statements behave exactly as in ZPT. The only difference, which is really a difference in Path expressions, is the means of finding another template which contains macros. Since, there is no Zope tree in which to locate templates, templates must be resolved via a URI. The predefined variable, `resolver`, holds a reference to an instance of `Resolver` which can be used to resolve references to external templates.

The `Resolver` class contains these methods:

*   `getPageTemplate( String uri )`
*   `getResource( String uri )`
*   `getScript( String uri )`

The `getPageTemplate` method returns a `PageTemplate` instance which can then be used for macro processing. `getScript` returns [script](/davidcana/JPT/wiki/TALES-Expression-Syntax#scripts) that is then executed. `getResource` is there in case anyone needs a more generic resource finding method and returns a `URL`. If the URI passed to these methods is relative it will be resolved relative to the URI of the current template.

For example:
```xml
<html metal:use-macro="resolver/getPageTemplate( '../base.jpt' )/macros/page">
    <div metal:fill-slot="content">
        This is the content for my web page.
    </div>
</html>
```