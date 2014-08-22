Since the W3C XForm standard doesn't define a specific mechanism for localization that is portable along with the form, OpenRosa XForms follow a standard (and optional) pattern for localizing content in the form. This formatting is also used to provide a standard way for associating non-text information with a question. 

### Localization Definition

When using IText, all of the strings that will be displayed to the user are contained in an extended element in the model section of the form. The structure of the IText section is as follows

```xml
<itext>                                                   <!-- Exactly One - Doc Root -->
	<translation lang="" default="">                  <!-- At least One - a block of strings
                                                               @lang: mandatory: A string id for this language. Recommended three character ISO 639-2 key
                                                               @default: optional - attribute presence denotes this language should be used by default -->
		<text id="">
			<value></value>
			<value form=""></value>
		</text>
    </translation>
    <translation lang="">
...
</itext>
```

