# Welcome to the samovar wiki!

`samovar` is an Erlang/OTP library for SEMVER standard handling, implementing: 
* check of semver version against a semver range
* understand any semver ranges ( simple range or more complicated ranges using "and" and "or")
* smart handling of old Erlang/OTP release names
* extraction of elements of a semver version syntax

Since version 1.1 `samovar` understand both [NPM]() and [Elixir]() standard for version comparisons.

A [cheat-sheet](https://github.com/crownedgrouse/samovar/wiki/Elixir-dialect) page is available to remind equivalences.

## Tips
No function is available to compare two versions, as `check/2` can be used for almost anything... See below examples.

### Greater (or Lower) function ?

```erlang
1> samovar:check("1.2.3", ">2.0.0").
false
```
So you can create you own functions or fun() :

```erlang
% Creating a 'greater than' fun
1> GT = fun(V, R) -> samovar:check(V, ">"++R) end.
#Fun<erl_eval.41.81571850>
2> GT("1.2.3","2.0.0").
false
3> GT("1.2.3","1.0.0").
true
```
## Partition of a list of version vs a pivot
Below an example to partition a list of versions between a sublist strictly higher than "2.0.0" and not.

```erlang
1> GT = fun(V, R) -> samovar:check(V, ">"++R) end.
#Fun<erl_eval.41.81571850>
2> R = "2.0.0".
"2.0.0"
3> S = fun(X) -> GT(X, R) end.
#Fun<erl_eval.42.81571850>
4> lists:partition(S, ["1.1.0","1.2.3","2.0.1","3.1.2"]).
{["2.0.1","3.1.2"],["1.1.0","1.2.3"]}
```
## Get highest version compatible with a requirement

```erlang
1> LTE = fun(V, R) -> samovar:check(V, "<="++R) end.
#Fun<erl_eval.41.81571850>
2>  R = "2.0.0".
"2.0.0"
3>  S = fun(X) -> LTE(X, R) end.
#Fun<erl_eval.42.81571850>
4> {SL, NSL} = lists:partition(S, ["1.1.0","1.2.3","2.0.1","3.1.2"]).
{["1.1.0","1.2.3"],["2.0.1","3.1.2"]}
5> SORT = fun(A, B) -> samovar:check(A, ">="++B) end.
#Fun<erl_eval.41.81571850>
6> lists:sort(SORT, SL).
["1.2.3","1.1.0"]
7> BEST = hd(lists:sort(SORT, SL)).
"1.2.3"


```

 

