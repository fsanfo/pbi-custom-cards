# pbi-custom-cards

Este repositório contém um projeto destinado a criar cartões KPI customizados para o Power BI com foco em inteligência temporal e análise de linha do tempo.

## Descrição

O objetivo principal é fornecer componentes visuais (cards) que permitam aos usuários visualizar métricas de desempenho (KPIs) com recursos avançados de análise temporal. As funcionalidades incluem:

- Indicadores de tendências ao longo do tempo
- Comparações entre anos (YoY)
- Visualização de evolução histórica com marcadores de eventos
- Suporte a filtros de data e segmentação por intervalo

## Cartões Disponíveis

### Generic YoY KPI Card

Cartões para comparação de inteligência temporal ano a ano, contendo linha do tempo com indicadores visuais das variações.

### Kurt Buhler's KPI Card — KPI Card com Média Móvel

Recriação de um cartão KPI que resolve distorções causadas por padrões de dia da semana em comparações de vendas, combinando duas abordagens analíticas.

**Problema resolvido:**
Comparações diretas entre períodos podem ser enganosas quando o negócio possui padrões semanais fortes (ex.: vendas maiores nos fins de semana).

**Solução:**
- Média móvel de 5 dias aplicada aos dados do período atual
- Média equivalente do período anterior (MTD LY) como linha de base
- Essa combinação reduz distorções analíticas e melhora a visualização de tendências

**Métricas implementadas:** MTD, MTD LY, GAP e GAP%

**Elementos visuais:**
- Destaque do GAP no gráfico complementar
- Ajustes no eixo Y para anotações
- Legenda criada com fórmulas DAX em SVG
- Rótulo "LAST 30 DAYS"

> Inspirado no post original de Kurt Buhler.

## Estrutura do Projeto

```
data/                # Dados de exemplo e geração
    dados_vendas.csv  # Exemplo de dados de vendas para teste
    gen_data.py       # Script para gerar dados de demonstração
```

A lógica principal para cartões customizados deve ser implementada em arquivos adicionais conforme necessário (não incluídos neste repositório inicialmente).

## Requisitos

- Python 3.8+ (para geração de dados e testes)
- Power BI Desktop (ou serviço) para desenvolvimento/visualização de cartões
- DaxLib.FormatString - para formatação de grandezas no padrão KMB - https://daxlib.org/package/DaxLib.FormatString/

## Como Usar

1. Clone o repositório:
   ```bash
   git clone https://github.com/usuario/pbi-custom-cards.git
   cd pbi-custom-cards
   ```
2. (Opcional) Gere dados de exemplo:
   ```bash
   python data/gen_data.py
   ```
3. Abra o Power BI Desktop e importe ou desenvolva os cartões customizados usando os dados em `data/dados_vendas.csv`.

## Contribuindo

Sinta-se à vontade para abrir issues, enviar pull requests ou sugerir melhorias. Explique claramente o problema ou a funcionalidade proposta com exemplos.

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
