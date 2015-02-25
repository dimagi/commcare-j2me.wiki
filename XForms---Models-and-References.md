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

Since the reference _begins_ with the slash character `/ the reference is always walked beginning at the very root of the instance, and the set of steps to be taken is broken out to `{data, questions, one}`. To evaluate the expression we look at the next step to be taken `{(data), questions, one}`, and treat that as the walking node. Then we look at the next step {data, (questions), one} and look for a child of the walking node with that name. Once we find one, we repeat the process with the next step until we find the final node {data, questions, (one)} and return its value, which is "answer".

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

All XPath References are followed based on their *Evaluation Context*. This provides context for how an expression should be followed, including the *current* node, which is the node where walking should begin. In this case the current node in the expression's evaluation context is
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

### Stacked Complex Steps

XPath References are not restricted to one "parent" step. They can be chained as in the following calcualte example
```
<bind nodeset="/data/questions/group/value" calculate="../../other_group/two"/>
```
following our prevous process, we check the *Evaluation Context* for the current basis for this expression, and its set of steps is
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

{data[1], areas[1], village[2]}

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

Each step in an XPath Reference can also optionally filter the nodeset resulting from its evaluation to remove some elements from the set. This is done by providing an expression which results in a true or false value (called a *predicate* expression) which is evaluated on each subreference before the next step is evaluated. Subreferences for which the expression evaluates to true will continue to be evaluated in the next steps, subreferences which do not will not be included in the next step.

Examples in this section will refer to this instance structure
```
<data>
    <state id="ma">
        <city id="boston">
            <population>100</population>
        </city>
    </state>
    <state id="ny>
        <village>three</village>
        <village>four</village>
    </areas>
</data>
```

