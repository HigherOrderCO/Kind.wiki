## Lets e Defs
Formality-Core permite que você crie definições de top-level com `def` e definições locais com `let`.
```python
def year:
  2019

def main:
  let age  = 20
  let born = |year - age|
  ["Eu nasci em:", born]
```
Eles são muito úteis para organizar o código, mas não afetam as net compiladas. Por exemplo, após a compilação, o programa acima é idêntico a:
```python
def main:
  ["Eu nasci em:", |2019 - 20|]
```

A principal diferença entre `let` e `def` é que `def` gera referências globais que podem ser usadas antes de suas declarações, ou seja, você poderia escrever `main` antes de `year` no programa acima e ele ainda iria funcionar. Além disso, como Formality-Core pretende ser usado como uma biblioteca dentro de outras linguagens (como JSON), `def` é usado para gerar uma lista de "exports" para essas linguagens quando elas parseiam um programa Formality-Core. Por outro lado, `let` é só uma expressão e, assim, pode ser aninhada e combinada com outras expressões, e até mesmo dentro de outro `let`.

```python
def main:
  ["Eu nasci em:",
    let year = 2019
    let age =
      let x = 10
      let y = 10
      |x + y|
    |year - age|]
``` 
    
[< Pares](https://github.com/moonad/Formality-Core/wiki/%5Bpt-br%5D-3.-Pares)  |  [If e Cpy >](https://github.com/moonad/formality-core/wiki/If-and-Cpy)
