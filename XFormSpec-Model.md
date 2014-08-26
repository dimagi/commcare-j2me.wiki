The state, logic, and processing rules for an XForm are maintained in the `<model>` section of an XForm. The basic structure of an OpenRosa XForm model is:

```
<model>
    <instance>                                          <!-- there must be exactly one main instance -->
        <data xmlns="" uiVersion="" version="" name=""> <!-- An independent wellformed XML document. uiVersion and version are optional elements to retain versioning information. Name is respected on some platforms as a way to describe this document -->
        </data>
    </instance>
    <instance id="" src=""/>                            <!-- An arbitrary number of additional instances can be defined as well. Note that these instances must contain either a src id and/or an inline body. -->



