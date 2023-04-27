Make sure [graphviz](https://graphviz.org/download/) is available in your system.

```console
depsdev graph npm slice-ansi 6.0.0 > test1.dot
```

```console
dot -Tsvg test1.dot > test.svg
```

Read the [Graphviz website](https://graphviz.org/) for more information.