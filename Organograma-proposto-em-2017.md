Baseado no [[Organograma OKBR até 2016]], extensões naturais e já prevendo responsabilizações mais explícitas por Regimento Interno.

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

-----

Versão final!

```
[note: Organograma proposto da OKBr. Em caixas azuladas os elementos previstos pelo Estatuto, em violeta os departamentos, em esverdeado as caixas agrupadoas.{bg:peachpuff}]

[ASSEMBLEIA|membros efetivos{bg:skyblue}]
[CONSELHO DELIBETATIVO|*Bruna;Anna;Everton;Fernando;Luciano;Rodrigo;Tiago{bg:skyblue}]
[CONSELHO FISCAL|Célio;Filippe;Oda{bg:skyblue}]
[DIRETORIA EXECUTIVA|Ariel{bg:skyblue}]

[Plataforma de Projetos{bg:yellowgreen}]
[Programas Contínuos{bg:yellowgreen}]

[Departamento de Finanças{bg:violet}]
[Departamento de Comunicação{bg:violet}]
[Departamento de Infraestrutura e Transparência{bg:violet}]


[ASSEMBLEIA]---[CONSELHO DELIBETATIVO]
[ASSEMBLEIA]---[CONSELHO FISCAL]

[CONSELHO DELIBETATIVO]---[DIRETORIA EXECUTIVA]
[CONSELHO DELIBETATIVO]---[Programas Contínuos]

[CONSELHO FISCAL]---[Departamento de Infraestrutura e Transparência|Peter]

[DIRETORIA EXECUTIVA]---[Departamento de Comunicação|Elza]
[DIRETORIA EXECUTIVA]---[Departamento de Finanças|Patricia;Raul;Salma]
[DIRETORIA EXECUTIVA]---[Departamento de Infraestrutura e Transparência]
[DIRETORIA EXECUTIVA]---[Plataforma de Projetos]

[Plataforma de Projetos]---[EuVoto|Ariel]
[Plataforma de Projetos]---[QueriDO|Bruna]
[Plataforma de Projetos]---[...|...]

[Programas Contínuos]---[Escola de Dados|Natália]
[Programas Contínuos]---[Open Data Index BR|Ariel]
[Programas Contínuos]---[Gastos Abertos|Thiago]
[Programas Contínuos]---[etc|etc]
```

![](https://yuml.me/c6713235)

Ou expandindo com programas e projetos:

![](https://yuml.me/39019ce2)

----

Versão compacta:
![](https://yuml.me/694f53d5)
```
[ASSEMBLEIA|~30 membros efetivos{bg:skyblue}]
[CONSELHO DELIBETATIVO|~7 conselheiros{bg:skyblue}]
[CONSELHO FISCAL|~3 conselheiros{bg:skyblue}]
[DIRETORIA EXECUTIVA|2 diretores remunerados{bg:skyblue}]

[Plataforma de Projetos|Comitê de ativos{bg:yellowgreen}]
[Programas Contínuos|Comitê de ativos{bg:yellowgreen}]

[Departamento de Finanças|1 escrit. contábil{bg:violet}]
[Departamento de Comunicação|1+ RH remunerado{bg:violet}]
[Departamento de Infraestrutura e Transparência|1  RH remunerado{bg:violet}]

[ASSEMBLEIA]---[CONSELHO DELIBETATIVO]
[ASSEMBLEIA]---[CONSELHO FISCAL]

[CONSELHO DELIBETATIVO]---[DIRETORIA EXECUTIVA]
[CONSELHO DELIBETATIVO]---[Programas Contínuos]

[CONSELHO FISCAL]---[Departamento de Infraestrutura e Transparência]

[DIRETORIA EXECUTIVA]---[Departamento de Comunicação]
[DIRETORIA EXECUTIVA]---[Departamento de Finanças]
[DIRETORIA EXECUTIVA]---[Departamento de Infraestrutura e Transparência]
[DIRETORIA EXECUTIVA]---[Plataforma de Projetos]
```

https://yuml.me/0ba65a2b


-----

## Resumo da parte estática (azul) 

![](https://yuml.me/96da0716)
```
[ASSEMBLEIA{bg:skyblue}]
[CONSELHO DELIBETATIVO{bg:skyblue}]
[CONSELHO FISCAL{bg:skyblue}]
[DIRETORIA EXECUTIVA{bg:skyblue}]

[ASSEMBLEIA]---[CONSELHO DELIBETATIVO]
[ASSEMBLEIA]---[CONSELHO FISCAL]

[CONSELHO DELIBETATIVO]---[DIRETORIA EXECUTIVA]

```

Resumo2

```

[ASSEMBLEIA|~30 membros efetivos{bg:skyblue}]
[CONSELHO DELIBETATIVO|~7 conselheiros{bg:skyblue}]
[CONSELHO FISCAL|~3 conselheiros{bg:skyblue}]

[DIRETORIA EXECUTIVA|2 diretores{bg:skyblue}]

[ASSEMBLEIA]---[CONSELHO DELIBETATIVO]
[ASSEMBLEIA]---[CONSELHO FISCAL]

[CONSELHO DELIBETATIVO]---[DIRETORIA EXECUTIVA]

[Departamento de Finanças|1 escrit. contábil{bg:violet}]
[Departamento de Comunicação|1 RH remunerado{bg:violet}]

[DIRETORIA EXECUTIVA]---[Departamento de Comunicação]
[DIRETORIA EXECUTIVA]---[Departamento de Finanças]
```


------

## Final de 2017

```
[ASSEMBLEIA|~30 membros efetivos{bg:skyblue}]
[CONSELHO DELIBERATIVO|~7 conselheiros{bg:skyblue}]
[CONSELHO FISCAL|~3 conselheiros{bg:skyblue}]
[DIRETORIA EXECUTIVA E ADJUNTA|2 diretores remunerados{bg:skyblue}]

[ASSEMBLEIA]---[CONSELHO DELIBERATIVO]
[ASSEMBLEIA]---[CONSELHO FISCAL]
[CONSELHO DELIBERATIVO]---[DIRETORIA EXECUTIVA E ADJUNTA]

[Departamento de Finanças|1 escrit. contábil{bg:violet}]
[Departamento de Comunicação|1 RH remunerado{bg:violet}]

[DIRETORIA EXECUTIVA E ADJUNTA]---[Departamento de Comunicação]
[DIRETORIA EXECUTIVA E ADJUNTA]---[Departamento de Finanças]
[Departamento de Infraestrutura e Transparência|1  RH remunerado{bg:violet}]
[CONSELHO FISCAL]---[Departamento de Infraestrutura e Transparência]
[DIRETORIA EXECUTIVA E ADJUNTA]---[Departamento de Infraestrutura e Transparência]
```

