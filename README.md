# LambdaGeo — site do grupo de pesquisa

Código do site do **LambdaGeo**, grupo de pesquisa em Computação e Geotecnologias da Universidade Federal do Maranhão (UFMA).

Site no ar: <https://lambdageo.ufma.br>

## Onde fica cada conteúdo

| O quê                    | Onde                                  |
| ------------------------ | ------------------------------------- |
| Página inicial           | `_pages/about.md`                     |
| Pessoas                  | `_pages/people.md` e `_pages/people/` |
| Publicações              | `_bibliography/papers.bib`            |
| Projetos                 | `_projects/`                          |
| Software                 | `_software/`                          |
| Apresentações            | `_presentations/`                     |
| Posts do blog            | `_posts/`                             |
| Livros didáticos         | `_pages/ebooks.md`                    |
| Ensino                   | `_pages/teaching.md`                  |
| Configuração geral e SEO | `_config.yml`                         |

## Rodar localmente

Com Docker:

```bash
docker compose pull && docker compose up
# o site abre em http://localhost:8080
```

Sem Docker, com Ruby 3.3:

```bash
bundle install
bundle exec jekyll serve
# o site abre em http://localhost:4000
```

## Publicação

Cada push no branch `main` dispara o workflow `deploy.yml`, que monta o site e publica no branch `gh-pages`.

## Tema

O site usa o tema [al-folio](https://github.com/alshedivat/al-folio) (licença MIT, ver `LICENSE`). A documentação do tema continua nos arquivos `INSTALL.md`, `CUSTOMIZE.md`, `QUICKSTART.md`, `FAQ.md` e `TROUBLESHOOTING.md`.
