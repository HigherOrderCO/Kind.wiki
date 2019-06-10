## Lambdas e Affinity

Formality inclui 2 primitivos para criar e aplicar funções:

sintaxe | efeito
--- | ---
`{x y z} body` | Cria lambdas que recebem os argumentos `x y z` e retornar o `body` 
`(f x y z)` | Aplica o lambda `f` aos argumento `x`, `y`, `z` (curried)

## Currying
Lambdas são poderosos porque nos permitem criar blocos de código modulares e reutilizáveis. No Formality-Core, as funções são chamadas com a sintaxe `(f x y z)` em vez de `f (x, y, z)`. Para criá-los, você usa a sintaxe `{x y z} body`, que é equivalente a `x => y => z => body` no JavaScript, ou `lambda x: lambda y: lambda z: body` no Python. O Formality não tem lambdas com multi-argumentos, mas você pode imitá-los com uma sequência de lambdas:

```javascript
def sqr_dist: {a b}
  get [ax, ay] = a
  get [bx, by] = b
  |||bx - ax| ** 2| + ||by - ay| ** 2||

def main:
  let a = [2,2]
  let b = [5,6]
  ["Squared dist is: ", (sqr_dist a b)]
```

Aqui, uma função de dois argumentos, `sqr_dist`, foi emulada usando dois lambdas de um argumento, `{a}` e `{b}`. Isso significa que você pode criar funções parcialmente aplicadas, como em linguagens como o Haskell. Diferentemente, porém, você **não** pode dispensar os parênteses. Por exemplo, isso não está correto:

```javascript
def func: {x y}
  |x + y|

def main:
  let num = func 1 2
  num
```

Porque você precisa de um parêntese para chamar `func` em `1` e `2`, isto é, você deve escrevê-lo como `(func 1 2)`.

### Affinity
Uma diferença mais perceptível é o fato de que os lambdas no Formality são afins (affine), o que significa que variáveis ligadas por lambdas só podem ser usadas, no máximo, uma vez. Por exemplo, isso é ilegal:

```javascript
def square: {x}
  |x * x|

def main:
  (square 3)
```

Afinal, se isso fosse permitido, o sistema de duplicação em caixa seria redundante, já que você poderia copiar valores com funções. Essa é uma restrição muito importante, e talvez a habilidade mais importante ao escrever o código Formality-Core seja descobrir formas inteligentes de contornar essa limitação. Aqui estão 3 maneiras diferentes de implementar o programa acima:

```javascript
def square: {x}
  |x ** 2|

def square: {x}
  cpy x = x
  |x * x|

def square: {x}
  dup n = x
  # |n * n|
```

Os dois primeiros são preferíveis porque evitam usar caixas. Uma regra geral é: *se você sabe estaticamente o tamanho da entrada e a saída da sua função, você pode implementá-la sem caixas*. Nos casos em que isso não é possível, como quando você lida com estruturas de tamanho variável (como listas), a duplicação em caixa está lá para salvar o dia.

Apesar de os lambdas affine serem um pouco difíceis de se trabalhar, eles são parte do motivo do Formality-Core ter caraterísticas computacionais tão legais. Além disso, eles não são tão restritivos quanto parecem. De fato, quase qualquer programa que não-terminante que você usaria na prática pode ser escrito em Formality-Core com o uso inteligente de caixas (tecnicamente, qualquer um que termine em `2 ^ (2 ^ (2 ^ ... n) )` steps, onde `n` é o tamanho do programa e o número de `2`s é igual a sua profundidade).

