# Aula 04: Mídias em HTML

## Inserção de Multimídia
* **Imagens (`<img>`):** Tag sem fechamento. Exige os atributos `src` (caminho do arquivo) e `alt` (descrição para acessibilidade). Pode usar `width` e `height` para dimensões.
* **Vídeo (`<video>`):** Incorpora vídeos nativamente. Usa `src`, `controls` (controles de reprodução), `width` e `poster` (imagem de capa).
* **Áudio (`<audio>`):** Incorpora sons com o atributo `controls`. Permite múltiplas fontes internas com `<source>` (ex: `.mp3` e `.ogg`) para compatibilidade entre navegadores.

## Formulários, Links, Listas e Tabelas
* **Formulários (`<form>`):** Coletam dados do usuário usando `<label>`, `<input>` (text, email, submit) e `<textarea>`.
* **Links (`<a>`):** Conectam páginas ou seções usando `href`. Podem envolver textos ou imagens e abrir em nova aba com `target="_blank"`.
* **Listas:**
  * **Ordenadas (`<ol>`):** Itens numerados/sequenciais (`<li>`).
  * **Não ordenadas (`<ul>`):** Itens com marcadores (`<li>`).
* **Tabelas (`<table>`):** Estruturadas com `<thead>` (cabeçalho) e `<tbody>` (corpo), divididas em linhas (`<tr>`), células de cabeçalho (`<th>`) e células de dados (`<td>`).

## Organização e Identificadores
* **`id`:** Identificador **único** na página (usado uma única vez).
* **`class`:** Identificador reutilizável para agrupar vários elementos com o mesmo estilo.
* **`<div>`:** Contêiner genérico (sem valor semântico) usado para agrupar elementos e aplicar estilos.

## Atividade Prática
Criar um `index.html` reunindo imagens, vídeo, áudio, formulário, três tipos de links, listas, tabela, uso de `id`/`class` e `<div>`, tudo devidamente comentado e enviado no Canvas.