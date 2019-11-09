# Implementing Views with Tangram

The templating concept - not so much the presented templating languages itself -
are a key aspect of what Tangram is about since it cannot be found in many other
frameworks that way.

## Object Oriented Templating

As a result of any URL call handling a model is returned to be viewed in the client
browser. The templating layer of Tangram doesn't care where the instances to be
rendered really stem from.

In addition to this model which is essential, a view name may be issued by the URL
handling parts of the application. This view name might be just "null", but even
this describes a certain view: the default view.

So any rendering of pages, images, and the like is triggered by a (mode, view) tuple
(Like the Springframework calls it ModelAndView).

The difference between Tangram and some other rendering frameworks is the way the
template lookup takes place. Tangram interprets the view name a an object oriented
viewing method name. Thus the template called depends on the class of the model.

Let us have a look at an example which still ignores the viewing technology used
(e.g. JSP or Apache Velocity).

The handling of URL /u returns (at least) two things: An instance a of class A 
and the information, that a view with name v should be used for that instance.

To fully understand what Tangram does with this information, you additionally have
to know, that class A is a subclass of class B, and that class A implements interface
I while class B implements interface N.

The very essence of what happens now, is that Tangram tries to call the viewing method
v for the instance a. The following descriptions just add complexity with the very
details, special cases and conflict resolution.

So Tangram tries to find

- a view named v at class A
- a view named v at class B
- a view named v at interface I
- a view named v at interface N

if a view implementation is found at any of these steps, the process is stopped and
that view is rendered with the result being sent to the client.

The first two steps of the resolution just mean climbing up the object oriented
hierarchy. The latter two steps don't sound familiar in the Java world, since interfaces
cannot contain implementations (as of Java 7). Together with the way templates are
implemented, this cannot be true for Tangram. While the interfaces in Java still
may not contain any implementing codes, it is possible to add a template as a viewing
method to this interface (e.g. by placing a JSP in the right folder with the right
name - see below). As a result we have to deal with this and took the decision to
first climb up the hierarchy and then take any interface of the classes along the
way into account. So the implemented interfaces of class A still have precedence
over the interfaces implemented by B, but the hierarchy of classes has precedence
over the interfaces in general.

Be aware that classes implemented in groovy placed in the storage backend in use
an added to the list of available classes - for models or other purposes - may
loose their package information during this process. So a class named 
`org.example.Test` in Groovy may need the templates named `Test.view` instead
of `org.example.Test.view`.

As the last layer for the template resolution, there may be more than one set of 
templates in the system. Tangram comes with JSP based templating from files or 
resources and an Apache Velocity based templating where the templates are stored 
in data storage backed instances.

## Dynamic View Support Codes

To avoid the discussion if we should use MVC, MVP, MVVM or anything else which includes
views and models, we - of course - still stick to the viewing of some model but don't
rely on a specific source of the model and the model may in fact consist of several
related instances of arbitrary classes.

The two main use cases are the viewing of a data storage backend object and a fully
dynamically generated object. The database backed objects are - more or less - the
equivalent of a content based "static" HTML page, while the dynamically rendered
objects resemble responses to user requests for some action.

In both case - but at least in the former - it is a common case that just passing the
model to the view layer is not enough. A special model tailored for the intended view
must be created.

To avoid the need of a view-model layer technically inserted into the system for any
HTTP call which would then be present in even the most simple cases, the model extension
is a dynamic feature in tangram.

Any class used for rendering may have associated classes which use the former as a
delegate and are - optionally - dependent on the current request. Tangram calls these
small extensions "Shims" - just dependent on the delegate - and "ViewShims" - also
depending on the request.

Tangram automatically discoveres the associated Shim and ViewShim classes from the
groovy classes in the repository and creates instances as necessary. The instances
are added to the scope of the template used for viewing and may be access by their
name. This name is returned by the Shim or ViewShim implementation and defaults to
the implementation base class name without the package.

Since a complete page is generated through the use of a calling sequence of different
templates, it is also possible for shims to knwo and use each other.

Shims implementing the ShimProviderAware interface receive a shim provider instance
to access shims for the current request.

## Java Server Pages

For static templates packaged together with the application, Tangram uses Java Server
Pages (JSP).

JSPs as views for the object oriented templating must be placed in special subdirectories
of the `WEB-INF/view/jsp` base folder and have certain names to be recognized as
views with for a given class and view name.

The subdirectory must be named like the Java package of the class the view is 
intended for. You don't have to present this as a structure of subdirectories like 
for Java codes. So templates for the classes in package `org.example` must be placed 
in the folder `WEB-INF/view/jsp/org.example`.

The JSP template name is the classes base name with the view name separated with 
a `.`. The `.viewname` is omitted for the default view of a class. So the default
view for class `org.example.Thing` is `Things.jsp` in folder `WEB-INF/view/jsp/org.example`.
The view `view` for that class is named `Things.view.jsp` - obviously in the same
folder.

## Apache Velocity

If Templates are part of your dynamic codes, they need to be placed in code resources
in the repository.

Any code resource with mime type `text/html`, `text/x-markdown`, or `text/xml` is 
interpreted as a potential [Apache Velocity][velocity] template. The Annotation 
should be of the form `package.ClassName.viewname` where the `.viewname` part is 
optional to mark default views for a certain class.

Available Apache Velocity views have precedence over Java Server Pages with an
otherwise identical setup.

## Generic JSON Views

Since it is a common case to output data in JSON format today, Tangram includes
a set of generic JSP base views for some common Java JSON libraries:

* [The Java EE standard JSON library][javax.json]
* [The old but common org.json library][org.json]
* [Google gson][gson]

So if your target descriptor contains an instance of one of the following classes,
the default view will output a JSON syntax representation of the given object:

* org.json.JSONArray
* org.json.JSONObject
* javax.json.JsonStructure
* com.google.gson.JsonElement

## New Templating Engine

https://github.com/jreijn/spring-comparing-template-engines

[javax.json]: https://docs.oracle.com/javaee/7/api/javax/json/package-summary.html
[org.json]: https://github.com/stleary/JSON-java
[gson]: https://github.com/google/gson
[velocity]: http://velocity.apache.org/
