
Todo repositório *git* padrão já vem munido de *checksum* [SHA1](https://en.wikipedia.org/wiki/SHA-1), o que garante a **[integridade física](https://en.wikipedia.org/wiki/Data_integrity#Physical_integrity)** dos arquivos durante as operações cotidianas e, em parte a sua [autenticidade](https://en.wikipedia.org/wiki/Message_authentication) com relação à fonte original. Também importante lembrar que está prevista,  [num futuro não muito distante, a transição](https://plus.google.com/+LinusTorvalds/posts/7tp2gYWQugL) para o uso de *SHA2* (provavelmente SHA2-256).

Quanto a uma garantia maior na autenticidade e algum reforço na **[preservação de longo prazo](https://en.wikipedia.org/wiki/Digital_preservation)**, conforme [crypto.stackexchange/44277](https://crypto.stackexchange.com/questions/44277/how-to-improve-long-term-duration-of-standard-checksum-for-authenticity-purposes) para a preservação de longo prazo o ideal é utilizar uma segunda *hash* baseada em algoritmo diferente, assegurando as duas coisas: 

* Somado ao SHA1, garante vida longa ao checksum, pois o ataque precisa satisfazer simultaneamente a dois *hashes*;
* Ser um algoritmo  atualmente (2017) imune a ataques (ex. SHA2 ou SHA3); 
* Ser um *hash* baseado em algortimo bem diferente (ex. SHA3).

O algoritmo SHA3 pode ser testado com a string vazia e outros testes simples para garantir que não haja confusão com o algoritmo  *Keccak-256*: o [UBUNTU sha3sum](http://manpages.ubuntu.com/manpages/xenial/man1/sha3sum.1p.html) é de fato o padrão SHA3, ver [teste online](http://emn178.github.io/online-tools/sha3_256.html). Pode-se usar os dois:

* *RHash v1.3.3*: `rhash --output=sha3-256sum.txt --sha3-256 *.mkv` 
* *Digest::SHA3 v0.24*: `sha3sum -a 256 *.mkv  > sha3-256sum.txt` 

Exemplo completo: `sha3sum -a 256 * | grep -v sha3-256sum.txt > sha3-256sum.txt`. Para simplificar o comando e evitar que  repita o cálculo sobre os arquivos já registrados foi implementado um script Perl. Aproveitou-se o mesmo script para compactar a string usando uma representação de base superior a 16. Optou-se por base-58 ao invés da base-64. Ver [justificativa de uso da base58-alfabeto-bitcoin](https://en.bitcoin.it/wiki/Base58Check_encoding). 

Ver implementação e usar executável de [base58perl.pl](https://github.com/okfn-brasil/discussOKBr-assets/blob/master/base58perl.pl).

