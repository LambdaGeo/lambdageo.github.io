---
layout: about
title: About
permalink: /
subtitle: >
  <a href="https://www.ufma.br">UFMA</a> · Computer Engineering · 
  Geotechnology & Applied Computing · 
  <a href="https://dissmodel.github.io/">DisSModel Ecosystem</a>

profile:
  align: right
  image: logo-icon.png
  image_circular: false
  more_info: >
    <p><strong>LambdaGeo</strong> — Research Group</p>
    <p>lambdageo@ufma.br</p>
    <p>UFMA — São Luís, MA, Brazil</p>
    <p><a href="http://dgp.cnpq.br/dgp/espelhogrupo/771872">CNPq Directory of Research Groups</a></p>
    <p><a href="https://github.com/LambdaGeo">LambdaGeo</a> · 
       <a href="https://github.com/DisSModel">DisSModel</a></p>

selected_papers: true
social: true


latest_posts:
  enabled: true
  scrollable: true
  limit: 3
  heading: "Recent Updates"
---

**LambdaGeo** is a research group at the **Federal University of Maranhão (UFMA)** working at the intersection of **Computer Engineering**, **Geosciences**, and **Open Science**, registered in the [CNPq Directory of Research Groups](http://dgp.cnpq.br/dgp/espelhogrupo/771872).

We develop reproducible, open-source tools for spatial simulation, semantic data integration, and environmental modeling — and we publish all our teaching materials as free, open books.

> 🇧🇷 **Em português:** o **LambdaGeo** é um grupo de pesquisa da Universidade Federal do Maranhão (UFMA), registrado no Diretório de Grupos de Pesquisa do CNPq. Desenvolvemos ferramentas abertas e reprodutíveis para simulação espacial, integração de dados semânticos e modelagem ambiental, como o DisSModel, e publicamos nossos materiais de ensino como livros abertos. Os posts do [blog](/blog/) são em português.

> _How can geospatial models be built so that others can understand, reuse, and trust them?_

---

## 🔬 Research Areas

### 🌍 Dynamic Spatial Modelling

Our flagship research area — modern, Python-native tools for discrete spatial simulation (Cellular Automata, System Dynamics, and Land Use & Cover Change).

_SDGs: 13 Climate Action · 14 Life Below Water · 15 Life on Land_

**Main project: [DisSModel](https://dissmodel.github.io/) and [DisSLUCC](https://dissmodel.github.io/disslucc/)** — an independent Python alternative to INPE's TerraME/LuccME, which remain the reference.

**[🔗 dissmodel.github.io](https://dissmodel.github.io/)** · [GitHub Organization](https://github.com/DisSModel) · `pip install dissmodel`

> ##### 🗺️ Repository map
>
> DisSModel spans two GitHub organizations: the packages live in [DisSModel](https://github.com/DisSModel), and the reference outputs, benchmarks, study cases, workflow and book live here in [LambdaGeo](https://github.com/LambdaGeo). The **[repository map](https://dissmodel.github.io/repository-map.html)** shows how they all connect, from the TerraME/LuccME reference to the open-data workflow.
{: .block-tip }

_Declarative TOML pipelines turn open data into model-ready grids, and the model components are checked against TerraME/LuccME reference outputs. Every experiment records SHA-256 checksums, TOML specs, and Git commits for full reproducibility._

**Textbooks** (open-access, in Portuguese — see the [Geospatial Track](/ebooks/)):

- **[Introdução ao Geoprocessamento e Sensoriamento Remoto](https://lambdageo-edu.github.io/book-geoprocessamento-e-sensoriamento-remoto/)** — the entry point: remote sensing with Google Earth Engine and spatial databases with PostGIS and QGIS.
- **[Geospatial Modeling with Python](https://lambdageo.github.io/geospatial-modeling-python/)** — a didactic textbook covering geospatial Python from scratch; chapters 1–16 are independent of DisSModel.

> DisSModel builds on two decades of prior work: **TerraTranslator** (Lima Júnior, 2002; with Gilberto Câmara) → **TerraHS** (2005, models as verifiable artifacts) → **TerraME / LuccME** (2007–10, INPE, spatially explicit dynamic models) → **DisSModel** (2024–26, Python, FAIR, verified against TerraME/LuccME).

---

## 🌱 Other Areas of Interest

Ongoing interests with less active focus today, but part of the group's intellectual lineage.

### 🔗 Semantic Web & Geoinformatics

We bridge **Linked Open Data (LOD)** with **Geographic Information Systems (GIS)** to enable interoperable, FAIR-compliant spatial research:

_SDGs: 9 Industry, Innovation and Infrastructure · 16 Peace, Justice and Strong Institutions (public access to information)_

| Project        | Description                                        | Link                                              |
| -------------- | -------------------------------------------------- | ------------------------------------------------- |
| **rdfmapper**  | Declarative Object-RDF Mapper for Python           | [GitHub](https://github.com/LambdaGeo/rdfmapper)  |
| **QGISSPARQL** | Bridge Triple Stores ↔ QGIS for semantic mapping   | [GitHub](https://github.com/LambdaGeo/qgissparql) |
| **DBCells**    | Publish spatial modeling data as Linked Data cubes | [GitHub](https://github.com/LambdaGeo/dbcells)    |

> _These projects feed into DisSModel's provenance layer._

_Roots trace back to **TerraTranslator** (Lima Júnior, 2002; with Gilberto Câmara), a tool for converting geographic data formats. Rovedy A. B. Silva's 2003 master's dissertation (INPE, advised by Antônio Miguel Monteiro) extended it to export to **GeoBR** and **GML 3.0** — early work on ontologies and interoperable semantics for geographic data in Brazil, predating today's widespread use of GML._

### λ Functional Programming

_SDG: 4 Quality Education_

**[TerraHS](https://github.com/LambdaGeo/terrahs)** (2005–2009) — an early vision of scientific models as verifiable, executable artifacts in Haskell. Now fully **rewritten in pure Haskell**, dropping the original FFI dependency on TerraLib: same geometry, spatial predicates, and generalized map algebra, built from scratch with no system dependencies. Used as teaching material for both **functional programming** and **GIS** courses.

**[PlayReg](https://github.com/LambdaGeo/playreg)** — a regex engine built on Brzozowski derivatives, following the _"A Play on Regular Expressions"_ functional pearl, generalized via a Semiring abstraction to compute acceptance, match counts, or submatch positions.

**Textbook**: **[Introdução à Programação Funcional](https://lambdageo-edu.github.io/book-introducao-a-programacao-funcional/)** (Haskell/Clojure/Elixir) — part of the Computing Core series in our open-access [Computing Track](/ebooks/).

---

## 👥 People

**[Prof. Sérgio Souza Costa](/people/sergio-costa/)** — Principal Investigator  
Associate Professor of Computer Engineering, UFMA · PPGC&TAmb 
Focus: reproducible geospatial modeling, functional programming, FAIR data infrastructure.

[All members and full profiles →](/people/)

### Teaching Materials & Course Activities

> Our full teaching materials live in the open-access books of the [e-books](/ebooks/) page (published under **lambdageo-edu**). **Notion** is used only to post course activities and basic course information:  
> [profsergiocosta.notion.site](https://profsergiocosta.notion.site)

### Join LambdaGeo

We welcome motivated **PIBIC** and **master's** students interested in:

- Python for scientific computing
- GIS, remote sensing, and spatial analysis
- Reproducibility, FAIR principles, and open science
- Software engineering for research software

📧 _Contact: [lambdageo@ufma.br](mailto:lambdageo@ufma.br) with a brief note about your background and interests._

---

## 🤝 Partners & Affiliations

- **[UFMA](https://www.ufma.br)** — Federal University of Maranhão
- **[INPE](http://www.inpe.br/)** — National Institute for Space Research (Brazil)
- **PPGC&TAmb** — [Graduate Program in Environmental Science & Technology](https://ppgctamb.ufma.br/)


---

## 📡 Stay Connected

- **Research code**: [github.com/LambdaGeo](https://github.com/LambdaGeo) · [github.com/DisSModel](https://github.com/DisSModel)
- **Software**: [LambdaGeo tools and packages](/software/) · [DisSModel ecosystem](https://dissmodel.github.io/)
- **Publications**: [Selected papers and full list](/publications/)
- **Teaching materials**: [Open-access e-books](/ebooks/)
- **Registration**: [CNPq Directory of Research Groups](http://dgp.cnpq.br/dgp/espelhogrupo/771872)
- **Email**: [lambdageo@ufma.br](mailto:lambdageo@ufma.br) (group) · [sergio.costa@ufma.br](mailto:sergio.costa@ufma.br) (Principal Investigator)

> _"Do dado aberto ao modelo verificado, em código que qualquer um pode rodar."_  
> _("From open data to a verified model, in code anyone can run.")_  
> — **LambdaGeo**
