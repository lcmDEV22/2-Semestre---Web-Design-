# Aula 05: SEO com HTML

## O que é SEO?
**SEO (*Search Engine Optimization*)** é o conjunto de técnicas para melhorar o posicionamento orgânico (gratuito e sustentável) de um site nos buscadores como o Google, diferindo dos **links patrocinados** (anúncios pagos que somem quando o investimento acaba).

## Como os Buscadores Funcionam
* **Crawling (Rastreamento):** Robôs percorrem a web descobrindo páginas (facilitado pelo envio de um *sitemap*).
* **Indexação:** O conteúdo rastreado é analisado, catalogado por tema e exibido nas buscas.
* **Fatores de Ranqueamento:** Velocidade de carregamento, responsividade, HTTPS/SSL, URLs amigáveis, conteúdo original e autoridade (conceito derivado do antigo *PageRank*).

## Boas Práticas de SEO no Código HTML
* **Tag `<head>` otimizada:**
  * `<title>` único (até ~60 caracteres).
  * `<meta name="description">` clara (até ~155 caracteres).
  * `<link rel="canonical">` para evitar conteúdo duplicado.
  * `<meta name="viewport">` para dispositivos móveis.
* **Semântica e Hierarquia:** Definir o idioma em `<html lang="pt-BR">`, usar tags semânticas (`<header>`, `<main>`, `<article>`) e manter a ordem lógica dos títulos (apenas um `<h1>` por página, seguido de `<h2>`, `<h3>`, etc.).
* **Links, Imagens e Acessibilidade:** Evitar links genéricos como "clique aqui", usar *breadcrumbs*, preencher sempre o `alt` e dimensões (`width`/`height`) nas imagens e garantir navegação acessível por teclado e bom contraste.
* **Dados Estruturados (JSON-LD):** Marcações em `<script type="application/ld+json">` que ajudam o Google a exibir resultados enriquecidos (*rich results*).

## Atividade Prática
Criar uma página HTML com no mínimo **200 linhas**, aplicar as técnicas de SEO vistas em aula, testar a pontuação em uma ferramenta de análise (como SEO Site Checkup) e enviar o código comentado no Canvas.