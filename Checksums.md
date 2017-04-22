
Importante lembrar que o próprio *git* já garante a integridade dos arquivos através de SHA1, e que está previsto num  futuro não muito distante a transição para o uso de *SHA2* (provavelmente SHA2-256). Conforme .. para a preservação de longo prazo o ideal é utilizar uma segunda hash baseada em algoritmo diferente, assegurando as duas coisas: 

* Concatena-se ao SHA1 uma extensão que o torma mais durável
* Ser um algoritmo  atualmente (2017) imune a ataques 
* Ser um hash baseado em algortimo bem diferente

Tesando tanto a string vazia com outros testes simples, o [UBUNTU sha3sum](http://manpages.ubuntu.com/manpages/xenial/man1/sha3sum.1p.html) é de fato o padrão SHA3, ver [teste online](http://emn178.github.io/online-tools/sha3_256.html).

Pode-se usar os dois

* *RHash v1.3.3*: `rhash --output=sha3-256sum.txt --sha3-256 *.mkv` 
* *Digest::SHA3 v0.24*: `sha3sum -a 256 *.mkv  > sha3-256sum.txt` 

Atualmente adotando `sha3sum -a 256 * | grep -v sha3-256sum.txt > sha3-256sum.txt`. Ideal seria um comando que não repita o cálculo sobre os arquivos já registrados.

PS: ver também [justificativa de uso da base58-alfabeto-bitcoin](https://en.bitcoin.it/wiki/Base58Check_encoding).

Certo é criar um só comando shell que faça tudo isso ... melhor instalar no `/opt/okbr/doo-sha3sum.sh`

     sha3sum -a 256 * | grep -v sha3-256sum | /opt/okbr/base58bitcoin.pl checksum \
      > sha3-256sum.base58bitcoin.txt

