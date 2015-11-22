# Implementing Views with Tangram


## Object Oriented Templating


## Java Server Pages

For static templates packaged together with the application, Tangram uses Java Server Pages (JSP).

JSPs as views for the object oriented templating must be placed in special subdirectories of the WEB-INF/view/jsp
base folder.

## Apache Velocity

If Templates are part of your dynamic codes, they need to be placed in code resources in the repository.

Any code resource with mime type `text/html` or `text/xml` is interpreted as a potential Apache Velocity template.
The Annotation should be of the for `package.ClassName.viewname` where the `.viewname` part is optional to
mark default views for a certain class.

Available Apache Velocity views have precedence over Java Server Pages with an otherwise identical setup.

## Dynamic View Support Codes

*groovy* Shims

[velocity]: http://velocity.apache.org/
