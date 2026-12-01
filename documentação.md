# Documentação para projeto de LIMA - portfólio pessoal
## Critérios
### Conteúdo do Site (index.html)
> Use tags semânticas ("<header>", "<nav>", "<main>", "<section>", "<footer>") e inclua obrigatoriamente estas seções e elementos:

#### Hero (Apresentação inicial):
Seu nome/identificação profissional, frase curta de impacto e chamada visual. 

#### Sobre mim: 
Breve texto sobre sua trajetória, área de interesse e objetivos. 

#### Projetos: 
Trabalhos acadêmicos ou pessoais com título, imagem/thumbnail, descrição, tecnologias usadas e links (GitHub ou demonstração). 

#### Habilidades: 
Lista ou cards das tecnologias e ferramentas que você domina. 

#### Interesses pessoais (Espaço livre): 
Filmes, livros, músicas, hobbies ou curiosidades para mostrar sua personalidade. 

#### Conexões e Contato: 
Botões/links funcionais para LinkedIn, GitHub, e-mail ou outras redes.

#### Botão de Imprimir: 
Um botão funcional usando JavaScript (onclick="window.print()").

#### Rodapé: 
Seu nome, ano de criação e créditos.

### Os 11 Requisitos Obrigatórios de CSS (style.css)
> Você precisará apontar onde cada item abaixo foi usado durante a apresentação, então deixe comentários no CSS identificando cada um:

#### Seletores variados: 
De elemento (p), classe (.card), ID (#hero), agrupados (h1, h2) e avançados (ex: nav > ul, a:hover, [target="_blank"]).

#### 4 formatos de cores: 
Hexadecimal (#...), rgb(), rgba() e a palavra-chave currentColor.

#### Gradientes:
Usar linear-gradient() em pelo menos 3 lugares.
("hero", "projetos" e "rodapé")

#### CSS Columns: 
Aplicar column-count e column-gap em algum bloco de texto.
("projetos" e "sobre mim")

#### Transformações 2D: 
Usar as três funções — scale(), rotate() e translate() — em elementos interativos ou decorativos.
("interesses" e "habilidades")

#### Transições: 
Aplicar transition para suavizar efeitos de :hover em menus, botões e cards.
("hero")

#### Animação: 
Criar pelo menos uma animação com @keyframes e aplicá-la com animation.
("hero")

#### Border Image: 
Aplicar border-image em pelo menos um card ou botão especial.
("Projetos")

#### Múltiplos Backgrounds: 
Combinar mais de uma imagem ou gradiente no background do banner/hero.
("contatos")

#### Fontes Personalizadas: 
Importar e aplicar uma fonte local da pasta fonts/ usando @font-face.

#### Versão para Impressão: 
Criar regras com @media print e @page (tamanho/margens), ocultando menus, botões e animações (display: none) e ajustando cores para fundo claro e leitura limpa.
("footer")

## Documentação técnica

### Paleta de Cores:
> Códigos hex:

- `#256EFF`
- `#011638`
- `#FFFD82`
- `#C5D9E2`
- `#3C3C3C`

### Identificação
Projeto da matéria de LIMA, desenvolvido por Vinicius de Celis.

### Objetivo
O projeto foi desenvolvido com o objetivo de praticar e demonstrar habilidades em CSS e HTML, voltado para professores, estudantes e recrutadores da área de tecnologia.

### Tecnologias utilizadas
Foram utilizados HTML e CSS (com JavaScript pontual para impressão e rolagem suave).

### Recursos aplicados
#### Gradiente:
Foi utilizado em hero, projetos e rodapé.

#### Columns:
Foi utilizado em projetos e sobre mim.

#### Animation:
Foi utilizado em hero (listra divisória).

#### Transition:
Foi utilizado no menu, hero, botões e cards.

#### Border Image:
Foi utilizado nos cards de projetos.

#### Font Face:
Foi utilizado nos títulos, logo e cards com a fonte local Oswald.

#### Paged Media:
Botão de impressão no rodapé e regras `@page` e `@media print` aplicadas na página toda.

### Links
- Portfólio publicado: https://viniciuscelis.github.io/projeto_final-LIMA/
- GitHub: https://github.com/viniciuscelis
- Sistema de Padaria: https://github.com/viniciuscelis/projeto_integrador.git
- API de Biblioteca: https://github.com/viniciuscelis/api-biblioteca-bancoDeDados-atividade11.git

### Escolhas visuais
O tema principal foi a tecnologia, algo que me interessa, então fontes, cores e animações foram baseadas no que me remete à tecnologia.