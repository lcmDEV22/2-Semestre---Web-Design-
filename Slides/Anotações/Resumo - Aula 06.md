# Aula 06: CSS — Seletores, Cores, Tipografia e Layouts Básicos

## Regras do Projeto Final e Planejamento
* **Requisitos do Projeto:** Mínimo de 5 páginas interligadas, 20 mídias, 30 estilizações, 10 funcionalidades, menu interativo, responsividade, 30 *commits* no GitHub, `README.md` e *deploy*.
* **Benchmarking e Prototipação:** Analisar concorrentes antes de programar e criar protótipos visuais (usando ferramentas como Figma, Stitch ou Uizard) para validar ideias e evitar retrabalho.

## Fundamentos e Formas de Aplicar CSS
O **CSS (*Cascading Style Sheets*)** controla a apresentação visual da página seguindo a sintaxe: `seletor { propriedade: valor; }`.
1. **In-line:** Direto na tag HTML via atributo `style` (uso pontual).
2. **Interno:** Dentro da tag `<style>` no `<head>` (para uma única página).
3. **Externo:** Em um arquivo `.css` separado, conectado via `<link rel="stylesheet" href="style.css">` (**prática mais recomendada**).

## Propriedades Básicas e Seletores
* **Cores e Fontes:** `color` (cor do texto), `background-color` (fundo), `font-family` (fonte) e `font-size` (tamanho).
* **Espaçamento e Bordas:** `margin` (espaço externo), `padding` (espaço interno), `border` (borda), `width` e `height` (largura e altura).
* **Exibição e Posicionamento:** `display` (`block`, `inline`, `flex`), `position` (`relative`, `absolute`, `fixed` acompanhados de `top`, `left`, etc.) e `text-align` (alinhamento de texto).
* **Seletores de Classe e ID:** `.classe` estiliza vários elementos; `#id` estiliza um elemento único.

## Atividade Prática
Criar um projeto com CSS externo aplicando todas as propriedades da aula + 10 propriedades extras, atingindo mais de **300 linhas no HTML** e **200 linhas no CSS**, versionar no GitHub e enviar comentado no Canvas.