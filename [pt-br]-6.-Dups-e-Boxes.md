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
E, como tal, avalia com desperdício `|| 1 + 2 | + | 3 + 4 ||` duas vezes. Uma das coisas legais do Formality-Core é que ele tem um modelo de custo muito claro, então nós podemos medir com precisão esse problema. Salve o programa acima e execute-o com `fmc -ns main`. A flag `-ns` solicita que o `fmc` execute seu programa com o sistema de interaction nets (em vez do interpretador), e para gerar o número de "reescritas" necessárias para executá-lo completamente. As reescritas leves e com operações constantes de space/time. Em outras palavras, esse número é uma boa medida da complexidade do programa. Um programa que usa `400` reescritas é aproximadamente 2x mais lento do que um que usa `200`, e assim por diante. O programa acima precisa de `12` reescritas:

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

```python
# "equivalência" em Python 
def main():
  print ([[1]], (2, ["um gato"]))
```
