## Current Guidelines

These should be followed with minimal exception for this stage of development.
- Retain any data structure sizes given in the name
- Retain any offset given in the name
- Ensure you understand the context of the code and what it does
- Provide naming to best Java / OOP / coding style conventions
- Ensure the naming is accurate to the purpose and context of the code
- Ensure the refactor applies to all instances of the name

Since the decompilation is still ongoing, retaining decompilation data like memory addresses, offsets, and sizes of data structures aids in the two-way investigations still required daily.

## Decompilation Conventions

The decompilation code generates classes, methods, and properties with the following conventions

```[InformedName][Size][Offset]```


```[InformedName]_[MEMADDR/IDENTIFIER]```

Examples include...

```BattleStruct18cb0```

```BattleStruct18cb0.AdditionStruct100 _38```

```_1f8003f4```

```FUN_800c8624```

## Annotated methods

Annotated methods do not need to retain the memory address.

Example

```
@Method(0x800c772cL)
public static void FUN_800c772c() {
  //what you will see
}
```

Can be simply renamed to...

```
@Method(0x800c772cL)
public static void battleInitiateAndPreload() {
  //this is preferred
}
```

NOT
```
@Method(0x800c772cL)
public static void battleInitiateAndPreload_800c772c() {
  //this is unnecessary if the annotation IS present
}
```

## Renaming a class type
When renaming or providing a name for a class ensure to retain the size and offset of the name as follows.

```
public class BattleStruct18cb0 {
  //code
}
```

becomes...

```
public class BattlePreloadEntities_18cb0 {
  //code
}
```

Notice we spent the time to determine what the type represents contextually and its purpose. This was combined into a relevant name.

Note it was originally known that the class was related to Battle. This contextual prefix was carried along as it scopes the name of the type.

## Renaming Properties

```
public class BattlePreloadEntities_18cb0 {
  public final AdditionStruct100[] _38 = new AdditionStruct100[0x100];
}
```
Notice the type and the given name both include distinct information.

We would rename this to...
```
public class BattlePreloadEntities_18cb0 {
  public final AdditionHits_100[] additionHits_38 = new AdditionHits_100[0x100];
}
```

## Renaming instanced or initialized objects
We retain the original name as a suffix if it contains possible decompilation contextual information.

```
_1f8003f4 = new BattleStruct18cb0();
...
...
...
final BattlePreloadedEntities s2 = _1f8003f4;
```

```
battlePreloadedEntities_1f8003f4 = new BattlePreloadedEntities();
...
...
...
final BattlePreloadedEntities s2 = battlePreloadedEntities_1f8003f4;
```

It is by convention the initialized object reuses its type name. This is recommended for objects that are generally unique in their scope or lifetime as they are often reused distinctly and globally throughout the codebase (by being declared statically or globally elsewhere). _1f8003f4 follows this concept.

If the object is limited in scope to a specific method (like s2 above), static or otherwise, or is often seen being initialized more than once, specific contextual naming is preferred. An example would be...

```
final BattlePreloadedEntities_18cb0.AdditionHits_100 character = battlePreloadedEntities_1f8003f4.additionHits_38[charSlot];
final BattlePreloadedEntities_18cb0.AdditionHits_100 dragoon = battlePreloadedEntities_1f8003f4.additionHits_38[charSlot + 3];
```

becomes...

```
final BattlePreloadedEntities_18cb0.AdditionHits_100 activeAdditionHits = battlePreloadedEntities_1f8003f4.additionHits_38[charSlot];
final BattlePreloadedEntities_18cb0.AdditionHits_100 activeDragoonAdditionHits = battlePreloadedEntities_1f8003f4.additionHits_38[charSlot + 3];
```

In this situation the two variables are limited in scope to the method, are not variables from outside the method, and have very specific contextual meaning in the method. Thus, they can be renamed to their more relevant naming schemes sans any decompilation contextual information.

Note, there are probably exceptions to all of these guidelines. Know the code!

## Questions

Ask in the Discord if you have any questions or clarifications needed for single renaming incidents; it's faster than a PR requested change!

[Discord](https://discord.gg/legendofdragoon)