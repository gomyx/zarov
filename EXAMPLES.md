# gofad examples

Worked examples for gofad: each one shows a small input with a etag report problem and the exact report it produces.

## Example 1

```
$ gofad sample1.txt
gofad: digest 1: ok (etag report)
```

Exit status: 0.

## Example 2

```
$ gofad sample2.txt
gofad: digest 2: warn (etag report)
```

Exit status: 1.

## Example 3

```
$ gofad sample3.txt
gofad: digest 3: warn (etag report)
```

Exit status: 1.

