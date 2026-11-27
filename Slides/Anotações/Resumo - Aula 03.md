# Aula 03: Fundamentos do HTML

## Estrutura Básica e HTML5
O HTML (*HyperText Markup Language*) utiliza **tags** (com abertura e fechamento, ou fechamento próprio) e **atributos** (`src`, `alt`, `href`) para estruturar páginas.
* **Estrutura mínima:** `<!DOCTYPE html>`, `<html>`, `<head>` (metadados e título) e `<body>` (conteúdo visível).
* **Tags Semânticas (HTML5):** Dão significado à estrutura da página, substituindo o uso excessivo de `<div>`:
  * `<header>` (cabeçalho), `<nav>` (navegação), `<main>` (conteúdo principal), `<section>` (seção), `<article>` (artigo independente), `<aside>` (barra lateral) e `<footer>` (rodapé).
* **Comentários:** Feitos com `<!-- comentário -->`.

## Textos, Cabeçalhos e Formatação
* **Cabeçalhos:** `<h1>` (título principal, geralmente único por página) até `<h6>` (menor relevância).
* **Parágrafos e Quebras:** `<p>` cria blocos de texto; `<br>` quebra a linha sem iniciar novo parágrafo.
* **Formatação de Texto:**
  * Negrito: `<b>` ou `<strong>`
  * Itálico: `<i>` ou `<em>`
  * Subscrito e Sobrescrito: `<sub>` e `<sup>`
  * *Nota:* Tags antigas como `<font>`, `<center>`, `<u>` e `<s>` estão obsoletas no HTML5 e devem ser substituídas por CSS.

## Atividade Prática
Desenvolver uma página HTML5 completa utilizando tags semânticas, hierarquia de títulos (`<h1>` a `<h6>`), menu de navegação com âncoras, parágrafos formatados, alinhamentos via CSS, comentários explicativos e envio no Canvas.