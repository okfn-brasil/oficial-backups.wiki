Existem fortes justificativas para o uso do  SHA3 neste contexto: 

> One of the reasons why SHA-3 was chosen to be what it was is that it uses rather different techniques (a sponge construction, whereas MD5, SHA-1 and SHA-2 all used a Merkle-Damgård construction), so it's very unlikely that both will be broken at the same time <br/>[Gilles (2017)](https://crypto.stackexchange.com/a/44281/42893)

> 
> Keccak uses the sponge function for creating the cryptographic hash, which truly sets it apart from SHA1 and SHA2. This means any successful attack against SHA1 or SHA2 will likely be ineffective on SHA3.<br/> [Aaron (2014)](https://pthree.org/2014/04/30/sha3-keccak-in-linux/)

> To make it clearer that Ethereum uses KECCAK-256 instead of the NIST standardized SHA-3 hash function. <br/> [ETF (2016)](https://ethereum.stackexchange.com/a/9969)


...     rhash --output=keccak256sum.txt --sha3-256 *

 *SHA-3 FIPS 202 standard*  ... `keccak256sum`? 

...Como o próprio [Linus já explicou](https://plus.google.com/+LinusTorvalds/posts/7tp2gYWQugL), o git não corre risco algum de integridade com SHA1 (alias [este experimento](http://stackoverflow.com/a/34599081/287948) comprovou) e, como foi [explicado aqui](https://crypto.stackexchange.com/q/44277/42893), diferentes checksums se reforçam a garantia de autenticidade. 

Método das duas hashes:

1. Integridade SHA1 (futuro SHA256) no `git fsck` (comando que confirma os hashes do próprio git), com garantia parcial de autenticidade.
2. Integridade adicional e autenticidade mais robusta, SHA3-256 de cada arquivo.

