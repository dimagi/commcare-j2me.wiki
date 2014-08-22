Since the W3C XForm standard doesn't define a specific mechanism for localization that is portable along with the form, OpenRosa XForms follow a standard (and optional) pattern for localizing content in the form. This formatting is also used to provide a standard way for associating non-text information with a question. 

### Localization Definition

When using IText, all of the strings that will be displayed to the user are contained in an extended element in the model section of the form. The structure of the IText section is as follows

```xml
<itext>
	<translation lang="hin" default="">
		<text id="child_1-label">
			<value><output value="/data/child1_name"/> (&#2348;&#2330;&#2381;&#2330;&#2366; &#2407;)</value>
		</text>
		<text id="child1_attendance_vhnd-label">
			<value># &#2351;&#2342;&#2367; &#2311;&#2360; &#2350;&#2361;&#2368;&#2344;&#2375; &#2350;&#2375;&#2306; &#2346;&#2379;&#2359;&#2339; &#2342;&#2367;&#2357;&#2360; &#2350;&#2375;&#2306; &#2349;&#2366;&#2327; &#2354;&#2367;&#2351;&#2366;?</value>
			<value form="audio">jr://file/commcare/audio/data/attendance_vhnd.mp3</value>
			<value form="image">jr://file/commcare/image/data/child_attendance_vhnd.png</value>
		</text>
    </translation>
</itext>
