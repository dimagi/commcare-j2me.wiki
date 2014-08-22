Since the W3C XForm standard doesn't define a specific mechanism for localization that is portable along with the form, OpenRosa XForms follow a standard (and optional) pattern for localizing content in the form. This formatting is also used to provide a standard way for associating non-text information with a question. 

### Localization Definition

In the form, localization are defined as arbitraty key/value pairs, like

`q-name-prompt` -> What is your name?

With each language providing their translation for each key. 

Localization keys _cannot_ contain the `;` character.

When using IText, all of the strings that will be displayed to the user are contained in an extended element in the model section of the form. The structure of the IText section is as follows

```xml
<model>
...
<itext> <!-- Exactly One - Doc Root -->
	<translation lang="" default=""> <!-- At least One - a block of string translations
                                         @lang: mandatory: A string id for this language. Recommended three character ISO 639-2 key
                                         @default: optional - attribute presence denotes this language should be used by default -->
		<text id=""> <!-- At least one - A string to be translated.
                             @id: mandatory - The unique string identifying this translation -->
			<value/> <!-- Default translation of this string -->
			<value form=""></value> <!-- optional - Additional text "forms" of this string -->
		</text>
		...         <!-- Remaining translations -->
    </translation>
    <translation lang=""> <!-- Additional languages to define in this form -->
...
</itext>
```

Each `<translation>` defined in the model _must_ provide a definition for _every_ `id` defined in every other model. If the key `q-name-prompt` is defined in the `usd` translation, it _must_ be defined in each other translation available.

### Using Localized Strings

IText translations are processed by OpenRosa form implementations and are made available to the document in the form of a custom XPath expression `jr:itext('')`, which takes in a string as an argument and provides the translation in the current locale. If there is no locale matching the 'current' locale, any translations with the default flag should be used. If no translation is specifically marked as default the first locale should be used.

In an OpenRosa XForm environment, the platform is responsible for maintaining the current language as state. 

Form Controls contain elements like `<label>` which define strings which will be displayed to the user. In these contexts, the form can provide a string either as a text body inside of the `<label>` element, but can also define an xpath expression in the `ref` attribute of the element. 

Usage Example:
```xml
<itext>
    <translation lang="eng" default="">
		<text id="q-prompt-name">
			<value>What is your name?</value>
                </text> 
    </translation>
    <translation lang="spa">
                <text id="q-prompt-name">
			<value>¿Cómo te llamas?</value>
		</text>
    </translation>
...
<input ref="/data/name">
    <label ref="q-prompt-name"/>
</input>
```

Note that for maximum compatibility a default value can be provided by defining the body of the `<label>` node. According to the XForm processing rules, the `ref` attribute will be processed if available, and the label body used if needed.

### Additional text forms

In addition to normal text, some platforms support defining different ways to display information as text "forms". This is used to integrate multimedia, or to provide potentially different representations of the same information depending on platform resources. For instance, a "short" text form might be used to provide supported platforms with a concise representation of a question where a full display may not be available.

Some Commonly supported forms:

| key | Description | 
| ----- |------------------------|
|short|A concise version of text used in an outline or limited space situation|
|image|An inline image to be displayed along with text|
|audio|An audio file to be played or made available to the user to play |
|video|An video file to be played or made available to the user to play |

