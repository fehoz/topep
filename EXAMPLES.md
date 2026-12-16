# topep examples

Worked examples for topep: each one shows a small input with a slow query problem and the exact report it produces.

## Example 1

```
$ topep sample1.txt
topep: line 1: ok (slow query)
```

Exit status: 0.

## Example 2

```
$ topep sample2.txt
topep: line 2: ok (slow query)
```

Exit status: 0.

## Example 3

```
$ topep sample3.txt
topep: line 3: warn (slow query)
```

Exit status: 1.

