# pbi-custom-cards

Este repositório contém um projeto destinado a criar cartões KPI customizados para o Power BI com foco em inteligência temporal e análise de linha do tempo.

## Descrição

O objetivo principal é fornecer componentes visuais (cards) que permitam aos usuários visualizar métricas de desempenho (KPIs) com recursos avançados de análise temporal. As funcionalidades incluem:

- Indicadores de tendências ao longo do tempo
- Comparações entre anos (YoY)
- Visualização de evolução histórica com marcadores de eventos
- Suporte a filtros de data e segmentação por intervalo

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
