# Dicionário de dados — Dashboard Bello PCM

> Case de portfólio com dados fictícios/simulados, conforme declarado pelo autor. Nenhum CSV bruto ou PBIX é publicado neste repositório.

## Fontes (como documentado no relatório)
- 40 CSVs de PCM em grãos anual, mensal e diário, 2022 a 2024.
- 5 linhas, 30 ativos, planta de Brasília (DF) no cenário simulado.
- Extrato manual, sem gateway e sem refresh automático.

## Dimensões (modelo estrela v2)
| Tabela | Descrição |
|---|---|
| dCalendario | Dimensão de tempo para séries e comparativos |
| dLinhas | Linhas de produção do cenário |
| dAtivos | Ativos/equipamentos de manutenção |

## Fatos
| Fato | Grão | Linhas documentadas |
|---|---|---|
| Fato mensal-linha | mês × linha | 180 |
| Fato mensal-planta | mês × planta | 36 |
| Fato anual-planta | ano × planta | 3 |

Total de tabelas, relacionamentos e medidas DAX não declarados nas páginas conferidas.

## Métricas e fórmulas descritas
| Métrica | Regra documentada |
|---|---|
| OEE | Ponderado por toneladas |
| Disponibilidade | KPI de disponibilidade do período |
| PMP | Média mensal; meta de 80% |
| MTBF | Horas de operação ÷ falhas |
| MTTR | Ponderado por falhas |
| Custo por tonelada | Custo total ÷ toneladas produtivas, com Utilidades rateada |
| YoY | Comparativo ano a ano via DATEADD |

## Governança e reconciliação
A página de Metodologia & Qualidade documenta divergências entre ponderação mensal e anual. Essas divergências são apresentadas como ponto de governança e reconciliação do modelo, não escondidas: antes de concluir, confira o grão e a ponderação de cada KPI.
