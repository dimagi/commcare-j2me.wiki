XForms Data Models and XPath Query References

# Data Models

# Referencing Data with XPath

## Structure

An XPath Reference is an expression which refers to data inside of a Data Instance. XPath references (like the data instances) are heirarchical, and are constructed by following a set of "steps". When evaluating the reference, each step is walked down the instance in order to identify one or more nodes. Each of these steps is seperated by a `/` character.

Taking the following instance as an example

```
<data>
    <questions>
        <one>answer</one>
        <two>answer</two>
    </questions>
</data>
```

In order to refer to the value `answer`, the following XPath Reference would be used.

```
/data/questions/one
```

Since the reference _begins_ with the slash character `/` the reference is always walked beginning at the very root of the instance, and the set of steps to be taken is broken out to `{data, questions, one}`. To evaluate the expression we look at the next step to be taken `{(data), questions, one}`, and treat that as the walking node. Then we look at the next step `{data, (questions), one}` and look for a child of the walking node with that name. Once we find one, we repeat the process with the next step until we find the final node `{data, questions, (one)}` and return its value, which is "answer".

## Relative References and the Evaluation Context

Some references are not constructed by walking from the root node.

For Example, review the XPath bind

```
<bind nodeset="/data/questions/one" calculate="../two"/>
```

and specifically consider the "calculate" expression used
```
"../two"
```
Since this reference does _not_ start with a `/` character, it is referred to as a *relative* reference. This means that when it is evaluated, instead of walking from the root node <data> we will walk from another origin.

All XPath References are followed based on their *Evaluation Context* which is the captured information about where the reference is being evaluated. This provides context for how an expression should be followed, including the anchor node, which is the node where walking should begin. In this case the anchor node in the expression's evaluation context is
```
/data/questions/one
```
which means that any relative steps to be taken will begin there.

The easiest way to think about relative paths is to take the current path from the evaluation context, and simply add all of the steps from the relative path on to the end, so we break down the current steps
```
/data/questions/one -> {data, questions, one}
```
and add the relative path steps
```
../two -> {.., two}
```
to get the final list of steps
```
{data, questions, one, .., two}
```
The procedure to follow when evaluating four of these steps (`data`, `questions`, `one`, and `two`) is clear from the first example: Take the current node and look for a child with that name. However, we haven't covered the special `..` step yet. We'll need to identify how this is used to understand the expression.

The `..` step is called the *parent* step. It instructs that instead of looking for a child of the node that we just walked to, that instead we should walk one step _backwards_ or "up" the heirarchy. Since all of the steps in our conceptual model are walking down the heirarchy, we can also simplify this process to say that the parent step _eliminates the previous step_ in the chain of steps.

So when processing our earlier example:
```
{data, questions, one, .., two}
```
We shift `..` over to the left to eliminate the step `one` and we are left with the steps
```
{data, questions, two}
```
and retrieve its value. 

### Self Steps

Another relative reference step is the self step, which is represented by a single `.` character, for example:
```
./two
```
The `.` character doesn't perform any steps when evaluated, but relative references which start with a `.` are evaluated in the same manner as those with parent steps, by appending their reference onto their context reference. So in the (invalid, example only) expression
```
<bind nodeset="/data/questions" calculate="./group"/>
```

The `./group` expression is evaluated in the same manner as a parent step, combining
```
{data, questions} 
```
and
```
{., group}
```
into 
```
{data, questions, ., group}
```
but instead of removing the previous step, the `.` step simply dissapears, to be
```
{data, questions, group}
```
One important note: _the actual `.` step itself is optional_, if a reference does not begin with anything other than text (IE: "`group/`" rather than "`/group/`" or "`../group/`") the reference is _evaluated as beginning with a relative "self" step. So the following two binds are equivalent:
```
<bind nodeset="/data/questions" calculate="./group"/>
<bind nodeset="/data/questions" calculate="group"/>
```
### Combined steps

XPath References are not restricted to one "parent" step. They can be chained as in the following calcualte example
```
<bind nodeset="/data/questions/group/value" calculate="../../other_group/two"/>
```
following our prevous process, we check the *Evaluation Context* for the current anchor for this expression, and its set of steps is
```
/data/questions/group/value -> {data, questions, group, value}
```
and the calculate expression's reference steps are 
```
../../other_group/two -> {.., .., other_group, two}
```
So we append the reference onto the current context to get the set of steps
```
{data, questions, group, value, .., .., other_group, two}
```
which we can collapse one parent step at a time
```
{data, questions, group, value, .., .., other_group, two}
{data, questions, group, .., other_group, two}
{data, questions, other_group, two}
```
and follow those steps to the final value

### Attribute References

TODO: But the gist is that attributes are always processed as children of their parent nodes.

## Nodesets and Predicate Expressions

### Nodesets: References to Multiple Instance Nodes

All of the examples to this point have presumed that the result of each expression (and each step) in an instance refers to a single node, and the result of each expression up to this point has been a single value, like the string `answer`. However, references can also be built which refer to more than one real node in the instance. In fact, each _step_ can refer to more than one real node, one real node, or zero nodes. The result of an XPath reference which does (or even can) refer to more than one node is called a *nodeset*. 

An example is the expression 
```
/data/areas/village
```
as evaluated against the instance
```
<data>
    <areas>
        <village>one</village>
        <village>two</village>
        <village>three</village>
    </areas>
</data>
```
which simultaneously refers to all three real `village` nodes in the instance (`one`, `two`, and `three`)

First, it is helpful to articulate how a nodeset result of a reference can be used. It's important to node, for instance, that an expression which is expected to produce a single value as a result (for example, a "calculate") cannot return a nodeset, since there's no unambiguous way to produce a single value from the nodeset. There are a number of places where nodesets are expected as a result, possibly the simplest example is certain XPath Functions whose argument is expected to be a nodeset. The "count" function, for instance, takes as its argument an XPath Reference which returns a nodeset, and it returns a number which is the count of those real nodes.

This could appear, for instance, as the expression
```
count(/data/areas/village)
```
which when evaluated against the instance example produces the value `3`.

### Nodesets: Processing

It is valuable when thinking about XPath References to seperate two concepts. The xpath reference that is being evaluated in its raw form (like `/data/areas/village` which could refer to 0, 1, or many nodes depending on the data) which exists independent of any real model or instance data, and specific references to _real_ nodes that exist in the instance. For simplicity we'll ocassionally describe a concrete node by a "qualified" reference which is not ambiguous. The easiest way to qualify the reference is by giving its position, relative to its parent, which we'll annotate with the position between brackets like `[1]`.

For example, the reference `/data[1]/areas[1]/village[2]` refers to the node <village> with the value "two" above. the steps break down to
```
{data[1], areas[1], village[2]}
```
where each [N] value essentially articulates "if there are multiple children of the current node with the same name, choose the Nth one.

When thinking about nodesets, you can consider the "result" of a nodeset expression as a collection of these real references, rather than as an abstract value. So the real result of the expression
```
/data/areas/village 
```
that is passed to the "count" function above is essentially the set of qualified references
```
/data[1]/areas[1]/village[1],
/data[1]/areas[1]/village[2],
/data[1]/areas[1]/village[3]
```
And the `count` function simply returns how many references it received when it evaluated the provided refrerence.

As mentioned above, the set of nodes included in a nodeset is _not_ limited to having more than one node on the final step. The same example expression 
```
/data/areas/village
```
evaluated against a different instance structure like
```
<data>
    <areas>
        <village>one</village>
        <village>two</village>
    </areas>
    <areas>
        <village>three</village>
        <village>four</village>
    </areas>
</data>
```
could produce the resultant nodeset
```
/data[1]/areas[1]/village[1],
/data[1]/areas[1]/village[2],
/data[1]/areas[2]/village[1],
/data[1]/areas[2]/village[2]
```
which contains multiple children at both the `areas` step and the `village` step. You can think of the linear step process example we've been using as walking through each step in order adding each valid set of children:

```
{(data), areas, village}
------------------------
/data[1]

{data, (areas), village}
------------------------
/data[1]/areas[1]
/data[1]/areas[2]

{data, areas, (village)}
------------------------
/data[1]/areas[1]/village[1]
/data[1]/areas[1]/village[2]
/data[1]/areas[2]/village[1]
/data[1]/areas[2]/village[2]
```


### Nodesets: Predicate Filters

Each step in an XPath Reference can also optionally filter the nodeset at each step, removing some elements from the set before moving to the next step. This powerful filtering allows XPath references to accomplish complex tasks such as querying datasets or providing different views into the same set of data. 

Examples in this section will refer to this instance structure
```
<data>
    <state id="ma">
        <city id="boston" island="no">
            <population>100</population>
        </city>
        <city id="somerville" island="no">
            <population>60</population>
        </city>
        <city id="cambridge" island="no">
            <population>50</population>
        </city>
    </state>
    <state id="ny>
        <city id="manhattan" island="yes">
            <population>100</population>
        </city>
        <city id="brooklyn" island="no">
            <population>90</population>
        </city>
        <city id="queens" island="no">
            <population>50</population>
        </city>
    </state>
</data>
```

Fundamentally, this filtering is performed by providing an expression which results in a true or false value (called a *predicate* expression) which is evaluated on each subreference before the next step is evaluated. Subreferences for which the expression evaluates to true will continue to be evaluated in the next steps, subreferences which do not will not be included in the next step.

Consider, for instance, wanting to query the example dataset for all cities in the set with a certain population. In XPath terms we can think of this by starting with a reference that returns the *nodeset* containing all cities (in this case, we'll say for simplicities sake that we will refer to a "city" by its id)
```
/data/state/city/@id
```
this nodeset resolves to the fully qualified references
```
/data[1]/state[1]/city[1]/@id
/data[1]/state[1]/city[2]/@id
/data[1]/state[1]/city[3]/@id
/data[1]/state[2]/city[1]/@id
/data[1]/state[2]/city[2]/@id
/data[1]/state[2]/city[3]/@id
```
Conceptually a filter expression can be thought of as _excluding_ some subset of these resolved nodes from the nodeset. If we wanted, to, say, only fetch cities whose population was greater than `80`, we need an expression which would evaluate to true for the nodes that we want to be included. In this case something like
```
population > 80
```

This expression is then added in brackets after the name of the step where it should be applied. In our case we are trying to filter out data at the `city` level, so we'll add it there to our ororiginal expression 
```
/data/state/city[population > 80]/@id
```
whose final nodeset evaluates to
```
/data[1]/state[1]/city[1]/@id
/data[1]/state[2]/city[1]/@id
/data[1]/state[2]/city[2]/@id
```

Note that the predicate path expression is evaluated _relative to the step itself_ (more on that later), so `population` is evaluated as in our original relative examples by appending it to the original path, so it is evaluated as the set of steps
```
{data, state, city, population}
```
Filters can be included at each level of evaluation. For instance, if you only wanted to evaluated the state of New York's (state id: `ny`) population, you can express that as 
```
/data/state[@id='ny']/city[population > 80]/@id
```
Additionally, predicates can be _stacked_ by including more than one true/false expression in brackets, so if you only wanted to includ the populations of cities which are on islands you could express that as
```
/data/state/city[@island = 'yes'][population > 80]/@id
```
### Nodesets: Predicate Resolution Process

In the previous example we glossed over one of the more complex aspects of evaluating filter expressions, which is how paths are resolved within a predicate expression. This is a topic which introduces a significant complexity and (although powerful) can be a source of significant errors and frustration if unclear.

Let's jump back to the raw picture of evaluating our basic predicate expression from the previous example
```
/data/state/city[population > 80]/@id
```
Using our mental model of evaluation, we can jump to the part of the process just before we are evaluating the predicate itself
```
{data, (state), city, @id}
------------------------
/data[1]/state[1]
/data[1]/state[2]
```

So we have resolved the subreference to the expansion of our `state` nodes and now want to begin evaluating the set of cities for the predicate `[population > 80]`.

There are multiple ways to think about this filtering, but for simplicity we can model each filter step as simply being included _in the set of steps itself_ as a _reduction_ rather than an inclusion, and then continue processing the steps in order. 
```
{data, (state), city, [population > 80], @id}
------------------------
/data[1]/state[1]
/data[1]/state[2]
```
So to process the expression, first, let's evaluate the `city` step itself:
```
{data, state, (city), [population > 80], @id}
------------------------
/data[1]/state[1]/city[1]
/data[1]/state[1]/city[2]
/data[1]/state[1]/city[3]
/data[1]/state[2]/city[1]
/data[1]/state[2]/city[2]
/data[1]/state[2]/city[3]
```
Which currently includes _all_ of our cities. Then the next step in our process is the filter step. Similarly to our previous examples, the step that we take is _relative_ to the _fully qualified_ node that we are evaluating, and it is evaluated against _each_ node currently in the nodeset. If the node passes, we will keep it, if not we will exclude it.
```
/data[1]/state[1]/city[1]
```
and evaluating our predicate expression _relative_ to that node. So we us the previous technique to "merge" the reference and arrive at the expession
```
/data[1]/state[1]/city[1]/population > 80
```
The 'population' resolves to `100`, so the predicate evaluates to true, and the node is retained. 

When we apply the predicate to the next value
```
/data[1]/state[1]/city[2]/population > 80
```

The 'population' resolves to `60`, so the predicate is false, and the node is removed from the nodeset. 

Once we've evaluated all nodes, the step is finished and we are left with
```
{data, state, city, ([population > 80]), @id}
------------------------
/data[1]/state[1]/city[1]
/data[1]/state[2]/city[1]
/data[1]/state[2]/city[2]
```
Note that the 'population' node/value is no longer relevant after the step is complete. It doesn't affect which node will be used to qualify child references in the future, the focus is still on the `city` nodes as it was at the end of the previous step. 

### Nodesets: Predicate Evaluation Context

In our earlier examples using relative references, the base of the relative reference was set by the evaluation context of where it was used, so in the bind
```
<bind nodeset="/data/group" relevant="../question"/>
```
The ``../question`` portion was appended to the group reference for evaluation. In our predicate examples the relative expressions have worked differently, so in the example:
 
```
<bind nodeset="/data/group" relevant="count(/data/state/city[./population > /data/minimum_population])"/>
```
We need to provide a context for the provided `population` node (the self step is included here for clarity, but it is equivalent to `[population`). Why is it not the context `/data/group`?

When a predicate is evaluated, a new Evaluation Context is created which is anchored to the real instance node which is being tested for inclusion in the nodeset. So in our example here, when we are at the evaluation point 

```
Evaluation Context: /data[1]/group[1]

{data, state, (city), [population > /data/minimum_population], @id}
------------------------
/data[1]/state[1]/city[1]
/data[1]/state[1]/city[2]
/data[1]/state[1]/city[3]
/data[1]/state[2]/city[1]
/data[1]/state[2]/city[2]
/data[1]/state[2]/city[3]
```

For each child We essentially begin an entirely new frame of evaluation:

```
Evaluation Context: /data[1]/state[1]/city[1]

{., population}
------------------------

{data, minimum_population}
------------------------

```

and we evaluate each reference from there

```
Evaluation Context: /data[1]/state[1]/city[1]

{data, state, city, population}
------------------------
/data[1]/state[1]/city[1]/population[1]

{data, minimum_population}
------------------------
/data[1]/minimum_population[1]

```

### Nodesets: Context Steps


This can cause issues when the original evaluation context was important for the evaluation! For example, imagine a `<repeat>` which asks the user to proviude a minimum population, and counts for them the number of matching cities.
```
...
    <repeated>
        <minimum_population>40</minimum_population>
        <matches/>
    </repeated>
    <repeated>
        <minimum_population>70</minimum_population>
        <matches/>
    </repeated>
</data>
```
We could attempt to encode this as
```
<bind nodeset="/data/repeated/matches" calculate="count(/data/state/city[population > minimum_population])"/>
```
But problems become apparent when we jump into the evaluation, starting when the predicate is about to be evaluated for the specific `repeated` instance
```
Evaluation Context: /data[1]/repeated[1]/matches[1]

{data, state, (city), [population > minimum_populaiton]}
------------------------
/data[1]/state[1]/city[1]
/data[1]/state[1]/city[2]
/data[1]/state[1]/city[3]
/data[1]/state[2]/city[1]
/data[1]/state[2]/city[2]
/data[1]/state[2]/city[3]
```
and we jump into the new frame

```
Evaluation Context: /data[1]/state[1]/city[1]

{., population}
------------------------

{., minimum_population}
------------------------

```

Since both of our elements now have the same relative context
```
Evaluation Context: /data[1]/state[1]/city[1]

{data[1], state[1], city[1], population}
------------------------

{data[1], state[1], city[1], minimum_population}
------------------------
```

Furthermore, we can't fix this simply by expressing our bind with an absolute bind 

```
<bind nodeset="/data/repeated/matches" calculate="count(/data/state/city[population > /data/repeated/minimum_population])"/>
```

Because when we arrive at the new frame our expressions will evaluate to the full expansion of the (now unqualified) absolute reference

```
Evaluation Context: /data[1]/state[1]/city[1]

{data[1], state[1], city[1], population}
------------------------
/data[1]/state[1]/city[1]/population[1]

{data, repeated, minimum_population}
------------------------
/data[1]/repeated[1]/minimum_population[1]
/data[1]/repeated[2]/minimum_population[1]
```

The solution to this issue is another type of XPath reference step, which is expressed as a method `current()`. When used as the beginning of an xpath expression, `current()` recovers the evaluation context of the whole xpath expression being evaluated, and uses it as the new relative root. So in the final form

```
<bind nodeset="/data/repeated/matches" calculate="count(/data/state/city[population > current()/../minimum_population])"/>
```

We can think of `current()` as being replaced by the instance node where the original `calculate` expression is being evaluated

```
"Current" Evaluation Context: /data[1]/repeated[1]/matches[1]
Evaluation Context: /data[1]/state[1]/city[1]

{., population}
------------------------

{current(), .., minimum_population}
------------------------

```

and we can replace it with that in our step model
```
"Current" Evaluation Context: /data[1]/repeated[1]/matches[1]
Evaluation Context: /data[1]/state[1]/city[1]

{data[1], state[1], city[1], population}
------------------------

{data[1], repeated[1], matches[1], .., minimum_population}
------------------------
```
and evaluate relative steps from there as usual
```
"Current" Evaluation Context: /data[1]/repeated[1]/matches[1]
Evaluation Context: /data[1]/state[1]/city[1]

{data[1], state[1], city[1], population}
------------------------
/data[1]/state[1]/city[1]/population[1]

{data[1], repeated[1], minimum_population}
------------------------
/data[1]/repeated[1]/minimum_population[1]

```



