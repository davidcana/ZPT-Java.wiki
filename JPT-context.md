## JPT context

You can use some methods of the JPTContext class to configure some options (see javadocs to view complete list of methods):

*   `void setParseHTMLFragments( boolean value )` Allow or deny parsing of HTML fragments. Default is true.
*   `void setCacheOn( boolean value )` Set the cache on or off. Default is true.
*   `void setUseHtmlReader( boolean value )` Allow or deny using of HTMLReader when XMLReader fails. Default is false.
*   `void setJavaExpressionsOn( boolean value )` Allow or deny using of java expressions (for security reasons, mainly). Default is true.
*   `void setTranslator( Translator translator )` Set the translator class. Default is an instance of an included production implementation.
*   `void setEmptyTags( Set<String> emptyTags )` Set a new set of allowed empty tags. Default are area, base, br, col, hr, img, input, link, meta and param.
*   `void setTemplateCache( TemplateCache templateCache )` Define an instance of a class that implements the TemplateCache interface to support caching. Default is an instance of DefaultTemplateCache (not for production use, only for testing purposes). Only available for onePhaseImpl version.
*   `void setJPTDocumentCache( JPTDocumentCache jptDocumentCache )` Define an instance of a class that implements the JPTDocumentCache interface to support caching. Default is an instance of DefaultJPTDocumentCache (not for production use, only for testing purposes). Only available for twoPhasesImpl version.
*   `void initEvaluators( )` Remove all evaluators from context. Don't forget to register evaluators! See [Evaluators](#evaluators) for details.
*   `void registerEvaluator( Evaluator evaluator, String extension )` Register an evaluator for a file extension. See [Evaluators](#evaluators) for details.
*   `void registerEvaluator( Evaluator evaluator, List<String> extensions )` Register an evaluator for a list of file extensions. See [Evaluators](#evaluators) for details.
*   `void setEvaluators( Map <string, evaluator="">evaluators )</string,>` Set the list of evaluators. See [Evaluators](#evaluators) for details.
*   `void setExpressionEvaluator( Evaluator expressionEvaluator )` Set the evaluator for script expressions. By default it is BeanShell, Groovy is also available. See [Java expressions](tales.java) for details.
*   `void setCharToReplaceAmpersand( char charToReplaceAmpersand )`. Probably you use ampersands in java expressions (as the AND operator). Due to XML restrictions all occurences of this character you may replace them by another one (the default is '_'). You can customize this character using this method.