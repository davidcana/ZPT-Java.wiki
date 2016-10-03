There are 2 available implementations of ZPT-Java. The first one is `PageTemplateImpl`, that makes all the job in one phase, reading the ZPT-Java file and generating the output simultaneously. The second one is `TwoPhasesPageTemplateImpl`, that divides the job in two phases:

*   A first phase reading the ZPT and generating a java representation.
*   A second phase reading the java representation and generating the real output.

It is recommended to use the two phases implementation, the performance is better and new enhancements could only be available in that one.

But, how can we use ZPT? The `context` may be any Java object. This is the same object referred to by `here` in path expressions. The `dictionary` is optional and may be used to define variables for use by the template.

An example of invoking a `PageTemplate` from a `Servlet`: 

```Java
public class MyServlet extends HttpServlet { 

    public void service( HttpServletRequest request, HttpServletResponse response ) throws ServletException, IOException { 

        // Some business logic here. . . . 
        User user = . . . 
        Record record = . . . // Response to user 

        try {
 
            // Find and instantiate template, located in the record directory 
            // under our web application root. 

           URL templateURL = getServletContext().getResource( "record/showrecord.zpt" ); 
           PageTemplate template = new TwoPhasesPageTemplateImpl( templateURL ); 

           // Initialize some variables to be used by the template 
           Map dictionary = new HashMap(); 
           dictionary.put( "request", request ); 
           dictionary.put( "user", user ); 

           // Output response OutputStream 
           output = response.getOutputStream(); 
           response.setContentType( "text/html" ); 
           template.process( output, record, dictionary ); 
           output.close(); 

      } catch( PageTemplateException e )  { 
          // Oh no! 
          throw new ServletException( e ); 
      } 
   } 
} 
```