# Aula 08: JavaScript — Sintaxe, Variáveis e Estruturas

## O que é JavaScript?
Linguagem de programação executada principalmente no navegador (*client-side*) para dar interatividade às páginas. Pode ser inserida via tag `<script>`, eventos inline (`onclick`) ou arquivo externo `<script src="script.js"></script>` (mais recomendado).

## Variáveis, Tipos e Operadores
* **Declaração:** `const` (valor constante, escopo de bloco), `let` (valor variável, escopo de bloco) e `var` (escopo de função, uso mais antigo). A linguagem é *case sensitive*.
* **Tipos de Dados:** `String`, `Number`, `Boolean`, `Undefined`, `Null`, `Array` (`[]`) e `Object` (`{}`).
* **Operadores:** Aritméticos (`+`, `-`, `*`, `/`, `%`), comparação (`===` compara valor e tipo; `==` apenas valor) e lógicos (`&&`, `||`, `!`).

## Estruturas de Controle, Funções e Dados
* **Condicionais:** `if`, `else if`, `else` e operador ternário (`condicao ? verdadeiro : falso`).
* **Repetições:** `for`, `while` e `do...while`.
* **Funções:** Blocos reutilizáveis declarados de forma tradicional (`function nome() {}`) ou como *Arrow Functions* (`const nome = () => {}`).
* **Arrays e Objetos:** Listas indexadas (com métodos como `.forEach()` e `.filter()`) e objetos que agrupam propriedades e métodos (`this`).

## Manipulação do DOM
O **DOM (*Document Object Model*)** é a representação em árvore do HTML que o JS manipula em tempo real:
* **Selecionar elementos:** `document.getElementById()` e `document.querySelector()`.
* **Alterar conteúdo/estilo:** `.textContent`, `.value`, `.classList.toggle()`, `.createElement()` e `.appendChild()`.
* **Eventos:** `.addEventListener('click', ...)` para reagir a cliques, rolagem (*scroll*), modais e efeitos visuais (como *dark mode* e digitação).

## Atividade Prática
Desenvolver um projeto com **5 funcionalidades em JavaScript**, criar um `README.md` com pelo menos 100 linhas, atingir **500 linhas no HTML**, **400 no CSS** e **300 no JS**, publicar no GitHub e enviar no Canvas.