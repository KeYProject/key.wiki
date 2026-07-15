**Abstract.** The following note describes the discovered divergences in syntax and behavior between KeY-3.0.0 and its predecessor. While we try our best, breaking changes were inevitable. This note should help you, as a KeY user, to carry your existing proofs to major version 3. In the core, we migrated the whole Java processing from RecodeR (✝ 2012) to the [key-javaparser fork](https://github.com/wadoon/key-javaparser) of the [JavaParser project](https://github.com/javaparser/javaparser).

## Naming of contracts in proof obligations

You may encounter exceptions of the kind

```
java.lang.IllegalStateException: Contract not found: BinarySearch[BinarySearch::$search([I,int)].JML normal_behavior operation contract.0
```

The renaming of fields and methods has also impacted the contract naming. There are two main patterns:

1. Synthetic variables, like `<created>` or `<inv>`, have been renamed. They start now with a dollar sign `$` and do not use the angle brackets. This prepares the use of polymorphic sorts, and generics within JavaDL. 

```diff
 \proofObligation {
-       "contract": "simple_evoting.Server[java.lang.Object::<inv>()].JML accessible clause.0",
+       "contract": "simple_evoting.Server[java.lang.Object::$inv()].JML accessible clause.0",
        "class": "de.uka.ilkd.key.proof.init.DependencyContractPO",
  }
```

2. Contract names for user declared methods have no longer a leading `$` sign as that symbol is now reserved for synthetic entities like invariants:

```diff
 \proofObligation {
-       "contract": "passwordfile.SecurePasswordFile[passwordfile.SecurePasswordFile::$userIndex()].JML accessible clause.0",
+       "contract": "passwordfile.SecurePasswordFile[passwordfile.SecurePasswordFile::userIndex()].JML accessible clause.0",
        "class": "de.uka.ilkd.key.proof.init.DependencyContractPO",
  }
```


**Suggestion:** Try to add `$` as a prefix to synthetic field names, while removing the angle brackerts. In case of method names, remove the leading `$` sign.

## Naming of fields

| Kind | Description | KeY 2.x Syntax | KeY 3.0 Syntax |
|------|-------------|----------------|----------------|
| Regular field  | Field `f` declared <br> in `package.A` | `package.A::$f` | `package.A::#f` |
| Implicit field | Field `created` in <br> `java.lang.Object` | `java.lang.Object::<created>` | `java.lang.Object::$created` |
| Instance Invariant | - | `java.lang.Object::<inv>` | `java.lang.Object::$inv` |
| Static Invariant | - | `java.lang.Object::<$inv>` | `java.lang.Object::$staticInv` |
| Free instance invariant | - | `java.lang.Object::<inv_free>` | `java.lang.Object::$inv_free` |
| Free static invariant | - | `java.lang.Object::<$inv_free>` | ```java.lang.Object::$staticInv_free``` |

## Parametric Sort, Predicates, and Functions

KeY 3.0 supports parametric sorts, datatypes, predicates, and functions. This replaces the previous solution of sort depending function with a more general approach. As a consequence, the syntax for functions like `cast`, `select`, and `instance` has changed. The table below lists some of the examples in the old and new syntax.

| Kind | KeY 2.x Syntax | KeY 3.0 Syntax |
|------|----------------|----------------|
| Select | `boolean::select(h, o, f)` | `select<[boolean]>(h, o, f)` |
| Instance of | `T::instance(o)` | `instance<[T]>(o)` |
| Cast | `int::cast(t)` | `cast<[int]>(t)` |

In general, wherever you had a function containing a `T::`, replace it with a generic parameter `<[T]>`.

## Saved proofs

Saved proofs contain every rule application together with the instantiation of their schema variables. If instantiations were not found by matching (find or assumes), but externally provided by a user or the proof search strategies, then the instantiation is given as a parseable string and may contain the (implicit) field and method naming conventions from KeY 2.x or the no longer supported sort depending function syntax. In this case, open the `.proof` file and edit the corresponding rule instantiation to use the new naming scheme.

```diff
- (rule "allLeft" (formula "22") (inst "t=int::select(heap, IntOpt::final(null, IntOpt::$NONE), IntOpt::$value)"))
+ (rule "allLeft" (formula "22") (inst "t=select<[int]>(heap, IntOpt::final(null, IntOpt::#NONE), IntOpt::#value)"))
```

A good try is `s/::$/::#/g`.

## More restricted JML

With the new Java parser framework, we implemented a new JML parsing strategy with stricter JML annotation placement requirements.
A major problem of JML parsing is the assigning of JML entities to the appropiate Java AST nodes. Old framework misued comments for tracking JML annotations. In the new framework, we decided for a more robust approach which led to some restrictions.

First of all, JML annotations are a known token type in our Java Parser. This means, that `/*@ ... */` is not a comment anymore. It is recognized as a `JML_DOC` token. Such tokens are expected on certain positions:

1. Top-level in compilation units, where types are declared.
2. Inside of classes where the fields, methods,... are declared. 
3. On places where a statement could appear. 
4. In modifier lists, e.g., on classes, local declaration, methods, ...

This forbids JML annotation in certain positions, but also leads to more deterministic behavior and a simpler node attachement. 
The position of JML annotation is now tracked by the grammar.

Following differences can be observed:

### Modifiers

The following previously allowed notation is not allowed anymore: 

```java
   public void /*@ helper */ m() { ... }
```
Now, modifiers such as `helper`, `pure`, etc. need to be written before the return type:

```java
   public /*@ helper */ void m() { ... }
```

### JML annotation are statements

A chunk of JML annotations is a statement, and is treated as such. Following Java-JML is invalid:

```java
if( cond ) 
  /*@ assert cond; */
  print("cond is true");
else 
  print("cond is false");
```
As `/*@ assert cond; */` is treated as a statement, the next print-statement is not considered in the `then`-block. Hence, the else is dangling. The parser sees the following:

```java
if( cond ) {   /*@ assert cond; */ }
print("cond is true");
else 
  print("cond is false");
```

Use braces to make things clear!

```java
if( cond ) {   /*@ assert cond; */ print("cond is true"); }
else       {   print("cond is false");   }
```

This situation happens on `if`-statement and loops, but also on labeled statements:

```java
k: /*@ loop_invariant true; */
   while(true) ; 
```
The invariant annotation is the inner statement of the labeled statement; therefore, the label is not assigned to the loop. 
In this case, putting braces around the statement that is labeled changes the semantics. The solution: the loop annotation goes before the labels.

```java
/*@ loop_invariant true; */
k: while(true) ; 
```

### Known Issue: Class modifiers

We are aware of the following bug in the parser: Class modifiers (`pure`, `strictly_pure`, `nullable_by_default`) on package-private classes lead to the abortion of parsing silently. For example, the `pure`-modifier in

```Java
/*@ pure @*/  class A { ... }
```

causes this effect. As a workaround: Do not use class-level JML modifiers for package-private classes, but either attach a modifier local to the relevant methods/fields etc. or if possible, use a Java modifier on this class like `public`, `protected`, `private`, `final`, ...
The following works:

```Java
public /*@ pure @*/ class A { ... }
```






