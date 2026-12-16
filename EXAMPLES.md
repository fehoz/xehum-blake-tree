# xehum-blake-tree examples

Worked examples for xehum-blake-tree: each one shows a small input with a blake tree problem and the exact report it produces.

## Example 1

```
$ xehum-blake-tree sample1.txt
xehum-blake-tree: digest 1: ok (blake tree)
```

Exit status: 0.

## Example 2

```
$ xehum-blake-tree sample2.txt
xehum-blake-tree: digest 2: warn (blake tree)
```

Exit status: 1.

## Example 3

```
$ xehum-blake-tree sample3.txt
xehum-blake-tree: digest 3: fix (blake tree)
```

Exit status: 1.

