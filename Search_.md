# Search

Each element in the system contains certain information that allows it [to be uniquely identified](/Element_identification.md) among other elements of the system. However, providing all the information about the element in each place it is used is rather cumbersome, so the platform has a special *search* algorithm, which allows you to find the desired element with only part of the information about it (for example, only a short [name](/Naming.md) and the [module](/Modules.md) which uses the item you are searching for).

## Search steps[​](#search-steps "Direct link to Search steps")

In general, a search algorithm consists of one or more *search steps*. The steps are executed one after another so that if the required element is not found in the first step, the second step is executed, then the next and so on until either the required element is found or the steps are completed (in the latter case, the platform will throw an error that the element was not found).

Each search step, in turn, consists of several substeps:

* *Step conditions* - a set of conditions, each of which must be met in order for the step to make sense at all. This check is done before any elements of the system are examined, and depends entirely on the context of the call.
* *Selection conditions* - a set of conditions, each of which must be met for any element that is potentially the required element. In this step, the elements are independent of each other, and the result of this step is a selected *set of candidates*, to be the required element.
* *Selection operations* - a list of operations each of which filters a set of candidates, depending on which of the candidates in this set is potentially "better" (that is, with a higher probability) suited for the role of the required element.

If, after performing the last selection operation, there remains:

* exactly one element - it is considered to be the required element.
* more than one element - the platform will throw an error that it is not possible to unambiguously determine the required element
* zero elements - the platform will either go to the next search step (if one exists) or it will throw an error that the element was not found.

Below are the steps, conditions and operations of the search algorithm, depending on the type of the required element:

| Element type                                                                                                                                                                                                              | Search step   | Step conditions                                                                                                | Selection conditions                                                                                                                                                                                                                                                                                                                                                                                                                 | Selection operations                                                                                                                                                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Modules](/Modules.md)                                                                                                                                                                                                    |               |                                                                                                                | - Name equals[...](#name)                                                                                                                                                                                                                                                                                                                                                                                                            |                                                                                                                                                                                                                                                                                                    |
| [Forms](/Forms.md), [Classes](/User_classes.md), [Navigator Elements](/Navigator.md), [Property and action groups](/Groups_of_properties_and_actions.md) , [Tables](/Tables.md), [Navigator Design](/Navigator_design.md) |               |                                                                                                                | - Name matches[...](#name)<br />- Located in the current module or one of its dependencies[...](#module)<br />- Declared above (for elements of the module in which the search is performed)[...](#declared)<br />- Located in specified namespace (if explicitly specified)[...](#namespace)                                                                                                                                        | - Selection of a priority namespace (if the namespace is not explicitly specified)[...](#priority)                                                                                                                                                                                                 |
| [Metacodes](/Metaprogramming.md)                                                                                                                                                                                          |               |                                                                                                                | - Name matches[...](#name)<br />- Located in the current module or one of its dependencies[...](#module)<br />- Declared above (for elements of the module in which the search is performed)[...](#declared)<br />- Located in specified namespace (if explicitly specified)[...](#namespace)<br />- Number of parameters matches[...](#metacode)                                                                                    | - Selection of a priority namespace (if the namespace is not explicitly specified)[...](#priority)                                                                                                                                                                                                 |
| [Properties](/Properties.md), [Actions](/Actions.md)                                                                                                                                                                      | Local         | - Search for property inside action[...](#locals)<br />- Namespace not specified explicitly[...](#nonamespace) | - Name matches[...](#name)<br />- Located upper in the stack[...](#stack)<br />- Parameters classes match[...](#direct)                                                                                                                                                                                                                                                                                                              | - Selection of more specific classes of parameters[...](#concrete)                                                                                                                                                                                                                                 |
|                                                                                                                                                                                                                           | Local common  | - Search for property inside action[...](#locals)<br />- Namespace not specified explicitly[...](#nonamespace) | - Name matches[...](#name)<br />- Located upper in the stack[...](#stack)<br />- Parameters classes intersect[...](#indirect)                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                                    |
|                                                                                                                                                                                                                           | Global        |                                                                                                                | - Name matches[...](#name)<br />- Located in the current module or one of its dependencies[...](#module)<br />- Declared above (for elements of the module in which the search is performed)[...](#declared)<br />- Located in specified namespace (if explicitly specified)[...](#namespace)<br />- Parameters classes match[...](#direct)<br />- Abstract property (if an abstract property is being searched for)[...](#abstract) | - Selection of a priority namespace (if the namespace is not explicitly specified)[...](#priority)<br />- Selection of non-matching classes of parameters (if an abstract property is being searched for)[...](#notequals)<br />- Selection of more specific classes of parameters[...](#concrete) |
|                                                                                                                                                                                                                           | Global common | - Not searching for an abstract property[...](#notabstract)                                                    | - Name matches[...](#name)<br />- Located in the current module or one of its dependencies[...](#module)<br />- Declared above (for elements of the module in which the search is performed)[...](#declared)<br />- Located in specified namespace (if explicitly specified)[...](#namespace)<br />- Parameters classes intersect[...](#indirect)                                                                                    | - Selection of a priority namespace (if the namespace is not explicitly specified)[...](#priority)                                                                                                                                                                                                 |

Description of steps, conditions and operations of the search algorithm:

### Name matches[​](#name "Direct link to Name matches")

The name of the candidate matches the search name (must always be specified explicitly when searching). The comparison is case-sensitive (i.e. `aA != AA`).

### Located in the current module or one of its dependencies[​](#module "Direct link to Located in the current module or one of its dependencies")

The module in which the search is performed is the candidate's module or [depends on](/Modules.md#depends) it, directly or through other modules. The set of these modules is determined solely by the dependency graph and does not depend on module initialization order.

### Declared above (for elements of the module in which the search is performed)[​](#declared "Direct link to Declared above (for elements of the module in which the search is performed)")

A module is read from top to bottom, so an element of the module in which the search is performed is a candidate only if its declaration is located above the point of use. Classes and tables are read before the rest of the module: any statement other than a class declaration, a class extension or a table declaration can refer to a class or table declared anywhere in the module.

### Located in specified namespace (if explicitly specified)[​](#namespace "Direct link to Located in specified namespace (if explicitly specified)")

[Namespace](/Naming.md#namespace) of the candidate equals the namespace of the search (if this namespace is specified explicitly).

### Selection of a priority namespace (if the namespace is not explicitly specified)[​](#priority "Direct link to Selection of a priority namespace (if the namespace is not explicitly specified)")

If the current set contains candidates from the namespace in which the search is performed, all other candidates are deleted from the set of candidates, and the selection operation is completed. If not, a similar action is repeated for *priority* namespaces of the module in which the search is being performed (in the order in which these priority namespaces were set). If nothing is found for them either, the set of candidates remains unchanged.

This selection comes before the [selection of more specific classes of parameters](#concrete): a candidate of the current namespace whose parameter classes merely match the call — an abstract property declared for a base class, for instance — wins over a property of another namespace declared for the class of the argument itself, and the reference binds to it with no diagnostic (an abstract property with no implementation for that class then returns `NULL`). The example of module `ResolveC` below shows the selection between `ResolveA.f[A]` and `ResolveB.f[B]`.

### Number of parameters matches[​](#metacode "Direct link to Number of parameters matches")

The number of parameters of the candidate is equal to the number of parameters of the call.

### Search for property inside action[​](#locals "Direct link to Search for property inside action")

This step is only executed to search for a property, and only if this search is inside some action (and not, for example, in a form declaration).

### Namespace not specified explicitly[​](#nonamespace "Direct link to Namespace not specified explicitly")

This step is only executed if no search namespace is specified.

### Located upper in the stack[​](#stack "Direct link to Located upper in the stack")

The candidate is a [local property](/Data_properties_DATA.md#local) and:

* is declared inside an operator of a [sequence](/Sequence.md) that executes an action that refers to the required element.
* is declared earlier than the action that directly refers to the required element.

### Suitable classes of parameters[​](#direct "Direct link to Suitable classes of parameters")

[Classes of call parameters](#call) [match](#directclasses) [the classes of the candidate's parameters](#decl) or classes of the referring parameters are unknown.

### Classes of parameters intersect[​](#indirect "Direct link to Classes of parameters intersect")

[Classes of the referring parameters](#call) [intersect](#indirectclasses) with [classes of the candidate's parameters](#decl). This selection condition is used in the *Local common* step (right after *Local* and before *Global*, only when [searching for a property inside an action](#locals) with [no namespace explicitly specified](#nonamespace)) and the *Global common* step (after *Global*, when [not searching for an abstract property](#notabstract)). Neither step performs the [selection of more specific classes of parameters](#concrete).

### Selection of more specific classes of parameters[​](#concrete "Direct link to Selection of more specific classes of parameters")

If the set of candidates includes properties `A` and `B` such that `A`'s parameter classes match `B`'s, then property `B` is removed from the set of candidates.

Same-named properties (actions) with different parameter classes are distinct system elements, and the choice among them is made statically at the point of the call from the [parameter classes determined there](#call), not from an object's actual class at runtime. Specifying a narrower parameter class therefore changes the call's parameter classes and selects a more specific same-named property (action) if one is among the candidates.

When a call parameter's class is unknown (`?`), it [matches](#directclasses) any parameter class of a candidate: such a call is unambiguous while only one candidate remains across all modules the current module [depends on](#module) (taking [priority namespaces](#priority) into account), whereas adding a dependency anywhere in the chain can bring in another candidate and make the call in an unchanged module ambiguous.

### Not searching for an abstract property[​](#notabstract "Direct link to Not searching for an abstract property")

This step is not executed if a property (action) is searched in the [extension](/Property_extension.md) operator of the property (action), and the searched property is an extensible (abstract) property (when searching for properties in the right one part of extension operator implementation the common search mechanism is used).

### Abstract property (if an abstract property is being searched for)[​](#abstract "Direct link to Abstract property (if an abstract property is being searched for)")

The candidate is an [abstract](/Property_extension.md) property (action).

### Selection of non-matching classes of parameters (if an abstract property is being searched for)[​](#notequals "Direct link to Selection of non-matching classes of parameters (if an abstract property is being searched for)")

If:

* the search is for an abstract property (action)
* the referring parameter classes are not explicitly specified
* the set of candidates includes properties (actions) whose parameter classes are equal to the classes of the call's parameters
* the set of candidates includes properties (actions) whose parameter classes are not equal to the classes of the call's parameters

Then: properties (actions) from the third section are deleted from the set of candidates (i.e., those for which the parameter classes are equal to the classes of the referring parameters)

### Additional operations to search for properties / actions[​](#additional-operations-to-search-for-properties--actions "Direct link to Additional operations to search for properties / actions")

#### Matching parameter classes[​](#directclasses "Direct link to Matching parameter classes")

Let's say that the classes of parameters `(A1, ..., An)` *match* the classes of parameters `(B1, ..., Bm)` if:

* `n = m`, i.e. the number of parameters is the same

* for each parameter `i`, one of the following is true:

  <!-- -->

  * `Ai` is unknown (equal to `?`)
  * `Bi` is unknown (equal to `?`)
  * `Ai` [inherits](/User_classes.md#inheritance) from `Bi` (more specifically, the set of descendant classes of `Bi` includes the set of descendant classes of `Ai`)

#### Intersection of parameter classes[​](#indirectclasses "Direct link to Intersection of parameter classes")

Let's say that the classes of parameters `(A1, ..., An)` *intersect with* the classes of parameters `(B1, ..., Bm)` if:

* `n = m`, i.e. the number of parameters is the same

* for each parameter `i`, one of the following is true:

  <!-- -->

  * `Ai` is unknown (equal to `?`)
  * `Bi` is unknown (equal to `?`)
  * `Ai` and `Bi` have a common descendant (more specifically, the set of descendant classes of `Bi` intersects with the set of descendant classes of `Ai`)

Intersection applies only in the *Local common* and *Global common* steps (after the corresponding [matching](#directclasses) step, see [classes of parameters intersect](#indirect)): this is how a call whose argument has a base class binds to a property or action declared for a descendant class when no matching candidate is found. The call itself adds no class check or cast on the argument: for an argument outside the candidate's parameter class, the result is determined by the bound property or action itself (for example, a [primary property](/Data_properties_DATA.md) returns `NULL`, see [property parameter classes](/Properties.md#type)).

#### Defining the classes of the referring parameters[​](#call "Direct link to Defining the classes of the referring parameters")

When a call is made a property (action), if the parameter classes are not explicitly set, the platform tries to automatically determine them from the reference context. The following is an (incomplete) list of possible contexts, and how the platform determines the referring parameter classes in these cases:

| Context                                      | Call parameter classes                                                                                   |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Composition / Call                           | Classes of the values of argument properties                                                             |
| Use on the form                              | Classes of objects taken by the required property/action                                                 |
| Add actions to the navigator                 | Empty list                                                                                               |
| Results of input, external access            | Empty list                                                                                               |
| Simple partitioning                          | Classes of the values of group properties (`BY` block)                                                   |
| Nested local properties in session operators | Unknown                                                                                                  |
| Data import                                  | If a list of values is imported (`LIST`), the empty list, otherwise a list of a single `INTEGER` element |

#### Determining parameter classes of a property (action)[​](#decl "Direct link to Determining parameter classes of a property (action)")

If the parameter classes of a property (action) are not explicitly specified, the platform tries to automatically determine them from the property (action) implementation. The following is an (incomplete) list of possible implementations, and how the platform determines property (action) parameter classes in these cases:

| Context                       | Call parameter classes                                                                                                                                                                                        |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Calculated properties         | Classes of the parameters (in the order of their use)                                                                                                                                                         |
| Primary, Abstract             | Classes are specified explicitly in the operator itself                                                                                                                                                       |
| Formula, Internal Call        | The classes can be specified explicitly in the operator itself; if not specified, all parameter classes are considered unknown (`?`) and the number is determined by the specifics of the particular operator |
| Grouping                      | Classes of the values of group properties (`BY` block)                                                                                                                                                        |
| Operations with object groups | Classes of objects belonging to the used objects group                                                                                                                                                        |

## Examples[​](#examples "Direct link to Examples")

```
MODULE ResolveA;

CLASS A;
CLASS B : A;
CLASS C : B;

f = DATA INTEGER (A);
f = DATA INTEGER (C);

META defineSmth(prm1)
    x = DATA INTEGER (prm1);
END

META defineSmth(prm1, prm2)
    x = DATA INTEGER (prm1, prm2);
END
```

```
MODULE ResolveB;

REQUIRE ResolveA;

g(C c) = f(c); // ResolveB.f[B] is declared below and is not a candidate yet - will find the declaration in ResolveA - ResolveA.f[C]

f = DATA INTEGER (B);

h(C c) = f(c); // will find the upper declaration - ResolveB.f[B]
j(C c) = ResolveA.f(c); // will find the declaration in ResolveA - ResolveA.f[C]
z(C c) = f[A](c); // will find the declaration in ResolveA - ResolveA.f[A]

test(C c, A a) {
    LOCAL f = INTEGER (B);

    f(c) <- 1; // will find the upper declaration - f[B]
    MESSAGE f(a); // in Local common (A and B intersect), will find local f[B] before global ResolveA.f[A]
    ResolveB.f(c) <- 1; // will find the upper declaration in ResolveB - ResolveB.f[B]
}
```

```
MODULE ResolveC;

REQUIRE ResolveB, ResolveA;

NAMESPACE ResolveA;

x(B b) = f(b); // will find the declaration in ResolveA - ResolveA.f[A]
y(B b) = ResolveB.f(b); // will find the declaration in ResolveA - ResolveB.f[B]

@defineSmth(A, B); // will find the declaration in ResolveA - ResolveA.defineSmth(prm1, prm2)
```
