## Pares

Formality-Core vem com pares nativos e inclui 4 primitivos:

sintaxe | efeito
--- | ---
`[a,b]` | Cria um par com os elementos `a` e `b`
`fst p` | Extrai o primeiro elemento do par
`snd p` | Extrai o segundo elemento do par
`get [a,b] = p ...` | Extrai ambos os elementos do par como `a` e `b` em `...`

### Criando um par

Eles podem ser criados com a sintaxe `[a, b]`. Por exemplo, para criar um par com os números `3` e` 4`:
```python
def main:
  [3, 4]
```

Como ainda não temos `print`, os pares podem ser usados temporariamente quando queremos gerar múltiplos resultados no console. Por exemplo:
```python
def main:
  ["Formality-Core foi desenvolvido em: ", 2019]
```

### Pegando os elementos
Você pode acessar o primeiro elemento de um par com `fst` e o segundo com `snd`. Por exemplo, o programa abaixo:

```python
def main:
  fst [3, 4]
```

Resulta em `3`. Como os programas de Formality são apenas expressões (termos), você pode misturar operadores numéricos e pares:

```python
def main:
  [|fst [3, 4] + 10|, 14]
```

O termo acima resulta em `[13, 14]`. Você também pode extrair ambos os elementos de um par simultaneamente com uma projeção, usando a sintaxe `get`:

```python
def main:
  get [a, b] = [3, 4]
  |a + b|
```

O programa acima extrai os elementos de `[a, b]`, definindo as variáveis `a = 3`, `b = 4` e, em seguida, adiciona-os, resultando em `7`.

### Nesting
Você também pode ter pares infinitamente aninhados. Por exemplo:
```python
def main:
  get [a, b] = [[1, 2], [3, 4]]
  a
```

O programa acima produz `[1, 2]`. Apesar disso, você **não** pode ter `get`s aninhados. Por exemplo:

```python
def main:
  get [[a,b], [c,d]] = [[1, 2], [3, 4]]
  a
```

O programa acima resulta em um erro de sintaxe. Para extrair todos os 4 elementos, você deve executar uma série de `get`s:

```python
def main:
  get [ab, cd] = [[1, 2], [3, 4]]
  get [a, b] = ab
  get [c, d] = cd
  a
```

E assim teremos `1`.

[< Números e operadores](https://github.com/moonad/Formality-Core/wiki/%5Bpt-br%5D-2.-Números-e-operadores)  |  [Lets e Defs >](https://github.com/moonad/Formality-Core/wiki/%5Bpt-br%5D-4.-Lets-e-Defs)
