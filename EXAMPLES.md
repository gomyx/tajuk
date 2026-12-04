# tajuk examples

Worked examples for tajuk: each one shows a small input with a multiline diff problem and the exact report it produces.

## Example 1

```
$ tajuk sample1.txt
tajuk: table 1: warn (multiline diff)
```

Exit status: 1.

## Example 2

```
$ tajuk sample2.txt
tajuk: table 2: ok (multiline diff)
```

Exit status: 0.

## Example 3

```
$ tajuk sample3.txt
tajuk: table 3: fix (multiline diff)
```

Exit status: 1.

