## If e cpy 
Formality-Core tem 2 primitivos extras para lidar com números:

sintaxe | efeito
--- | ---
`if n p` | Se `n == 0`, avalia para `snd p`, senão, avalia para `fst p`
`dup x = n ...` | Faz múltiplas cópias de um número `n` como `x`

Também possui uma sintaxe alternativa para a criação de pares:

sintaxe | efeito
--- | ---
`then: a else: b` | Equivalente à `[a, b]`

## If
O propósito do `if` é permitir que você ramifique com base no valor de um número, caso contrário, isso não seria possível. Perceba que `if` é uma operação binária que recebe um número `n`, um par `p`, e retorna `fst p` ou `snd p`. Isso permite que você ramifique com base no valor de um número. Juntamente com a sintaxe `then: a else: b`, permite escrever uma declaração `if-then-else` similar às linguagens tradicionais:

```javascript
def main:
  let age = 30

  if |age < 18|
  then:
    "boring teenager"
  else:
    "respect your elders!"
```

## Cpy
Há também uma sintaxe para clonar um número, criando várias cópias dele:

```javascript
def main:
  cpy x = 42
  [x, |x + x|]
```

O programa acima gera `[42, 84]`. Esse primitivo é necessário porque, no Formality-Core, qualquer estrutura de dados de tamanho fixo pode ser copiada nativamente sem "boxes" (o que será explicado a seguir), com a única exceção sendo números nativos. Este primitivo corrige isso, permitindo que os números sejam copiados sem caixas.

[< Lets and Defs](https://github.com/moonad/Formality-Core/wiki/%5Bpt-br%5D-4.-Lets-e-Defs)  |  [Dups e Boxes >](https://github.com/moonad/Formality-Core/wiki/%5Bpt-br%5D-6.-Dups-e-Boxes)

