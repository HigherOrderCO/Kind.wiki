O Formality-Core (FMC) é uma linguagem de programação funcional mínima e eficiente, projetada para ser um alvo de compilação de "baixo nível" para linguagens funcionais mais ricas em recursos. Diferentemente da maioria das linguagens funcionais, o FMC possui características computacionais surpreendentes, como a não exigência de um garbage collector, beta-reduction é uma operação em tempo constante, é capaz de realizar fusões dinâmicas, é fortemente normalizante e massivamente paralelizável. Em outras palavras, o FMC é muito, muito rápido e visa ser a montagem final de linguagens funcionais resource-aware.

```javascript
// Soma todos os números de 0 a 65536 (2**16) em paralelo
// Usa `map_reduce` de http://tiny.cc/fmc_map_reduce
def main:
  let map = {i} i
  let red = {a b} |a + b|
  let sum = (map_reduce ~16 ##map ##red)
  ["Sum from 0 from 65536 is:", sum]
```

Para que tudo isso seja possível, o FMC faz algumas mudanças fundamentais no modelo de memória por trás do cálculo-λ, permitindo que ele seja compatível com um tempo de execução funcional ideal conhecido como [Algoritmo Abstrato de Lamping](https://medium.com/@maiavictor/solving-the-mystery-behind-abstract-algorithms-magical-optimizations-144225164b07), que é baseado em um belo modelo de computação, [Interaction-Nets](https://pdfs.semanticscholar.org/1731/a6e49c6c2afda3e72256ba0afb34957377d3.pdf). A mudança mais importante é o fato dos lambdas serem affine: as variáveis ligadas a um lambda não podem ser usadas mais de uma vez. A princípio, isso parece uma limitação extrema, mas isso é mitigado pelo sistema de duplicação em caixa do FMC. Ele permite que você execute eficientemente, cópias profundas lazy de valores arbitrários, contanto que você respeite certas restrições estruturais.

Formality-Core é muito semelhante ao Rust. A principal diferença é que o Rust atenua as limitações de affine lambdas com um sistema de propriedade complexo que inclui empréstimos, vidas úteis, referências mutáveis. Por sua vez, no FMC você é incentivado a simplesmente `.clone()` estruturas sempre que precisar. Devido ao tempo de execução da interaction-net subjacente, essas cópias são executadas lazily, granularmente e em paralelo. Elas são, portanto, muito menos caras do que um `.clone()` em Rust (e geralmente gratuito).

![FM Interaction Net](https://github.com/moonad/formality/raw/master/docs/images/inet-simulation.gif)

[Instalação >](https://github.com/moonad/formality-core/wiki/aa)
