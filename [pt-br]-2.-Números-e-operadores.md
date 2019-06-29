O Formality-Core inclui números unsigned de 32-bits nativos e operações numéricas. Os números são escritos como de costume. Teste-o executando:

```python
def main:
  1234
```

As operações numéricas são semelhantes às encontradas na maioria das linguagens de programação, exceto que não há precedência de operador. Em vez disso, **todas as operações numéricas** devem ser envolvidas por um par de `||`. Por exemplo, para calcular `2 + 2`, você escreveria:

```python
def main:
  |2 + 2|
```

E o produto escalar de `[1,2,3]` e `[4,5,6]` seria tipo:

```javascript
def main:
  |||1 * 4| + |2 * 5|| + |3 * 6||
```

Embora um pouco inconveniente, isso permite que o parser do Formality-Core evite o retrocesso, portanto, é um recurso bem-vindo, já que a estética não é seu objetivo principal. Aqui está uma lista de todas as operações numéricas disponíveis:

nome | sintaxe | equivalência JavaScript
--- | --- | ---
adição | `\|x + y\|` | `(x + y) >>> 0`
subtração | `\|x - y\|` | `(x - y) >>> 0`
multiplicação | `\|x * y\|` | `(x * y) >>> 0`
divisão | `\|x / y\|` | `(x / y) >>> 0`
módulo | `\|x % y\|` | `(x % y) >>> 0`
exponenciação | `\|x ** y\|` | `(x ** y) >>> 0`
bitwise-and | `\|x & y\|` | `x & y`
bitwise-or | `\|x \| y\|` | `x \| y`
bitwise-xor | `\|x ^ y\|` | `x ^ y`
bitwise-not | `\|x ~ y\|` | `~y`
bitwise-right-shift | `\|x >> y\|` | `x >>> y`
bitwise-left-shift | `\|x << y\|` | `x << y`
maior-que | `\|x > y\|` | `x > y ? 1 : 0`
menor-que | `\|x < y\|` | `x < y ? 1 : 0`
igual | `\|x == y\|` | `x === y ? 1 : 0`

[< Hello, World](https://github.com/moonad/Formality-Core/wiki/%5Bpt-br%5D-1.-Hello,-World!)  |  [Pares >](https://github.com/moonad/Formality-Core/wiki/%5Bpt-br%5D-3.-Pares)
