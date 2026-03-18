**Abstract.** The following note describes the discovered divergences in syntax and behavior between KeY-3.0.0 and its predecessor. While we try our best, breaking changes were inevitable. This note should help you, as a KeY user, to carry your existing proofs to major version 3. In the core, we migrated the whole Java processing from RecodeR (✝ 2012) to the [key-javaparser fork](https://github.com/wadoon/key-javaparser) of the [JavaParser project](https://github.com/javaparser/javaparser).

## Naming of contracts in proof obligations

You may encounter exceptions of the kind

```
java.lang.IllegalStateException: Contract not found: BinarySearch[BinarySearch::$search([I,int)].JML normal_behavior operation contract.0
```

The renaming of fields and methods has also impacted the contract naming. There are two main patterns:

```diff
 \proofObligation {
-       "contract": "simple_evoting.Server[java.lang.Object::<inv>()].JML accessible clause.0",
+       "contract": "simple_evoting.Server[java.lang.Object::<$inv>()].JML accessible clause.0",
        "class": "de.uka.ilkd.key.proof.init.DependencyContractPO",
  }
```

Synthetic variables, like `<created>` or `<inv>`, had been rename. They are now starting with a dollar sign `$` and do not use the angle brackets. This prepares the use of polymorphic sorts, and generics within JavaDL. 

> weigl: Why is it `<$inv>`?

```diff
 \proofObligation {
-       "contract": "passwordfile.SecurePasswordFile[passwordfile.SecurePasswordFile::$userIndex()].JML accessible clause.0",
+       "contract": "passwordfile.SecurePasswordFile[passwordfile.SecurePasswordFile::userIndex()].JML accessible clause.0",
        "class": "de.uka.ilkd.key.proof.init.DependencyContractPO",
  }
```

**TODO** 

**Suggestion:** Try to add a dollar `$` as a prefix to the field or method names. 

## Naming of fields

The naming of scheme of fields has changed. Given a field **f** declared in class **package.A**:
* KeY 2.x syntax: `package.A::$f`
* KeY 3.0 syntax: `package.A::f`

In case of an implicit field like `created` which is declared in class **java.lang.Object**:
* KeY 2.x syntax: `java.lang.Object::<created>`
* KeY 3.0 syntax: `java.lang.Object::$created`

A special case are invariants (and free invariants):
* KeY 2.x syntax: `package.A::<inv>` (instance invariant) and `package.A::<$inv>` static invariant
* KeY 3.0 syntax: `package.A::<$inv>` (instance invariant) and `package.A::<$staticInv>` static invariant  

Free invariants:
* KeY 2.x syntax: `package.A::<inv_free>` (free instance invariant) and `package.A::<$inv_free>` free static invariant
* KeY 3.0 syntax: `package.A::<$inv_free>` (free instance invariant) and `package.A::<$staticInv_free>` free static invariant  

**TODO**: Should we change the syntax for KeY 3.0 to `package.A::$inv` (instance invariant) and `package.A::$staticInv` static invariant?

## Saved proofs

Saved proofs contain every rule application together with the instantiation of their schema variables. If instantiations were not found by matching (find or assumes), but externally provided by a user or the proof search strategies, then the instantiation is given as a parseable string and may contain the (implicit) field and method naming conventions from KeY 2.x. In this case, open the `.proof` file and edit the corresponding rule instantiation to use the new naming scheme.

```diff
- (rule "allLeft" (formula "22") (inst "t=int::select(heap, IntOpt::final(null, IntOpt::$NONE), IntOpt::$value)"))
+ (rule "allLeft" (formula "22") (inst "t=int::select(heap, IntOpt::final(null, IntOpt::#NONE), IntOpt::#value)"))
```

## More restricted JML

With the new Java parser framework some (stricter) JML annotation requirements are required.

### Stricter Position Requirements 

* No modifier after return type or method name!

### Known Issues

Class modifiers (`pure`, `strictly_pure`, `nullable_by_default`) on package-private classes are ignored, for example the pure in
```Java
/*@ pure @*/  class A { ... }
```
does not have any effect. 

*Workaround*: Do not use class level JML modifiers for package-private classes, but either attach modifier local to the relevant methods/fields etc. or if possible, make class `public`, `protected`

```Java
public /*@ pure @*/ class A { ... }
```






