From now on, we will explain each of Formality-Core's features. After we're done, we'll explain how they relate with optimal reductions, interaction nets, and functional compilers. To get started, let's print a `"Hello, world"`. Differently from traditional languages, Formality-Core is a pure expression language. It has no statements, which means no `"print"`. So, how do we get an output to the console? Simple: we ask `fmc` to evaluate a single expression, and consider its result as the output. As such, this is how a hello world looks like:

```python
def main:
  "Hello, world!"
```

Save this as `main.fmc` and using the terminal, go to the directory where you saved the file, then run it with `fmc main`. If you see `"Hello, world!"` in your terminal, then it worked. You can also enter just `fmc` for a list of options, including the option to evaluate using an interpreter or the interaction-net compiler. In later parts of the tutorial, we will explain how Formality-Core can be used to write traditional, imperative and even object-oriented scripts. We will also explain how string literals work, since we've used them here without explanation. For now, just assume those things exist.

[< Installation](https://github.com/moonad/formality-core/wiki/Installation)  |  [Numbers and Operators >](https://github.com/moonad/formality-core/wiki/Numbers-and-Operators)