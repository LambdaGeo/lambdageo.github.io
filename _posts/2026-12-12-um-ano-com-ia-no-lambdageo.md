---
layout: post
title: "Um ano depois: o que a IA fez, e o que ficou comigo, no LambdaGeo"
date: 2026-12-12
categories: news
tags: [ia, lambdageo, software-de-pesquisa, ciencia-aberta, retrospectiva]
permalink: /blog/um-ano-com-ia-no-lambdageo/
description: "Balanço de 2026: do lançamento do site em março ao DisSModel no JOSS, o que mudou quando a IA entrou no trabalho do grupo e o que continuou sendo trabalho meu."
author: Sergio Souza Costa
---

Em março, contei aqui [como comecei a usar IA para dar o último passo em projetos do grupo]({% post_url 2026-03-05-launching-lambdageo-site %}): documentação, empacotamento e submissão de ferramentas que alunos tinham deixado quase prontas. Naquele post eu falava de duas semanas de trabalho. Agora o ano está fechando e quero fazer o balanço: o que saiu, o que a IA fez, o que continuou comigo e o que muda em 2027.

## O que saiu em 2026

- **DisSModel no JOSS.** O artigo do framework foi submetido em fevereiro e publicado em 4 de dezembro no _Journal of Open Source Software_ ([doi:10.21105/joss.10827](https://doi.org/10.21105/joss.10827)).
- **Um ecossistema em volta do DisSModel.** O [DisSLUCC](https://pypi.org/project/disslucc/), para mudança de uso e cobertura da terra, e o [DisSCube](https://pypi.org/project/disscube/), para cubos de dados descritos em TOML, estão no PyPI. Em 9 de dezembro saíram as extensões [dissmodel-ca](https://pypi.org/project/dissmodel-ca/), [dissmodel-sysdyn](https://pypi.org/project/dissmodel-sysdyn/) e [dissmodel-abm](https://pypi.org/project/dissmodel-abm/), com os 41 modelos dos pacotes `ca`, `sysdyn` e `logo` do TerraME portados para Python.
- **Dois artigos submetidos.** Mandei para revistas internacionais dois artigos que usam o ecossistema DisSModel. Agora é esperar a revisão.
- **Verificação contra o original.** Os modelos portados foram rodados lado a lado com o TerraME 2.0.1. Nos determinísticos, comparo os números passo a passo. Nos que têm sorteio, comparo distribuições de muitas execuções, com critérios escritos antes de rodar e com controles negativos: versões erradas de propósito, que o teste precisa reprovar.
- **Livros abertos.** São [oito livros em português](/ebooks/) na organização lambdageo-edu, de programação em C a compiladores com nand2tetris, todos ainda em revisão. <!-- PARA VOCÊ DECIDIR: confirmar se todos os oito foram escritos com apoio de IA, como diz o de Desenvolvimento de Software, para poder escrever isso aqui. -->
- **Registros no INPI.** O QGISSPARQL e o rdfmapper, dois dos projetos que eu citava no post de março, foram registrados como software no INPI.
- **O grupo cresceu.** Recebemos três bolsistas de iniciação científica (PIBIC e PIBITI), que vão trabalhar no ecossistema DisSModel.
- **O grupo na rede.** O domínio lambdageo.ufma.br, este site e o blog, com tutoriais de Haskell, Clojure e Elixir para as disciplinas.

<!--
PARA VOCÊ DECIDIR, antes de publicar. Itens do planejamento que deixei de fora por não parecerem públicos:
- Nomes das revistas dos artigos submetidos e os artigos em escrita (dados abertos, EcoSense).
- Nomes dos bolsistas e dos alunos (artigos do Thomas e do Luís Fernando).
- O pedido de registro do fielddash, ainda em andamento.
- A contagem de repositórios do ano (75 criados, 54 públicos), que revela quantos são privados.
- Cotidia e IQITech.
-->

## O que a IA fez

Ela fez muito do trabalho que antes travava os projetos no último passo. Escreveu e traduziu documentação, preparou pacotes para o PyPI e para o repositório de plugins do QGIS, ajudou a portar código, escreveu testes e scripts de comparação e rascunhou capítulos dos livros. Até este site passou por ela esta semana: a IA tirou as páginas de exemplo do tema que ainda estavam no ar e preparou as mudanças para eu revisar antes de entrarem.

<!-- PARA VOCÊ DECIDIR: confirmar esta lista. Só você sabe o que a IA fez de fato em cada frente (por exemplo, se ela portou os modelos do TerraME ou só ajudou nos testes). Melhor uma lista menor e exata. -->

O ganho é real. Coisas que ficariam paradas por falta de uma tarde livre andaram. Mas o ganho tem um preço que não aparece no primeiro dia: cada coisa criada precisa ser revisada, entendida e mantida por alguém.

## O que ficou comigo

- **Decidir o que construir.** A IA aceita qualquer pedido. Escolher o que vale um repositório, e o que deve ficar parado, continuou sendo trabalho meu.
- **Dizer o que conta como certo.** Um port do TerraME "funcionar" não diz nada. O que dá confiança é ter a referência do próprio TerraME, escolher antes o que vou comparar e quanto de diferença aceito, e ver o teste reprovar uma versão errada.
- **Revisar e responder pelo resultado.** Como escrevi no [post sobre vibe coding]({% post_url 2026-12-06-nao-codificar-outra-vez %}), com a IA quem entrega responde pelo que entrega. Meu nome está no artigo, no pacote e no livro.
- **Conversar com as pessoas.** Coautores, alunos e quem usa as ferramentas. Nenhuma parte disso foi delegada.

## O que me preocupa

Criar ficou barato. Um repositório novo, um pacote novo, um capítulo novo custam poucas horas. Manter não ficou mais barato. Só o ecossistema DisSModel já tem cerca de 30 repositórios, e o grupo é pequeno. A velocidade também acumula decisões que ninguém avaliou, e foi a parte do ano em que mais precisei frear.

## O que muda em 2027

A regra para o ano que vem é simples: não abrir repositórios novos, salvo os de artigos, e transformar o que já existe em resultado. Isso quer dizer documentação, gente usando as ferramentas e artigos que mostrem para que elas servem. Em fevereiro começo a disciplina de Projeto e Desenvolvimento de Software, e este balanço vai entrar na conversa com a turma.

Se você usa alguma das ferramentas ou dos livros, ou encontrou um erro, abra uma issue ou escreva para lambdageo@ufma.br. Esse retorno vale mais que qualquer repositório novo.

---

_Stay curious, stay functional._
