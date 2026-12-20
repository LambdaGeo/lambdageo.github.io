---
layout: page
permalink: /publications/
title: publications
description: publications by categories in reversed chronological order.
nav: true
nav_order: 2
---

{% include bib_search.liquid %}

<div class="publications">

  <h2 class="category">Theses</h2>
  {% bibliography -f papers -q @phdthesis %}
  {% bibliography -f papers -q @mastersthesis %}

  <h2 class="category">Journals</h2>
  {% bibliography -f papers -q @article %}

  <h2 class="category">Book Chapters</h2>
  {% bibliography -f papers -q @incollection %}

  <h2 class="category">Technical Reports & Manuals</h2>
  {% bibliography -f papers -q @techreport %}

  <h2 class="category">Conferences</h2>
  {% bibliography -f papers -q @inproceedings %}

</div>

## Software & Data

Research software and data workflows archived on Zenodo. Each DOI points to the version listed; the Zenodo page also links to every other version.

| Item | Type | Version | DOI |
| :--- | :--- | :--- | :--- |
| [DisSModel](/software/dissmodel/) | Spatial modeling framework | v0.6.6 | [10.5281/zenodo.23246106](https://doi.org/10.5281/zenodo.23246106) |
| [DisSLUCC](/software/disslucc/) | Land use and cover change library | v0.5.0 | [10.5281/zenodo.23219338](https://doi.org/10.5281/zenodo.23219338) |
| [DisSCube](/software/disscube/) | Declarative spatial data cubes | v0.6.0 | [10.5281/zenodo.23365403](https://doi.org/10.5281/zenodo.23365403) |
| Open LUCC workflow | Land change modeling workflow from open data | v1.2.0 | [10.5281/zenodo.25329965](https://doi.org/10.5281/zenodo.25329965) |
| disscube-grids | Gridded variables from open data | v1.1.0 | [10.5281/zenodo.23502247](https://doi.org/10.5281/zenodo.23502247) |
| [QGISSPARQL](/software/qgissparql/) | QGIS plugin | v0.3.1 | [10.5281/zenodo.23102044](https://doi.org/10.5281/zenodo.23102044) |
| [fielddash](/software/fielddash/) | Field data dashboards | v0.1.1 | [10.5281/zenodo.23210904](https://doi.org/10.5281/zenodo.23210904) |

**Software registrations (INPI):** [QGISSPARQL](/software/qgissparql/), BR512026003805-7 · [rdfmapper](/software/rdfmapper/), BR512026003841-3.
