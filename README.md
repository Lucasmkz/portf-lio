# Portfólio — Lucas Markovicz Costa

Portfólio pessoal em página única, sem dependências e sem etapa de build.
Estudante de Sistemas de Informação na Universidade Positivo.

**Site:** `site.html` — basta abrir no navegador.

## Estrutura

Tudo vive em um único arquivo, [`site.html`](site.html):

| Parte | Onde fica |
|---|---|
| Tokens de cor (claro/escuro) | bloco `:root` no topo do `<style>` |
| Navegação e botão de tema | `<header class="nav">` |
| Hero | `<section class="hero">` |
| Sobre | `<section id="sobre">` |
| Projeto em destaque (VEXO) | `<section id="vexo">` |
| Outros projetos | `<section id="projetos">` |
| Habilidades | `<section id="habilidades">` |
| Contato | `<section id="contato">` |
| Scripts (tema, animação, nav ativa) | `<script>` no final |

O tema escuro tem três estados: segue o sistema por padrão, e a escolha manual
fica salva em `localStorage` sob a chave `tema`.

## Conteúdo

O destaque é o **VEXO**, marketplace de fretes sob demanda desenvolvido em equipe
de 6 pessoas na Universidade Positivo, em duas disciplinas:

- **Prototipagem de Sistemas Computacionais** — engenharia de requisitos, BPMN,
  casos de uso UML, DFD, Business Model Canvas, documentação ABNT.
- **Interface e Jornada do Usuário** — pesquisa qualitativa, personas, jornada,
  design system e protótipo navegável no Figma.

Atuação neste projeto: **Pesquisa & Requisitos**.

Links do projeto:
- [Protótipo navegável (Figma)](https://www.figma.com/proto/bLbZSOqiDqZxzK5Bm23Wim/VEXO)
- [Projeto no Figma](https://www.figma.com/design/bLbZSOqiDqZxzK5Bm23Wim/VEXO)
- [Documentação completa (Drive)](https://drive.google.com/drive/folders/1LR4ae_oHvidcsAeokTKFTzEBat0LCYO8)

## Pendências

Marcadas no HTML com o comentário `EDITE:` — busque por esse texto no arquivo.

- [ ] E-mail de contato (aparece no hero e na seção Contato)
- [ ] URL do LinkedIn
- [ ] URL do GitHub
- [ ] Card "Gem personalizado no Google Gemini" — nome real do Gem, o que ele faz e o link
- [ ] Card "Lógica de programação e algoritmos" — descrição dos exercícios e link do repositório
- [ ] Conferir a contagem de requisitos: o documento de requisitos lista 28 RF / 10 RNF,
      o Refinamento Fase 3 lista 30 RF / 8 RNF. O site usa os números da Fase 3.

## Ideias para depois

- [ ] Capturas de tela das telas do VEXO nos cards (hoje o projeto é só texto)
- [ ] Publicar via GitHub Pages
- [ ] Separar CSS e JS em arquivos próprios caso o site cresça
- [ ] Versão em inglês
