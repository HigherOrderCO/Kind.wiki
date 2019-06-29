A partir de agora, vamos explicar cada uma das características do Formality-Core. Depois que terminarmos, explicaremos como eles se relacionam com optimal reductions, interaction nets e compiladores funcionais. Para começar, vamos printar um `"Hello, world"`. Diferentemente das linguagens tradicionais, Formality-Core é uma linguagem de expressão pura. Não possui instruções, o que significa que não tem "print". Então, como conseguimos um output no console? Simples: pedimos o `fmc` para avaliar uma única expressão e considerar seu resultado como a output. Como tal, é assim que um Hello World se parece:

```python
def main:
  "Hello, world!"
```

Salve como `main.fmc` e usando o terminal, vá para o diretório onde você salvou o arquivo, então execute-o com o `fmc main`. Se você ver "Hello, world!" no seu terminal, então funcionou. Você também pode inserir apenas `fmc` para ver a lista de opções. Oferecemos suporte a vários evaluators, incluindo um interpretador, lazy/strict interaction net e até closures nativas de JS, todos com características diferentes.

[< Instalação](https://github.com/moonad/Formality-Core/wiki/%5Bpt-br%5D-0.-Instalação)  |  [Números e Operadores >](https://github.com/moonad/Formality-Core/wiki/%5Bpt-br%5D-2.-Números-e-operadores)
