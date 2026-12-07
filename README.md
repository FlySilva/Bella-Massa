# 🍕 Bella Massa — Pizzaria

> **Massa fresca todos os dias.**

Site de uma página para a pizzaria **Bella Massa**, feito com HTML, CSS e um pouco de JavaScript puro, sem frameworks e sem nenhuma etapa de build. Visual moderno com fundo escuro e destaque em laranja, pensado primeiro para o celular.

🔗 **Veja no ar:** https://flysilva.github.io/Bella-Massa/

![Página inicial do site Bella Massa no computador](docs/desktop.png)

## ✨ Funcionalidades

- **Barra fixa no topo** com link direto para o cardápio, sempre visível ao rolar a página.
- **Cardápio** com 6 pizzas: nome, ingredientes e preço em reais.
- **Horário de funcionamento** em formato de tabela.
- **Reserva de mesa:** formulário com nome, telefone, número de pessoas e data. Ao enviar, abre o WhatsApp com a mensagem já escrita.
- **Validação do formulário:** avisa quando falta algum campo, quando o telefone está sem DDD, quando a data já passou ou cai numa segunda-feira (dia em que a pizzaria fecha).
- **Botão "Pedir no WhatsApp"** que abre a conversa com a pizzaria e uma mensagem de pedido pronta.
- **Responsivo:** testado em telas a partir de 375px de largura, sem rolagem para os lados e com botões fáceis de tocar.

| Cardápio | Reserva no celular |
|---|---|
| ![Cardápio com 6 pizzas](docs/cardapio.png) | ![Formulário de reserva no celular](docs/mobile-reserva.png) |

## 🛠️ Tecnologias

- **HTML5** semântico
- **CSS3** com variáveis, Grid, Flexbox e media queries
- **JavaScript** puro, só para montar a mensagem da reserva
- **GitHub Pages** para hospedagem

## 📁 Estrutura

```
.
├── index.html   # conteúdo da página e o script do formulário de reserva
├── style.css    # todo o visual do site
├── docs/        # imagens usadas neste README
└── .nojekyll    # faz o GitHub Pages publicar os arquivos como estão
```

## 🚀 Como abrir no seu computador

Não precisa instalar nada.

1. Baixe o projeto: botão verde **Code → Download ZIP** aqui no GitHub (ou use `git clone`).
2. Descompacte e dê dois cliques no arquivo `index.html`.

```bash
git clone https://github.com/FlySilva/Bella-Massa.git
```

## ✏️ Como personalizar

Os dados do site são exemplos. Para trocar pelos dados reais, edite o `index.html`:

| O que mudar | Onde está |
|---|---|
| Pizzas, ingredientes e preços | blocos `<article class="pizza">` na seção `#cardapio` |
| Horário de funcionamento | lista `<ul class="hours">` na seção `#horario` |
| Número do WhatsApp | **3 lugares:** o link `wa.me/...` do botão, o texto `cta__phone` abaixo dele e a variável `WHATSAPP` no `<script>` do final |

O número no link e na variável vai só com dígitos, com o código do país: `55` + DDD + número (ex.: `5511999990000`).

Para mudar as cores, altere as variáveis no início do `style.css`, como `--accent`, que é o laranja.

## 🌐 Publicação

O site é publicado pelo **GitHub Pages** a partir do ramo `main`. Qualquer alteração enviada para o `main` vai para o ar sozinha em cerca de um minuto.

## 👤 Autor

Feito por **Gabryel** · [@FlySilva](https://github.com/FlySilva)
