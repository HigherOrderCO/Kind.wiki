## Pares

Formality-Core vem com pares nativos. Ele inclui 4 primitivos:

sintaxe | efeito
--- | ---
`[a,b]` | Cria um par com os elementos `a` e `b`
`fst p` | Extrai o primeiro elemento do par
`snd p` | Extrai o segundo elemento do par
`get [a,b] = p ...` | Extrai ambos os elementos do par como `a` e `b` em `...`