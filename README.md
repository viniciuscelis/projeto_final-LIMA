# Portfólio Pessoal — Vinicius de Celis

Projeto desenvolvido para a disciplina de **Linguagem de Marcação (LIMA)** por **Vinicius de Celis** (2026).

## Objetivo e Público-Alvo

O portfólio tem como objetivo praticar e demonstrar conhecimentos em estruturação semântica com **HTML5** e estilização avançada com **CSS3**, apresentando minha trajetória, competências e projetos acadêmicos para professores, estudantes e recrutadores da área de Desenvolvimento de Sistemas.

## Tecnologias Utilizadas

- **HTML5**: estrutura semântica (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`).
- **CSS3**: layout responsivo, animações, colunas, gradientes e regras de impressão.
- **JavaScript**: acionamento da impressão (`window.print()`) e rolagem suave entre seções.

## Estrutura de Pastas

```text
projeto/
├── css/
│   └── style.css
├── fonts/
│   └── Oswald/
├── images/
│   ├── image01.png
│   ├── image02.png
│   └── layout.svg
├── documentação.md
├── index.html
└── README.md
```

## Seções do Site

- **Cabeçalho e Menu**: barra superior fixa com navegação para todas as seções.
- **Hero (`#hero`)**: apresentação inicial com nome, área de estudo, listra animada e botão de chamada.
- **Sobre mim (`#sobre`)**: resumo sobre trajetória, interesses na área e objetivos profissionais.
- **Projetos (`#projetos`)**: cards com imagem, descrição, tecnologias e links para os repositórios.
- **Habilidades (`#habilidades`)**: principais tecnologias estudadas (`PHP`, `HTML e CSS`, `PostgreSQL`).
- **Interesses (`#interesses`)**: gostos pessoais (`Video Games`, `Música`, `Filmes e Séries`).
- **Contato (`#contatos`)**: acesso rápido ao perfil no GitHub.
- **Rodapé (`<footer>`)**: identificação, ano, créditos e botão funcional de impressão.

## Recursos de CSS Aplicados

- **Seletores variados**: elemento (`body`, `p`, `h2`), classe (`.card`, `.container`), ID (`#hero`, `#projetos`, `#contatos`), agrupados (`h1, h2, h3`) e avançados (`nav > ul`, `nav a:hover`, `a[target="_blank"]`).
- **4 formatos de cores**: hexadecimal (`#256EFF`), `rgb()`, `rgba()` e `currentColor`.
- **Gradientes (`linear-gradient()`)**: aplicados em `#hero`, `#projetos` e `footer`.
- **CSS Columns (`column-count` e `column-gap`)**: aplicados em **Sobre mim** (`.texto-sobre`) e **Projetos** (`.lista-projetos`).
- **Transformações 2D**: `translate()`, `scale()` e `rotate()` nos cards de **Habilidades** e **Interesses**.
- **Transições (`transition`)**: suavização de `:hover` no menu, no `#hero`, nos botões e nos cards.
- **Animação (`@keyframes`)**: `@keyframes surgirLista` animando a abertura da listra `.divisor-hero` no banner inicial.
- **Border Image (`border-image`)**: borda em gradiente nos cards de `#projetos`.
- **Múltiplos Backgrounds**: combinação de camadas `radial-gradient` e `linear-gradient` em `#contatos`.
- **Fontes personalizadas (`@font-face`)**: importação local da fonte `Oswald` a partir da pasta `fonts/`.
- **Versão para Impressão (`@page` e `@media print`)**: folha A4 com margens de `1.5cm`, ocultando menu e botões, removendo animações e exibindo fundo branco com links completos.

## Paleta de Cores e Escolhas Visuais

O visual segue uma linha limpa e minimalista voltada ao tema de **tecnologia**, combinando tons de azul escuro e azul vibrante para transmitir modernidade e organização, com toques em amarelo para destacar elementos de ação.

| Cor | Código Hex | Uso Principal |
| :--- | :--- | :--- |
| Azul Vibrante | `#256EFF` | Destaques, links, bordas e gradientes |
| Azul Escuro | `#011638` | Títulos, logo e base dos gradientes |
| Amarelo Claro | `#FFFD82` | Listra animada, botões de destaque e hover |
| Azul Gelo | `#C5D9E2` | Divisórias, textos claros e fundos suaves |
| Cinza Grafite | `#3C3C3C` | Textos gerais |

## Links de Perfil e Projetos

- **Perfil no GitHub**: https://github.com/viniciuscelis
- **Sistema de Padaria**: https://github.com/viniciuscelis/projeto_integrador.git
- **API de Biblioteca**: https://github.com/viniciuscelis/api-biblioteca-bancoDeDados-atividade11.git

## Visualizar

https://viniciuscelis.github.io/projeto_final-LIMA/
