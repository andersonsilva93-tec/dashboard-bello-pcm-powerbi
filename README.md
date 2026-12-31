<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:04140a,50:0b4f2a,100:f5a300&text=Dashboard%20de%20PCM&fontColor=ffffff&fontSize=46&fontAlignY=38&desc=Planejamento%20e%20Controle%20de%20Manuten%C3%A7%C3%A3o%20%7C%20Power%20BI%20%7C%2023%20p%C3%A1ginas&descAlignY=60&descSize=18" width="100%" alt="Dashboard de PCM em Power BI" />

<br/>

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Medidas%20de%20PCM-0b4f2a?style=for-the-badge)
![Modelagem](https://img.shields.io/badge/Modelagem-Modelo%20Estrela%20v2-f5a300?style=for-the-badge)
![Dados](https://img.shields.io/badge/Dados-Fict%C3%ADcios%20%2F%20Simulados-04140a?style=for-the-badge)

<br/><br/>

**Onde dói, o que acontece se agir e quem é o dono do problema: Pareto de ativos, funil alarme → OS e simulador de PMP sobre os indicadores de 2022 a 2024.**

> ⚠️ **Case de portfólio com dados fictícios/simulados**, conforme declarado pelo autor. Nenhum dado real de empresa, PBIX ou CSV bruto é publicado neste repositório.

<img src="images/capa.png" width="100%" alt="Capa do Dashboard de PCM" />

</div>

---

## 🎬 Funcionamento do dashboard

<img src="images/funcionamento-lento.gif" width="100%" alt="Funcionamento do Dashboard de PCM" />

---

## 📌 Visão geral

O **Dashboard Bello PCM Sênior 2022–2024** é um relatório interativo em **Power BI** com **23 páginas** de Planejamento e Controle de Manutenção (PCM), em cenário simulado de planta em Brasília (DF), com 5 linhas e 30 ativos.

A experiência é **gamificada**: missões, chefões, níveis e XP da planta traduzem metas de manutenção em linguagem de jogo — sem perder a regra de negócio por trás de cada KPI.

> Pergunta central do projeto: **quais ativos e causas concentram as falhas, quanto isso custa por tonelada e o que acontece se o PMP bater a meta?**

### Números de abertura

| Indicador | Valor | Leitura |
|---|---|---|
| OEE 2024 | **76,74%** | meta classe mundial: 85% |
| PMP 2024 | **73,32%** | missão da temporada: PMP ≥ 80% |
| MTBF 2024 | **65,81 h** | tempo médio entre falhas |
| OEE médio 2022–2024 | **74,26** | média do período |
| Disponibilidade média | **86,80** | média do período |
| PMP médio | **68,07** | meta de 80% |
| Custo por tonelada médio | **R$ 102,66** | média do período |

---

## 🎯 Objetivo do projeto

- Priorizar **ativos e causas** por Pareto, com dono do problema identificado
- Ligar **alarme → ordem de serviço (OS)** em funil, expondo divergência de registro
- Simular **cenários de PMP** e o efeito em falhas evitadas e economia
- Acompanhar **OEE, disponibilidade, MTBF, MTTR e custo por tonelada** com regra de cálculo declarada
- Documentar **metodologia e qualidade**, incluindo divergências de ponderação

---

## 📁 Estrutura do repositório

```text
dashboard-bello-pcm-powerbi/
│
├── background/      # Referências do layout e da identidade visual
├── docs/            # Dicionário de dados interno
│   └── dicionario_dados.md
├── images/          # Capturas reais das páginas do dashboard
├── powerbi/         # Referências do relatório e do modelo semântico
└── README.md        # Apresentação do projeto
```

> Sem pasta `data/` pública: os CSVs do cenário não são publicados. O dicionário em `docs/` descreve fontes, grãos e regras sem expor base bruta.

---

## 🎨 Design e prototipação

- 🟢⚫ **Tema escuro verde e preto** com laranja, amarelo e vermelho de sinalização
- 🎮 **Gamificação de PCM**: missão da temporada, chefão, nível PRATA e XP da planta
- 🧭 **Menu lateral por seção** com cards de análise e meta declarada antes do clique
- 🏷️ **KPI com contexto**: valor, meta e média do período no mesmo card
- 🚦 **Semáforo linha × KPI** na Sala de Controle, com alertas e small multiples

---

## 🏗️ Arquitetura da solução

### 1. Camada de dados — ETL

- Fontes documentadas no relatório: **40 CSVs de PCM** em grãos anual, mensal e diário, de 2022 a 2024
- Cenário com **5 linhas e 30 ativos**
- **Extrato manual, sem gateway e sem refresh automático** — limitação declarada no próprio projeto

### 2. Camada analítica — modelagem + DAX

- **Modelo estrela v2** com dimensões de calendário, linhas e ativos
- Fatos em três grãos: mensal-linha, mensal-planta e anual-planta
- Medidas de OEE, disponibilidade, PMP, MTBF, MTTR, custo por tonelada e YoY

### 3. Camada visual — dashboard

- Storytelling de decisão: **central → sala de controle → Pareto → funil → simulador → custos**
- Cenários clicáveis: foco no ativo crítico, PMP na meta e onde está o custo

---

## 🗂️ Estrutura de dados

### Tabelas dimensão

| Tabela | Descrição |
|---|---|
| `dCalendario` | Dimensão de tempo para séries e comparativos |
| `dLinhas` | Linhas de produção do cenário simulado |
| `dAtivos` | Ativos/equipamentos de manutenção |

### Tabelas fato

| Fato | Grão | Linhas documentadas |
|---|---|---|
| Fato mensal-linha | mês × linha | 180 |
| Fato mensal-planta | mês × planta | 36 |
| Fato anual-planta | ano × planta | 3 |

Total de tabelas, relacionamentos e medidas DAX não declarados nas páginas conferidas — por isso não são afirmados aqui.

---

## ⭐ Modelagem dimensional

Modelo estrela v2: dimensões `dCalendario`, `dLinhas` e `dAtivos` filtrando fatos em grãos mensal-linha, mensal-planta e anual-planta. A separação de grãos é o ponto de governança do projeto: KPI de planta e KPI de linha não são a mesma conta, e a página de Metodologia & Qualidade documenta onde as ponderações mensal e anual divergem.

---

## 📐 Métricas criadas (DAX)

### Eficiência e confiabilidade

| Métrica | Regra documentada |
|---|---|
| OEE | Ponderado por toneladas |
| Disponibilidade | KPI de disponibilidade do período |
| MTBF | Horas de operação ÷ falhas |
| MTTR | Ponderado por falhas |

### Planejamento

| Métrica | Regra documentada |
|---|---|
| PMP | Média mensal, com meta de 80% |
| Funil alarme → OS | Conversão de alarmes em ordens de serviço |

### Custos e comparativos

| Métrica | Regra documentada |
|---|---|
| Custo por tonelada | Custo total ÷ toneladas produtivas, com Utilidades rateada |
| YoY | Comparativo ano a ano via `DATEADD` |

---

## 🧭 Estrutura do dashboard

As **23 páginas** do relatório: Capa; Central PCM; Sala de Controle Executiva; Visão Geral; Confiabilidade; Planejamento & OS; Pareto & Causas; Funil Alarme para OS; Simulador PMP; Custos; Estoque MRO; Sanitização; Preditiva; Segurança; Dashboard de Manutenção; Manutenção OS; Calendário Manutenção; Relatório Individual; Horas Paradas; MTBF MTTR SLA; Custo de Manutenção; Backlog Manutenção; Metodologia & Qualidade.

### Central PCM

**Indicadores:** OEE, disponibilidade, PMP vs. meta e custo por tonelada, com cards para cada análise.
**Objetivo:** abrir o painel já sabendo onde dói e qual missão atacar.

<img src="images/central-pcm.png" width="100%" alt="Central PCM" />

### Visão Geral

**Objetivo:** eficiência, planejamento e custo da planta em leitura executiva.

<img src="images/visao-geral.png" width="100%" alt="Visão Geral do PCM" />

### Confiabilidade

**Indicadores:** MTBF, MTTR e falhas por linha e ativo.
**Objetivo:** separar problema de frequência de problema de tempo de reparo.

<img src="images/confiabilidade.png" width="100%" alt="Página de Confiabilidade" />

### Planejamento & OS

**Objetivo:** acompanhar ordens de serviço e aderência ao planejamento.

<img src="images/planejamento-os.png" width="100%" alt="Página de Planejamento e OS" />

### Pareto & Causas

**Objetivo:** mostrar os ativos e causas que concentram as falhas, com custo associado.

<img src="images/pareto-causas.png" width="100%" alt="Página de Pareto e Causas" />

### Custos

**Indicadores:** custo total e custo por tonelada.
**Objetivo:** ligar manutenção ao custo unitário de produção.

<img src="images/custos.png" width="100%" alt="Página de Custos" />

### Estoque MRO

**Objetivo:** leitura de materiais de manutenção, reparo e operação.

<img src="images/estoque-mro.png" width="100%" alt="Página de Estoque MRO" />

### Metodologia & Qualidade

**Objetivo:** declarar fontes, regras de cálculo e divergências de ponderação entre grãos mensal e anual — governança e reconciliação à mostra, não escondidas.

<img src="images/metodologia-qualidade.png" width="100%" alt="Página de Metodologia e Qualidade" />

---

### Sala de Controle Executiva

<img src="images/sala-controle-executiva.png" width="100%" alt="Página Sala de Controle Executiva do Dashboard de PCM" />

### Funil Alarme para OS

<img src="images/funil-alarme-os.png" width="100%" alt="Página Funil Alarme para OS do Dashboard de PCM" />

### Simulador PMP

<img src="images/simulador-pmp.png" width="100%" alt="Página Simulador PMP do Dashboard de PCM" />

### Sanitização

<img src="images/sanitizacao-conformidade.png" width="100%" alt="Página Sanitização do Dashboard de PCM" />

### Preditiva

<img src="images/preditiva.png" width="100%" alt="Página Preditiva do Dashboard de PCM" />

### Segurança

<img src="images/seguranca.png" width="100%" alt="Página Segurança do Dashboard de PCM" />

### Relatório Individual

<img src="images/relatorio-individual.png" width="100%" alt="Página Relatório Individual do Dashboard de PCM" />

### Horas Paradas

<img src="images/horas-paradas.png" width="100%" alt="Página Horas Paradas do Dashboard de PCM" />

### MTBF MTTR SLA

<img src="images/mtbf-mttr-mtta-sla.png" width="100%" alt="Página MTBF MTTR SLA do Dashboard de PCM" />

### Custo de Manutenção

<img src="images/custo-manutencao.png" width="100%" alt="Página Custo de Manutenção do Dashboard de PCM" />

---

## 🔍 Principais análises possibilitadas

✅ Atacar o **Pareto de ativos e causas** com dono do problema, não com média genérica  
✅ Medir a **conversão alarme → OS** e a divergência entre registro detalhado e agregado  
✅ Simular **PMP na meta** e estimar falhas evitadas e economia  
✅ Separar **frequência (MTBF)** de **reparo (MTTR)** por linha e ativo  
✅ Traduzir manutenção em **custo por tonelada** para a conversa com produção  
✅ Auditar **grão e ponderação** de cada KPI antes de concluir  

---

## 🔗 Acesso ao Dashboard

➡️ **[Abrir o dashboard publicado no Power BI](https://app.powerbi.com/view?r=eyJrIjoiMWI0YjQzMjctMjcyOS00ODdiLTlmZTUtNTIxMDg2OTQzMTNjIiwidCI6ImExNDk1MDI5LThjYjAtNGM3YS1hNWVjLWE3OTQ1NTRlODQzMCJ9)**

---

## 🧰 Stack

**Stack:** Power BI · DAX · modelagem dimensional (modelo estrela v2) · dados fictícios/simulados de PCM

---

## 🛠️ Tecnologias utilizadas

- **Power BI** — relatório, modelo semântico, navegação e publicação
- **DAX** — medidas de OEE, PMP, MTBF, MTTR, custo por tonelada e YoY
- **Modelagem dimensional** — modelo estrela v2 com fatos em três grãos
- **Design de dashboards** — tema escuro gamificado e semáforo de KPIs
- **Git e GitHub** — versionamento e apresentação do portfólio

---

## 🚀 Roadmap

- [ ] Publicar capturas das páginas de Sala de Controle, Funil Alarme → OS e Simulador PMP
- [ ] Revisar páginas com gráfico vazio/coberto antes de entrar na galeria
- [ ] Documentar relacionamentos e contagem de medidas do modelo
- [ ] Evoluir o simulador de PMP com cenários por linha

---

## 👤 Autor

**Anderson Eduardo da Silva**
Engenheiro Polímata em transição para Data Science, Inteligência Artificial e Analytics

🔗 [LinkedIn](https://www.linkedin.com/in/anderson-eduardo-da-silva-tec/) · 🐙 [GitHub](https://github.com/andersonsilva93-tec)

---

## 📄 Licença

Projeto de portfólio com dados fictícios/simulados. Licença do autor **Anderson Eduardo da Silva**. Projeto de portfólio publicado para apresentação do trabalho do autor. Reprodução do conteúdo permitida com atribuição e autorização do autor, inclusive para uso comercial. Reprodução sem atribuição ou sem autorização do autor configura plágio e violação de direitos autorais, nos termos da Lei nº 9.610/1998.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:f5a300,50:0b4f2a,100:04140a&section=footer" width="100%" alt="" />

*PCM com Pareto, simulador e governança: manutenção que decide com número.*

</div>
