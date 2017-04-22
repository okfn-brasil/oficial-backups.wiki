Welcome to the discussOKBr-assets wiki!

# Lembrete

To implement [this long-term recommendations](https://crypto.stackexchange.com/questions/44277/how-to-improve-long-term-duration-of-standard-checksum-for-authenticity-purposes) we need a standard way to do a "standard SHA3"... But today there are no "Linux terminal standard" as `sha1sum`, `sha256sum`... And, as far as I could see, a biggest problem, there are no consensus about the *best open source implementation for it*.

There are a strong rationale to use SHA3 into that context, but no simple way to use today a "SHA3 checksum for future": 

> One of the reasons why SHA-3 was chosen to be what it was is that it uses rather different techniques (a sponge construction, whereas MD5, SHA-1 and SHA-2 all used a Merkle-Damgård construction), so it's very unlikely that both will be broken at the same time <br/>[Gilles (2017)](https://crypto.stackexchange.com/a/44281/42893)

> 
> Keccak uses the sponge function for creating the cryptographic hash, which truly sets it apart from SHA1 and SHA2. This means any successful attack against SHA1 or SHA2 will likely be ineffective on SHA3.<br/> [Aaron (2014)](https://pthree.org/2014/04/30/sha3-keccak-in-linux/)

> To make it clearer that Ethereum uses KECCAK-256 instead of the NIST standardized SHA-3 hash function. <br/> [ETF (2016)](https://ethereum.stackexchange.com/a/9969)

Summarizing:

* There are no `sha3-256sum` command today, neither a simple way to implement it at Linux terminals.

* The only way is to use a "non standard" (but [*de facto* standard](https://en.wikipedia.org/wiki/De_facto_standard)) is KECCAK-256.

------
# The question

I am using, as a kind of `sha3-256sum` command,

     rhash --output=keccak256sum.txt --sha3-256 *

**Today (2017) it is the only and best way to do it?**

There are Linux-distribution plans to implement a deffinitive `sha3-256sum` command, or to offer a real *SHA-3 FIPS 202 standard*  of 2015? ... or the tendency is to stay with `keccak256sum`? 

----------

Outras dicas:

* [Proper SHA3 implementation?](https://github.com/phusion/digest-sha3-ruby/issues/5)
* ...

Como o próprio [Linus já explicou](https://plus.google.com/+LinusTorvalds/posts/7tp2gYWQugL), o git não corre risco algum de integridade com SHA1 (alias [este experimento](http://stackoverflow.com/a/34599081/287948) comprovou) e, como foi [explicado aqui](https://crypto.stackexchange.com/q/44277/42893), diferentes checksums se reforçam a garantia de autenticidade. 

Método das duas hashes:

1. Integridade SHA1 (futuro SHA256) no `git fsck` (comando que confirma os hashes do próprio git), com garantia parcial de autenticidade.
2. Integridade adicional e autenticidade mais robusta, SHA3-256 de cada arquivo.


