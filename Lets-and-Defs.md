## Lets and Defs

Formality-Core allows you to create top-level definitions with `def`, and local definitions with `let`.

```
def year:
  2019

def main:
  let age = 30
  let born = {year - age}
  &("I was born at:", born)
```