Organograma baseado no [Estatuto da OKBr](ok.org.br/estatuto) e nos dados de   http://ok.org.br/time e http://ok.org.br/membros . VIGENTE até 2016 e inicio de 2017 ou mais.

[ ![](https://yuml.me/09a2a1a1) ](https://yuml.me/09a2a1a1)

Não existe *Conselho Consultivo* no Estatuto, e o *Conselho Fiscal* não tem uma atuação intensiva, reúne-se apenas para as assembleias ordinárias. Sob a *Diretoria Executiva* estão os "departamentos" e a *Plataforma de Projetos*.

Os *Programas Contínuos* tais como Escola Aberta, Serenata e Gastos Abertos, são autônomos, com seus respectivos Regimentos Internos e organogramas, reportam-se apenas ao *Conselho Deliberativo*. 

```
[ASSEMBLEIA|membros efetivos]
[CONSELHO DELIBETATIVO|*Bruna;Anna;Everton;Fernando;Luciano;Rodrigo;Tiago]
[CONSELHO FISCAL|Célio;Filippe;Oda]
[DIRETOR EXECUTIVO|Ariel]
[CONTADORES|Patricia;Raul;Salma]
[COMUNICAÇÃO|Elza]

[ASSEMBLEIA]---[CONSELHO DELIBETATIVO]
[ASSEMBLEIA]---[CONSELHO FISCAL]
[CONSELHO DELIBETATIVO]---[DIRETOR EXECUTIVO]
[CONSELHO DELIBETATIVO]---[Programas contínuos]

[DIRETOR EXECUTIVO]---[COMUNICAÇÃO]
[DIRETOR EXECUTIVO]---[CONTADORES]
[DIRETOR EXECUTIVO]---[Gestão de Projetos]

[DIRETOR EXECUTIVO]---[Plataforma de Projetos]

[Plataforma de Projetos]---[EuVoto]
[Plataforma de Projetos]---[QueriDO|Peter;Bruna]
[Plataforma de Projetos]---[ETC|etc]

[Programas contínuos]---[GastosAbertos|Thiago Rondon]
[Programas contínuos]---[Escola de Dados|Natália]
[Programas contínuos]---[Cuidando|Gisele]
[Programas contínuos]---[Open Data Index|Ariel]
[Programas contínuos]---[...|...]
```
Ver previsão de organização seguinte em [[Organograma da semana que vem]].

----

Outra visão ...

![](https://yuml.me/43bbcd06)

```
[note: Organograma da OKBr hoje. Em caixas azuladas os elementos previstos pelo Estatuto.{bg:peachpuff}]

[ASSEMBLEIA|membros efetivos{bg:skyblue}]
[CONSELHO DELIBETATIVO|*Bruna;Anna;Everton;Fernando;Luciano;Rodrigo;Tiago{bg:skyblue}]
[CONSELHO FISCAL|Célio;Filippe;Oda{bg:skyblue}]
[DIRETORIA EXECUTIVA|Ariel{bg:skyblue}]


[ASSEMBLEIA]---[CONSELHO DELIBETATIVO]
[ASSEMBLEIA]---[CONSELHO FISCAL]
[CONSELHO DELIBETATIVO]---[DIRETORIA EXECUTIVA]

[DIRETORIA EXECUTIVA]---[Comunicação|Elza]
[DIRETORIA EXECUTIVA]---[Contabilidade|Patricia;Raul;Salma]

[DIRETORIA EXECUTIVA]---[EuVoto|Ariel]
[DIRETORIA EXECUTIVA]---[CiênciaAberta|Abdo]
[DIRETORIA EXECUTIVA]---[QueriDO|Bruna;Marco;Peter]
[DIRETORIA EXECUTIVA]---[ETC|etc]

[CONSELHO DELIBETATIVO]---[Escola de Dados|Natália]
[CONSELHO DELIBETATIVO]---[Cuidando|Gisele]
[CONSELHO DELIBETATIVO]---[Open Data Index BR|Ariel]
[CONSELHO DELIBETATIVO]---[GastosAbertos|Thiago Rondon]
```
