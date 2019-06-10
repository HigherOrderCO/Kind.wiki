## Dups e Boxes
Formality-Core inclui 2 primitivos para cópia explícita e profunda de termos arbitrários:

sintaxe | efeito
--- | ---
`# a` | Coloca `a` dentro de uma caixa
`dup x = #a ...` | Desencaixota `a`, faz `n` cópias dele como `x`

Para explicar como isso funciona, vamos fazer um rápido desvio e explicar sobre a complexidade.

### Medição de complexidade
Como mencionado, `let`s e `def`s são muito úteis para melhorar sua organização de código, mas eles não têm nenhum efeito computacional, ou seja, eles desaparecem após a análise. Isso pode fazer com que seu programa duplique o trabalho. Por exemplo:
```javascript
def main:
  let num = ||1 + 2| + |3 + 4||
  [num, num]
```
É equivalente à:
```javascript
def main:
  [||1 + 2| + |3 + 4||, ||1 + 2| + |3 + 4||]
```
E, como tal, avalia com desperdício `|| 1 + 2 | + | 3 + 4 ||` duas vezes. Uma das coisas legais do Formality-Core é que ele tem um modelo de custo muito claro, então nós podemos medir com precisão esse problema. Salve o programa acima e execute-o com `fmc -ns main`. A flag `-ns` solicita que o `fmc` execute seu programa com o sistema de interaction nets (em vez do interpretador), e para gerar o número de "reescritas" necessárias para executá-lo completamente. As reescritas são leves e com operações constantes de space/time. Em outras palavras, esse número é uma boa medida da complexidade do programa. Um programa que usa `400` reescritas é aproximadamente 2x mais lento do que um que usa `200`, e assim por diante. O programa acima precisa de `12` reescritas:

```bash
$ fmc -ns main
[10,10]
{
  "rewrites": 12,
  "passes": 6
}
```

Para evitar esse desperdício e copiar/clonar valores eficientemente, o Formality-Core inclui um sistema de duplicação em caixa, que explicaremos agora. A primeira coisa a aprender é sobre caixas.

### Caixas
Caixas são como contêineres com apenas um elemento. Você pode colocar qualquer termo dentro de uma caixa usando a sintaxe `#`. Por exemplo:

```javascript
def main:
  # "I'm the man in the box"
```

No programa acima, a string está dentro de uma caixa. Você pode colocar caixas em qualquer lugar que você quiser. Por exemplo:

```javascript
def main:
  # [##1, [2, #"um gato"]]
```

O programa acima coloca 4 caixas em lugares diferentes. Se usarmos a analogia de que *"uma caixa é como um array com um elemento"*, ela pode ser escrita em Python como:

```javascript
# "equivalência" em Python 
def main():
  print ([[1]], (2, ["um gato"]))
```

### Duplicação
A razão pela qual existem caixas é permitir duplicações explícitas de Formality-Core, que são essencialmente cópias profundas de valores arbitrários. Para executá-los, você deve usar a sintaxe `dup`:

```javascript
def main:
  dup num = #||1 + 2| + |3 + 4||
  # [num, num]
```

Como você pode ver, isso é muito semelhante ao primeiro programa apresentado, com duas diferenças: a palavra-chave `dup` é usada ao invés de `let`, e há uma caixa (`#`) envolvendo o valor duplicado e o resultado. O efeito de `dup` é que ele recebe um valor encaixotado (neste caso, `# || 1 + 2 | + | 3 + 4 ||`), desencaixota-o (obtendo `|| 1 + 2 | + | 3 + 4 ||`) e substitui todas as ocorrências de `num` por uma cópia. O resultado deste programa é, ignorando a caixa, o mesmo que:

```javascript
# [10,10]
{
  "rewrites": 7,
  "passes": 5
}
```

Só que agora precisou de cerca de metade das reescritas e, portanto, é duas vezes mais rápido. Isso ocorre porque as duplicações são feitas de maneira ideal, portanto, nesse caso, as adições foram realizadas antes da duplicação. Este é, obviamente, um exemplo simples, mas em programas mais complexos e altamente funcionais, o uso inteligente de `dup` pode resultar em grandes acelerações assintóticas.

### A condição de estratificação
Infelizmente, para usar `dup`, existe uma condição importante que deve ser satisfeita:

> O número de caixas que envolvem um termo nunca pode mudar através da avaliação do programa.

Esta é a condição de estratificação e essencialmente faz com que os programas Formality-Core sejam divididos em "camadas", com base em como as caixas são colocadas. Para explicar, vamos apresentar um exemplo. Pegue o código abaixo:

```javascript
def main:
  [0, [#1, #[#2, ##3]]]
```

Aqui, o número `0` não é empacotado por nenhuma caixa. Então, está na camada 0. O número `1` é empacotado por uma caixa, então é na `camada 1`. Todo o par `[# 2, ## 3]` é empacotado por uma caixa, então, `2` é empacotado por 2 caixas no total e, portanto, está na `camada 2`, enquanto que o `3` é empacotado por 3 caixas no total e, portanto, está na `camada 3`.

O que a condição de estratificação diz é que um termo nunca pode migrar de uma camada para outra. Isso significa que o programa abaixo não está certo:

```javascript
def main:
  dup num = # 42
  [num, num]
```

Antes da redução, o `42` está na `camada 1`, mas, após a redução, estaria na `camada 0`. Isso não pode acontecer. Se você tentar executar o programa acima, ele apresentará um erro em tempo de compilação. Da mesma forma, o programa abaixo também é ilegal:

```javascript
def main:
  dup num = # 42
  ## [num, num]
```

Porque, se nós o avaliarmos, o `42` migrará da `camada 1` para a `camada 2`, o que não pode acontecer. Tentando executá-lo resultaria em um erro em tempo de compilação também. Já este programa está correto:

```javascript
def main:
  dup num = # 42
  # [num, num]
```

Porque cada ocorrência de `num` está na `camada 1`, que é a mesma camada de onde vem `42`. Este programa também está correto:

```javascript
def main:
  dup num = # 42
  [#num, #num]
```

Porque, mais uma vez, cada ocorrência de `num` está na camada 1. Isso significa que você pode colocar caixas como quiser, desde que não quebre a condição de estratificação.

A condição de estratificação é o que permite que o Formality-Core seja avaliado pelo algoritmo de redução de interaction nets mais rápido conhecido, dispensando o dispendioso "mecanismo de contabilidade" usado por outros optimal evaluators.

[< If and Cpy](https://github.com/moonad/Formality-Core/wiki/If-and-Cpy)  |  [Lambdas and Affinity >](https://github.com/moonad/formality-core/wiki/Lambdas-and-Affinity)


