## 🧾 Algoritmo
Através da biblioteca Python [Passlib](https://passlib.readthedocs.io/en/stable/), o algoritmo de hash utilizado para a senha é o [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2), _Password Based Key Derivation Function 2_ ou, em tradução livre do inglês, _Função de derivação de chave baseada em senha 2_.

- Utiliza SHA512 HMAC
- O tamanho da Hash gerada é de 512 bits (64 bytes)
- Utiliza salt, e o gera aleatoriamente se o argumento não for passado

Acesse o [link](https://passlib.readthedocs.io/en/stable/lib/passlib.hash.pbkdf2_digest.html) para mais detalhes sobre o algoritmo PBKDF2.

## 🔢 Banco de dados

- A chave é armazenada no tipo BYTEA do Postgre
- O formato armazenado é `$[algoritmo]$[numero de iterações de hash]$[salt base 64]$[hash ou checksum (saída do algoritmo)]$` onde substituem-se as expressões com colchetes com suas respectivas variáveis identificadas pelo próprio nome

#### Exemplo:

_$pbkdf2-sha512$25000$6T3nnFOKUYrRGqP03nvvHQ$sjGcvp2zWMevzhNHpiGqArNwIOCScsYUjHTM4O4eNOYjLRLgjWMiYi1KGyXpvPOf6m9WCQf4M0NgLjI1Kn9otA_