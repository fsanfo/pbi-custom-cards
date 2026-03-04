# Dashboard com Barras Arredondadas no Power BI

Este repositório explora como criar um visual de **barra com cantos arredondados** no Power BI usando apenas recursos nativos. O objetivo é dar ao seu relatório uma aparência mais moderna, semelhante a um app, sem recorrer a SVGs, HTML ou código complexo.

## Por que design importa

Um dashboard não precisa parecer um padrão genérico para cumprir sua função. Uma interface limpa, com elementos arredondados e cores aplicadas estrategicamente, diminui a carga cognitiva e ajuda gestores a tomar decisões em segundos. O grande obstáculo? O Power BI não oferece barras com cantos arredondados por padrão.

## Técnica apresentada

A solução demonstrada aqui é:

1. **100 % nativa e performática** – nada de SVG, nada de HTML.
2. **No-code friendly** – qualquer pessoa, desde iniciante até sênior, pode aplicar.
3. **Leve** – não impacta o tempo de carregamento nem a manutenção do relatório.


## O que você encontrará neste projeto

🔖 **Capa**: Exemplo final que comprova que design premium é possível com recursos padrão do Power BI.

🔖 **Passo 1 – Cálculos Visuais**: uso da funcionalidade de Visual Calculations e das funções `EXPANDALL` e `MAXX` para criar limites dinâmicos que estruturam as barras.

🔖 **Passo 2 – Error Bars**: o truque central: usamos as Barras de Erro para simular o corpo do gráfico, com marcadores que geram os cantos redondeados.

🔖 **Passo 3 – Finalização**: configuração de rótulos e elementos dinâmicos para exibir metas, variações e anotações sem poluir o visual.


## Vantagens desta técnica

* Fácil de replicar por desenvolvedores de todos os níveis.
* Não exige scripts adicionais ou recursos externos.
* Permite manter o relatório rápido e de fácil manutenção.


## Próximos passos e dicas avançadas

:

- 🔎 **Acessibilidade**: sempre valide o contraste das cores para usuários daltônicos.
- 🧩 **Tooltips inteligentes**: inclua explicações dos cálculos por trás das metas para maior transparência.


---

O design do dashboard é tão importante quanto os dados que ele mostra. Aproveite este repositório como ponto de partida para levar seus relatórios no Power BI a outro nível de sofisticação—sem complicações.
