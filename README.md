# vvcore.dev · site da VVCORE

Apresentação do site **[vvcore.dev](https://vvcore.dev)**, a página da VVCORE: sites, sistemas, vídeos e identidade visual para negócios, feitos em Porto Velho-RO para todo o Brasil.

![Página inicial no computador](docs/preview-desktop.png)

<img src="docs/preview-celular.png" alt="Página inicial no celular" width="280">

## O problema que ele resolve

Empresa pequena precisa ser achada no Google, abrir rápido no celular e levar o cliente até o contato em poucos toques. Este site é a vitrine da VVCORE e também a prova de como a gente entrega isso.

## Status

**No ar** em https://vvcore.dev (versão de 14/12/2026).

- [x] Página inicial com os trabalhos e serviços
- [x] 5 páginas de serviço (sistemas, lojas e catálogos, pousadas e turismo, identidade visual, vídeos e reels)
- [x] Página de privacidade (LGPD)
- [x] Contador próprio de visitas e cliques, sem cookies e sem IP
- [x] `sitemap.xml` e dados estruturados (JSON-LD)
- [x] Redirecionamento `www` → sem `www` e `http` → `https`
- [ ] Investigar o erro de medição de LCP no PageSpeed (celular)
- [ ] Trocar as imagens da página de identidade visual quando houver um caso real de logo

Medição do PageSpeed no celular em 14/12/2026: Acessibilidade 100, Boas práticas 100, SEO 100. A nota de Desempenho deu erro na medição e está na lista acima.

## Tecnologias usadas

| Parte | Tecnologia |
|---|---|
| Páginas | HTML, CSS e JavaScript puros, sem framework e sem biblioteca externa |
| Animação | CSS e JavaScript próprio, respeitando `prefers-reduced-motion` |
| Fontes | Space Grotesk e Inter (Google Fonts) |
| Imagens | WebP, com carregamento sob demanda |
| Contador | `m.js` + `m.php` (PHP), grava um CSV por mês fora da pasta pública |
| Hospedagem | Hostinger (arquivos estáticos + PHP) |

Por que sem framework: é um site de divulgação, sem login e sem banco de dados. Arquivo estático abre mais rápido, hospeda em qualquer lugar e não tem dependência para atualizar.

## Contato

- Site: https://vvcore.dev
- Instagram: [@vvcore.dev](https://instagram.com/vvcore.dev)
- E-mail: vvcore.dev@gmail.com

## Direitos

© VVCORE. Todos os direitos reservados. O código-fonte do site é privado; este repositório traz só a apresentação do projeto. As imagens dos sites de clientes pertencem aos respectivos clientes.
