Baseado no [[Organograma hoje]], extensões naturais e já prevendo responsabilizações mais explícitas por Regimento Interno.

[ ![](https://yuml.me/4acfc98d) ](https://yuml.me/4acfc98d)

Inclusões:

* *Transparência*: dá um significado maior ao Conselho Fiscal, e garante o Diário Oficial.
* *Suporte*: mantém a infraestrutura, apoia a Comunicação, a Transparência e a Plataforma de Projetos.
* *Captação*: prospecção e captação de investidores e parceiros.
* *Programas contínuos*: definem-se na estrutura e formalizam-se, cada qual com seu Regimento Interno autônomo.
* *Incubadora de programas e projetos*: separação dos projetos e programas maduros.

[ ![](https://yuml.me/dbede45a) ](https://yuml.me/dbede45a)

Código-fonte para dos diagramas, gerados por http://yuml.me 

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

[DIRETOR EXECUTIVO]---[COMUNICAÇÃO]
[DIRETOR EXECUTIVO]---[CONTADORES]
[DIRETOR EXECUTIVO]---[SUPORTE|Peter]
[DIRETOR EXECUTIVO]---[CAPTAÇÃO|Tom;Ariel]
[DIRETOR EXECUTIVO]---[TRANSPARÊNCIA|Peter]
[CONSELHO FISCAL]---[TRANSPARÊNCIA]

[DIRETOR EXECUTIVO]---[Plataforma de Projetos]
[Plataforma de Projetos]---[EuVoto]
[Plataforma de Projetos]---[QueriDO|Peter;Bruna]
[Plataforma de Projetos]---[ETC|etc]

[CONSELHO DELIBETATIVO]---[Programas contínuos]
[Programas contínuos]---[Serenata de amor|Cabral;etc.]
[Programas contínuos]---[GastosAbertos|Thiago Rondon]
[Programas contínuos]---[Escola de Dados|Natália]
[Programas contínuos]---[Cuidando|Gisele]
[Programas contínuos]---[Open Data Index|Ariel]

[CONSELHO DELIBETATIVO]---[Incubadora de programas e projetos]
[Incubadora de programas e projetos]---[CienciaAberta|Abdo]
[Incubadora de programas e projetos]---[OFICIAL.NEWS|Peter]
[Incubadora de programas e projetos]---[...|...]
```
