---
layout: post
title: "Não codificar, outra vez? O que muda e o que fica"
date: 2026-12-06
categories: ensino
tags: [desenvolvimento-de-software, ia, vibe-coding, ensino, brooks]
permalink: /blog/nao-codificar-outra-vez/
description: "Das ondas de 'não codificar' ao vibe coding: o que muda e o que fica no projeto de software quando a IA entra no time e os recursos continuam limitados."
author: Sergio Souza Costa
---

Em fevereiro vou dar, pela primeira vez, a disciplina Projeto e Desenvolvimento de Software, na Engenharia da Computação da UFMA. Escrevo antes das aulas para organizar o que penso e abrir a conversa. É um desafio dar esta aula agora. Eu amo programar, mas faço isso em pesquisa e por hobby, não em grande escala nem em grandes empresas. Falo de um lugar específico e quero ouvir quem trabalha em outros.

## De onde eu venho

Conheci a programação em 1999, há mais de 26 anos, com um CD de Delphi. Em 2000, no curso de processamento de dados, alguns professores diziam que o curso não era sobre programar. O valor estava em entender o negócio.

Isso refletia as empresas. Desenvolver era mais simples: sistemas desktop, poucas tecnologias e uma só ferramenta, como Delphi ou Visual Basic, que resolvia tudo, no auge do RAD. A TI era vista como área de apoio, muitas vezes entregue a terceiros. No mestrado, no INPE, vi o outro lado: na ciência, era preciso escrever algoritmos.

Na minha percepção, isso mudou ao longo dos anos 2010, com web, celular e nuvem, e se acelerou na pandemia. A tecnologia virou o diferencial, e empresas de outros ramos passaram a se comportar como empresas de tecnologia. A pilha de tecnologias cresceu: hoje um simples CRUD exige interface web, servidor, banco de dados, autenticação, contêineres, entrega contínua e nuvem. Mais complexidade pediu mais codificação, e o terminal preto (a linha de comando) voltou.

Agora ouvimos, de novo, que vamos deixar de codificar. A IA tira parte do código, mas não tira a complexidade da pilha, nem a dificuldade de decidir o que usar e como juntar. Em termos de Brooks, escrever cada peça é esforço acidental, e escolher e integrar as peças certas me parece mais próximo da dificuldade essencial. Daí o pêndulo: a ideia de que o valor está fora do código já apareceu na minha vida, e o pêndulo voltou.

## Não é a primeira onda

Fortran e COBOL, nos anos 1950, já prometiam isso. Vieram as linguagens de quarta geração, o CASE, o RAD, o MDA, o _low-code_ e agora o _vibe coding_. Em 1986, em "No Silver Bullet", Fred Brooks concluiu que nenhuma tecnologia atacaria a dificuldade essencial: decidir o que construir. Desta vez a ferramenta aceita linguagem natural, o que derruba uma barreira antiga. Em contrapartida, o resultado não é determinístico, e quem pede precisa saber o que quer e conferir o que recebe.

## Os compiladores

Segundo o LWN, Linus Torvalds diz que 100% do código de quem fala em "99% escrito por IA" é escrito por compiladores. Ele estima que a IA multiplique a produtividade por dez e os compiladores, por mil, e, segundo outros relatos, que ela não está mudando a programação. A analogia é boa e tem limites: um compilador é determinístico e tem especificação, e com a IA quem entrega responde pelo resultado.

## Onde o projeto continua valendo

No meu app, ninguém depende de mim, não há prazo nem orçamento, e um erro só afeta a mim. Isso é hobby. Fora dele, os recursos são sempre limitados: pessoas, tempo e dinheiro nunca sobram, e ainda há prazos, usuários reais e um sistema que precisa ser mantido por anos. Isso é, em essência, o que chamamos de projeto: entregar valor com recursos limitados. E isso não muda com a IA.

O que muda é o time. Agora a IA faz parte dele, e ainda não sabemos bem como lidar com isso: o que delegar, como revisar, quem responde pelo resultado, como dividir o trabalho entre pessoas e agentes, como estimar prazo. Além disso, a IA é cara. Assinaturas, uso e tempo de revisão entram na conta do projeto como qualquer outro recurso limitado.

Nesse cenário, a experiência em projeto requer julgamento sobre _trade-offs_, e esse julgamento vem de ver sistemas darem certo e errado ao longo do tempo. É algo que se constrói decidindo, errando e conversando com quem vive o problema. A IA acelera a geração de código, e com ela o acúmulo de decisões ruins quando ninguém as avalia. É disso que trata a disciplina.

## Como estou me preparando

Estou me preparando em três frentes. Primeiro, estou construindo por _vibe coding_ um app que queria fazer havia uns dez anos. Sou o único usuário, numa rede privada, um contexto de baixo risco em que eu não tomaria as mesmas decisões se ele tivesse milhares de usuários. Como sou eu quem decide o que ele faz, ele ganhou coerência, e isso me lembrou a integridade conceitual de Brooks.

Segundo, estou reescrevendo o livro aberto [_Desenvolvimento de Software_](https://lambdageo-edu.github.io/book-desenvolvimento-de-software/), que está sendo construído com apoio de inteligência artificial, a partir de alguns materiais meus, e revisado por mim, o que está dito na primeira página. Ele discute o uso de IA em cada etapa e o ilustra com um exemplo único, o TaskFlow. Críticas e sugestões são bem-vindas.

Por fim, estou lendo e relendo livros que envelheceram bem: os textos de Brooks, _The Pragmatic Programmer_, _The Missing README_, _Refactoring_ e _Working Effectively with Legacy Code_.

## O que não sei, e como serão as aulas

Não sei quanto do que se ensina hoje será esquecido em cinco anos, se aprender a programar antes de usar IA continua sendo o melhor caminho, nem como avaliar quem usa IA bem. Também não sei como isso é em grandes empresas.

As aulas terão muita discussão. Vou apresentar técnicas e discutir cada uma, porque nada é "by the book": a ideia é reconhecer a importância de cada uma, entender o contexto e ajustar. Quero praticar decidir e registrar decisões. As regras para o uso de IA ainda estão em construção.

## Para conversarmos

1. Você já usou IA para programar? O que funcionou e o que deu errado?
2. Se um programa funciona mas você não sabe por quê, ele está pronto?
3. Qual foi a decisão de tecnologia mais difícil num projeto seu?
4. O que quem desenvolve software ainda precisará saber fazer daqui a dez anos?
5. O código vai perder valor, como já se dizia nos anos 2000, ou o pêndulo vai voltar?

## Referências

- BROOKS, F. P. _No Silver Bullet: Essence and Accident in Software Engineering_. IEEE Computer, 1987.
- BROOKS, F. P. _The Mythical Man-Month_. Addison-Wesley, 1975.
- BROCKMEIER, J. [Dirk and Linus discuss AI and kernel development](https://lwn.net/Articles/1073761/). LWN.net, 25 maio 2026 (Open Source Summit North America).
- Outros relatos da mesma fala de Torvalds: [Techstrong.ai](https://techstrong.ai/articles/open-source-makes-bugs-shallow-linus-torvalds-says-ai-makes-them-public/), [OfficeChai](https://officechai.com/ai/get-angry-when-people-say-90-of-our-code-written-by-ai-because-100-of-it-was-already-written-by-compilers-linus-torvalds/).
- [Vibe coding, Wikipedia](https://en.wikipedia.org/wiki/Vibe_coding).
