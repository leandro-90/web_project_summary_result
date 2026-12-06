<div align="center">

# Results Summary

**Componente web responsivo de resumo de resultados, com dados carregados a partir de um arquivo JSON.**

[![Demo online](https://img.shields.io/badge/demo-GitHub%20Pages-2ea44f?style=for-the-badge&logo=github)](https://leandro-90.github.io/web_project_summary_result/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

<img src="preview.jpg" alt="Pré-visualização do projeto Results Summary" width="720">

</div>

---

## Sobre o projeto

O **Results Summary** é uma página estática que apresenta o resumo de um resultado: uma pontuação geral e o desempenho por categoria. O conteúdo é separado da estrutura. Os valores ficam em `data.json`, o que permite alterar os dados sem mexer no HTML.

O projeto é publicado no GitHub Pages e foi pensado para exercitar layout responsivo, organização de arquivos e boas práticas de front-end.

## Demonstração

**[Acessar o projeto online](https://leandro-90.github.io/web_project_summary_result/)**

## Funcionalidades

- Layout responsivo, que se adapta a telas pequenas e grandes
- Dados desacoplados da interface, em `data.json`
- Guia de estilo documentado em `style-guide.md`
- Referências de design versionadas na pasta `design/`
- Publicação simples e sem build, via GitHub Pages

## Tecnologias

| Camada | Tecnologia |
| --- | --- |
| Estrutura | HTML5 |
| Estilo | CSS3 |
| Dados | JSON |
| Interatividade | JavaScript |
| Hospedagem | GitHub Pages |

## Estrutura do repositório

```text
web_project_summary_result/
├── assets/            # Imagens, ícones e demais recursos estáticos
├── design/            # Referências visuais do layout
├── .gitignore
├── data.json          # Dados exibidos na página
├── index.html         # Página principal
├── preview.jpg        # Imagem de pré-visualização
└── style-guide.md     # Cores, tipografia e diretrizes de estilo
```

## Como executar localmente

Não há dependências nem etapa de build.

```bash
# 1. Clone o repositório
git clone https://github.com/leandro-90/web_project_summary_result.git

# 2. Entre na pasta
cd web_project_summary_result

# 3. Sirva os arquivos com um servidor local
python3 -m http.server 8000
```

Depois, abra `http://localhost:8000` no navegador.

> Use um servidor local em vez de abrir o `index.html` direto no navegador. Os navegadores costumam bloquear a leitura de arquivos JSON via `file://`.

## Personalização

- **Dados:** edite o `data.json` para alterar categorias e pontuações exibidas.
- **Visual:** consulte o `style-guide.md` antes de mudar cores, fontes ou espaçamentos.

## Aprendizados

- Estruturação semântica de uma página com HTML5
- Construção de layouts responsivos com CSS
- Separação entre conteúdo (JSON) e apresentação
- Publicação de sites estáticos com GitHub Pages

## Autor

**Leandro Ferreira do Nascimento**

[![GitHub](https://img.shields.io/badge/GitHub-leandro--90-181717?style=flat-square&logo=github)](https://github.com/leandro-90)
