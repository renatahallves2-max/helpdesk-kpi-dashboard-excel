# helpdesk-kpi-dashboard-excel
Dashboard de KPIs de Helpdesk de TI em Excel — dados simulados, fórmulas dinâmicas e gráficos.


# Dashboard de KPIs de Helpdesk de TI

Este é um dos meus primeiros projetos de portfólio na área de TI, feito em Excel. 
Sou estudante de Tecnologia da Informação na Faculdade Infnet e estou a montar 
projetos práticos para mostrar o que já sei fazer enquanto procuro uma vaga de 
estágio.

## Sobre o projeto

Criei um dashboard para acompanhar chamados técnicos de um helpdesk fictício — 
o tipo de painel que uma equipa de suporte de TI usaria para saber se está a 
cumprir os prazos de atendimento (SLA) e onde estão os gargalos.

Os dados são simulados (não são de nenhuma empresa real), mas fiz questão de 
construir tudo com fórmulas dinâmicas para que o dashboard funcione como um 
ficheiro ativo.

## O que o dashboard mostra

- Total de chamados abertos no período
- Percentagem de chamados que cumpriram o SLA
- Tempo médio de resolução (geral e por técnico)
- Chamados ainda em aberto
- Distribuição de chamados por categoria (Hardware, Software, Rede, Acesso, Impressoras)
- Distribuição por nível de prioridade (Baixa, Média, Alta, Crítica)

## Como está organizado o ficheiro

- **Dados** — os 180 chamados simulados, com data de abertura, categoria, 
  prioridade, técnico responsável, SLA e tempo de resolução
- **Resumo** — tabelas auxiliares com fórmulas (COUNTIF, AVERAGEIF, COUNTIFS) 
  que alimentam os gráficos
- **Dashboard** — o painel principal, com os KPIs e os gráficos

## Ferramentas e conceitos usados

- Excel (fórmulas COUNTIF, COUNTIFS, AVERAGEIF, IF)
- Tabelas formatadas
- Formatação condicional
- Gráficos nativos do Excel (barras e pizza)

## Próximos passos

Ainda estou a aprender, então pretendo evoluir este projeto adicionando:
- Análise de tendência ao longo do tempo (chamados por semana/mês)
- Uma versão com Power Query, para praticar tratamento de dados de várias fontes

---

Feito por Renata Silva, como parte da minha preparação para estágios em TI.
