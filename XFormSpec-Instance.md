An XForm instance is a fully formed XML document that can be referenced by the rest of the XForm as a way to store and retrieve information during the XForm session. When a form is "completed" the main instance (by default) is submitted as the record of the finished form. 

An XForms document must contain at least one form instance. In OpenRosa XForms the general usage model is for a form to have one main instance that represents the form being entered, and additional instances which are primarily read only sources of data used to facilitate the form workflow.

## Instance definition

The instance bodies are defined as follows in an XForm document
```xml
    <instance> <!-- there must be exactly one main instance -->
        <data xmlns="" uiVersion="" version="" name=""> <!-- An independent wellformed XML document. uiVersion and version are optional elements to retain versioning information. Name is respected on some platforms as a way to describe this document -->
            ...                                         
        </data>
    </instance>
    <instance id="" src=""/> <!-- An arbitrary number of additional instances can be defined as well. Note that these instances must contain either a src id and/or an inline body. -->
```

## External Instances

In addition to defining instance bodies inside of the XForm document itself, the platform allows for documents to be defined externally by specifying the source of a document in the appropriate attribute.

This can be used to either direct the form to a URL containing an XML document that should be loaded each time  a form entry session begins, or to direct the form to a URL that is platform specific and defines either a static or dynamic document 