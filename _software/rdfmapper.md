---
layout: software
title: rdfmapper
description: A declarative Object-RDF Mapper for Python to map classes to RDF graphs.
importance: 4
category: Libraries
github: https://github.com/lambdageo/rdfmapper
kind: "Python library"
img: "assets/img/software/rdfmapper-cover.png"
pypi: "https://pypi.org/project/rdfmapper/"
citation: 'Costa, S. S., Goiabeira, F. dos S., Sousa, S. M. de, & Sousa, M. V. D. (2026). <em>rdfmapper: A Declarative Object-RDF Mapper for Python</em> (Version 0.2.0) [Computer software]. Federal University of Maranhão (UFMA). INPI Registration BR512026003841-3. <a href="https://github.com/lambdageo/rdfmapper">https://github.com/lambdageo/rdfmapper</a>'
---

## Overview

**Creators**: [Sérgio Souza Costa](https://github.com/profsergiocosta), [Felipe dos Santos Goiabeira](https://github.com/felipeguii), Suelen Melo de Sousa, and Mateus Vitor Duarte Sousa

**rdfmapper** is a declarative Object-RDF Mapper for Python. It allows you to map Python classes to RDF graphs using decorators, inspired by ORM frameworks such as JPA and SQLAlchemy, without requiring you to write SPARQL or manipulate triples manually.

---

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    <img src="https://img.shields.io/pypi/v/rdfmapper" alt="PyPI">
    <img src="https://img.shields.io/github/license/lambdageo/rdfmapper" alt="License">
    <img src="https://img.shields.io/pypi/pyversions/rdfmapper" alt="Python Versions">
    <img src="https://github.com/lambdageo/rdfmapper/actions/workflows/ci.yml/badge.svg" alt="Tests">
  </div>
</div>

---

## Features

- **Declarative Mapping:** Use decorators to map Python classes to RDF types and predicates.
- **Relationship Support:** Built-in support for `one-to-one` and `one-to-many` relationships.
- **Automatic Validation:** Generate SHACL shapes automatically from your class metadata.
- **Dynamic Queries:** Built-in `RDFRepository` for `find_by_*` and `count_by_*` queries without manual SPARQL.
- **Type Awareness:** Automatic conversion for `int`, `float`, `bool`, `date`, and `datetime`.

---

## Installation

You can install the package directly from PyPI:

```bash
pip install rdfmapper
```
