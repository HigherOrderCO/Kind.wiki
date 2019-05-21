From now on, we will explain each of Formality-Core's features. After we're done, we'll explain how they relate with optimal reductions, interaction nets and functional compilers. To get started, let's write a Hello, world.

Differently from traditional languages, Formality-Core is a pure expression language. It has no statements, which means no `"print"`. This doesn't mean you can't write traditional, imperative or even object-oriented programs on it, as we'll explain later. For now, let's simply ask `fmc` to evaluate a single expression, and consider its result as the output. As such, this is how a hello world looks like:

```python
def main:
  "Hello, world!"
```

Save this as `main.fmc` and run it with `fmc main`. If you see `"Hello, world!"` in your terminal, then it worked. Noticie this program includes a string literal. We will use those through the next sections of the guide, but only explain how they work later on. For now, just assume they exist.