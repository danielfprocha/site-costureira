# Ateliê Buritis

Site institucional de um **ateliê de costura e reparo de roupas fictício** no bairro Buritis, em Belo Horizonte. O projeto foi feito com HTML, CSS e JavaScript puros, sem frameworks, em uma página única que reúne apresentação do ateliê, serviços com tabela de preços, localização, horários, contatos e botão de atendimento pelo WhatsApp.

🔗 **Demonstração:** https://danielfprocha.github.io/site-costureira/

> Todos os dados do site (nome, endereço, telefones, preços, redes sociais e história do ateliê) são **fictícios** e servem apenas como demonstração.

## Funcionalidades

- **Navegação fixa** com links de âncora para cada seção da página
- **Seção "Sobre Nós"** com a história do ateliê e vídeo institucional incorporado (Vimeo)
- **Catálogo de serviços** em cards com imagem, descrição e tabela de preços por tipo de peça: Fazer Bainha, Remendar, Apertar/Alargar e Trocar Zíper
- **Localização** com mapa do Google Maps incorporado e horários de funcionamento
- **Contatos** com links para WhatsApp e e-mail, além de botão que **copia o telefone** para a área de transferência com feedback visual
- **Redes sociais** (Instagram e Facebook)
- **Botão flutuante do WhatsApp** e chamada no topo da página, com mensagem pré-preenchida
- **Layout responsivo**, adaptado de desktop a celular com media queries

## Otimização para buscadores (SEO)

- Título, `meta description` e tag `canonical`
- Tags **Open Graph** para pré-visualização em redes sociais
- Dados estruturados **JSON-LD** (`schema.org/ClothingStore`) com endereço, coordenadas, horários e lista de serviços
- `robots.txt` e `sitemap.xml`
- Verificação de propriedade do Google Search Console
- Imagens de serviços em formatos otimizados (a maioria em **WebP**), com `loading="lazy"` e dimensões declaradas para evitar saltos de layout

## Tecnologias

- **HTML5** semântico
- **CSS3**, com variáveis (custom properties) para cores, fontes, sombras e bordas, Flexbox, Grid e media queries
- **JavaScript** (vanilla), para a função de copiar o telefone
- **Google Fonts**: Playfair Display e Lora
- **Vimeo** (player) e **Google Maps** (embed)
- Hospedagem no **GitHub Pages**

## Estrutura do projeto

```
site-costureira/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── images/
│   ├── geral/        # logo, favicon, ícones e imagem de compartilhamento
│   └── servicos/     # imagens de cada serviço
├── robots.txt
├── sitemap.xml
├── LICENSE
└── README.md
```

## Autor

**Daniel** ([@danielfprocha](https://github.com/danielfprocha))
