# Homem-Aranha: Um Novo Dia

Landing page temática inspirada no universo do Homem-Aranha, desenvolvida com foco em layout responsivo, animações suaves na rolagem e uma galeria interativa de vídeos em carrossel.

![alt text](<image (4).png>)

## Demonstração

- **Site online:** [https://flaviosantanarocha3-cyber.github.io/homem-aranha-um-novo-dia/](https://flaviosantanarocha3-cyber.github.io/homem-aranha-um-novo-dia/)

## Prévia do projeto

![Captura de tela da Landing Page Homem-Aranha: Um Novo Dia](./assets/preview.png)

## Tecnologias e bibliotecas utilizadas

- **HTML5** (estrutura semântica, SEO, favicons e meta tags Open Graph / Twitter Card)
- **CSS3** (estilos modulares em `css/` com layout responsivo)
- **JavaScript (ES6+)** (`script.js` para destaque de navegação por rolagem, ajuste dinâmico de altura no resize e menu hambúrguer mobile)
- **Bulma CSS (`1.0.2`)** (estrutura de layout, navbar, seções e utilitários responsivos)
- **Swiper.js (`11`)** (carrossel responsivo de clipes/vídeos com autoplay, paginação, setas e breakpoints)
- **ScrollReveal (`4.0.9`)** (animações de entrada para títulos, subtítulos, seções de vídeo, imagem e textos)
- **Google Fonts** (`Orbitron` e `Inter`)

## Seções e funcionalidades

- **Navbar fixa com menu mobile:** navegação por âncoras (`Início`, `História`, `Vídeos`, `Renascimento Sombrio`), destaque automático da seção ativa conforme a rolagem e menu hambúrguer em telas menores.
- **Hero (`#inicio`):** seção de abertura em tela cheia com identidade visual do projeto.
- **História (`#historia`):** apresentação narrativa da jornada de Peter Parker em Nova York/Queens com imagem ilustrativa e texto.
- **Galeria de vídeos (`#videos`):** carrossel com cards de clipes vinculados ao YouTube, navegação por setas/paginação e adaptação de quantidade de slides por largura de tela.
- **Renascimento Sombrio (`#renascimento`):** seção focada na transformação e no conflito interno do personagem.
- **Rodapé:** créditos e informações de licença.

## Estrutura de pastas

```text
├── index.html
├── script.js
└── css/
    ├── geral.css
    ├── header.css
    ├── hero.css
    ├── section.css
    ├── footer.css
    └── responsive.css
```
