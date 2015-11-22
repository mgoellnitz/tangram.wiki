# The Tangram Generic Editor

If you want to develop a content driven web application you will need some content.
At least during the early stages of a project, this is a problem since you won't
have the respective parts of the project in place.

This is how the Tangram Generic Editor came into existence. It can deal with any
type of content fulfilling the Tangram content interface and provides a simple
and lean interface to edit items following their JavaBeans interface.

## Integration

To be able to use the editor, you have to add the tangram:tangram-editor dependency to
you project. With Tangram 1.0 and with some containers it is necessary to add the
JAR and the WAR dependency to you project.

## Editor users

Any person from the list of people with a valid login for ouy Tangram based application
that should be able to use the editor, must be in the so called "admin" role. So you
have to configure the `adminUsers` list.

This can be achieved statically in the web application setup (where you at least should
have one account available) through the set `adminUsers` of the `PasswordFilter` or
`PasswordInterceptor`.

```xml
<util:set id="adminUsers" value-type="java.lang.String">
  <value>form:admin</value>
</util:set>
```
Static configuration of the set of admin users (with just one element) using the Springframework.

```
adminUsers=java.util.Set(form:admin)
```
Static configuration of the set of admin users (with just one element) using dinistiq.



## Access

## Configuration

Since some scenarios of Tangram are weak about referencial integrity, the "delete"
button of the editor is switched off by default.

To make this button available, you have to set the property `deleteMethodEnabled`
of the EditingHandler instance to true using the means of your respective DI
container in use.

The Editor jar and war come in two flavours: The standard implementation uses the
editing components [CKEditor][ckeditor] and [CodeMirror][codemirror] by reference, the "local" flavour
integrates a copy so that your installation later only depends on resources
delivered through you server instances.

[ckeditor]: http://ckeditor.com/
[codemirror]: http://codemirror.net/
