# leostuker.github.io

![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-leonardo.stuker.nom.br-222222?logo=githubpages&logoColor=white)
![Python](https://img.shields.io/badge/Python-gerador_estático-3776AB?logo=python&logoColor=white)
![HTML e CSS](https://img.shields.io/badge/HTML_%2B_CSS-puro-E34F26?logo=html5&logoColor=white)

Site pessoal hospedado no GitHub Pages em [leonardo.stuker.nom.br](https://leonardo.stuker.nom.br). Reúne textos e registros sobre computação (`posts-codes/`), fotografia analógica (`posts-fotos/`) e RPG (`posts-rpg/`).

Em vez de depender de um framework externo ou CMS, o repositório mantém um gerador estático próprio em Python (`gerador-site/`) que lê os posts em Markdown, aplica templates HTML e atualiza as páginas de seção e a página inicial.

## Sumário

- [Pré-requisitos](#pré-requisitos)
- [Instalação e execução](#instalação-e-execução)
- [Uso](#uso)
- [Estrutura do projeto](#estrutura-do-projeto)

## Pré-requisitos

- Python 3
- Biblioteca `markdown` instalada via `pip` (`pip install markdown`)

## Instalação e execução

1. Clone o repositório:

```bash
git clone https://github.com/leostuker/leostuker.github.io.git
cd leostuker.github.io
```

2. Instale a dependência do gerador:

```bash
pip install markdown
```

3. Para visualizar o site localmente, sirva a raiz do repositório com o servidor embutido do Python:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000`.

## Uso

Os posts ficam separados por seção em `posts-codes/`, `posts-fotos/` e `posts-rpg/`. O formato base está documentado em `gerador-site/modelo_de_post.md`:

```markdown
sessao = modelo
titulo_sessao = Modelo de post
descricao = Resumo curto do post
data = 07/09/2026

# Título do post

Corpo do texto em Markdown.

[carousel]
url_01	descricao 01
url_02	descricao 02
[/carousel]
```

Os metadados dos artigos publicados são indexados em `gerador-site/dados.jsonl` e os templates ficam em `gerador-site/templates/`. Para rodar os scripts do gerador a partir da pasta `gerador-site/`:

```bash
cd gerador-site
python gerar.py
```

O visual do site está centralizado em `style.css`, usando HTML semântico, CSS puro (tema escuro `#333` com detalhes em `#FFD700` e fonte Ubuntu) e `scripts.js` apenas para interações como o carrossel de fotos.

## Estrutura do projeto

```text
leostuker.github.io/
├── CNAME
├── index.html / index.md
├── codes.html / codes.md
├── fotos.html / fotos.md
├── rpg.html / rpg.md
├── sobre.html / sobre.md
├── 404.html / 404.md
├── header.html
├── footer.html
├── style.css
├── scripts.js
├── posts-codes/
├── posts-fotos/
├── posts-rpg/
└── gerador-site/
    ├── gerar.py
    ├── gerador_post.py
    ├── gerador_paginas.py
    ├── gerador_paginas_auxiliares.py
    ├── dados.jsonl
    ├── modelo_de_post.md
    └── templates/
```
