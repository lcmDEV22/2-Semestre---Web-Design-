# Aula 07: CSS — Box Model e Flexbox

## Gestão Ágil de Projetos Web
Para evitar atrasos, conflitos no Git e retrabalho no desenvolvimento Front-End, utiliza-se:
* **Backlog:** Lista priorizada de funcionalidades e tarefas do projeto.
* **Scrum:** Framework ágil baseado em ciclos curtos (*Sprints*) para entregas contínuas e organizadas em equipe.

## Box Model (Modelo de Caixas)
Todo elemento HTML é tratado pelo CSS como uma caixa composta por quatro camadas (de dentro para fora):
1. **Content:** O conteúdo em si (texto, imagem).
2. **Padding:** Espaçamento interno entre o conteúdo e a borda.
3. **Border:** A borda que envolve o *padding* e o conteúdo.
4. **Margin:** Espaçamento externo que afasta a caixa de outros elementos.

## Flexbox (Flexible Box Layout)
Módulo de layout unidimensional (linhas ou colunas) que facilita o alinhamento e a criação de layouts responsivos sem posicionamentos manuais complexos:
* **`display: flex`:** Ativa o comportamento flexível no contêiner pai.
* **`flex-direction`:** Define a direção do eixo principal (`row`, `column`, `row-reverse`, `column-reverse`).
* **`justify-content`:** Alinha os itens no eixo principal (`flex-start`, `center`, `flex-end`, `space-between`, `space-around`).
* **`align-items`:** Alinha os itens no eixo transversal (`flex-start`, `center`, `flex-end`, `stretch`).
* **`flex-wrap` e `gap`:** Controlam a quebra de linha (`wrap`) e o espaçamento entre os itens.

## Atividade Prática
Criar um projeto aplicando propriedades de *Box Model* e 20 propriedades de *Flexbox* para responsividade, atingindo mais de **400 linhas no HTML** e **300 linhas no CSS**, publicar no GitHub e enviar no Canvas.