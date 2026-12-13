# ☀️ Projeto de Análise de Dados - Energia Solar

## 📌 Sobre o Projeto

Este projeto simula uma análise de dados realizada para uma empresa do setor de energia solar.

O objetivo foi avaliar a produção dos campos solares, identificar problemas operacionais, aplicar critérios de qualidade nos dados e gerar recomendações para apoiar a tomada de decisão da empresa.

---

## 🎯 Objetivos da Análise

- Avaliar a geração de energia de cada campo solar.
- Remover registros que não atendem aos critérios mínimos da análise.
- Identificar equipamentos com defeito.
- Calcular a geração total após a limpeza dos dados.
- Produzir recomendações de manutenção.

---

## 📊 Conjunto de Dados

Os dados utilizados são fictícios e representam:

- Campo Solar
- Estado
- Geração de Energia (kW)
- Quantidade de Equipamentos
- Equipamentos Defeituosos

---

## 🧹 Processo de Limpeza dos Dados

Foi definido como regra de negócio:

- Excluir campos com geração inferior a 100.000 kW.
- Manter apenas registros válidos para análise operacional.

Campos removidos:

| Campo | Geração (kW) |
|---------|---------:|
| Solar Sul | 95.000 |
| Solar Leste | 85.000 |
| Solar Serra | 70.000 |
| Solar Tropical | 90.000 |

---

## 📈 Resultados

### Campos Mantidos

| Campo | Geração (kW) |
|---------|---------:|
| Solar Norte | 150.000 |
| Solar Oeste | 130.000 |
| Solar Vale | 175.000 |
| Solar Horizonte | 120.000 |
| Solar Campo Verde | 145.000 |
| Solar Central | 110.000 |

### Indicadores

- Campos analisados: **6**
- Campos removidos: **4**
- Geração total após limpeza: **830.000 kW**
- Campo com maior produção: **Solar Vale**
- Campo com mais equipamentos defeituosos: **Solar Norte**

---

## 🔧 Recomendações

### Alta Prioridade
- Solar Norte

### Média Prioridade
- Solar Horizonte
- Solar Central

### Baixa Prioridade
- Solar Oeste
- Solar Campo Verde

### Monitoramento
- Solar Vale

---

## 💡 Principais Insights

- A limpeza dos dados eliminou registros abaixo do padrão definido pela empresa.
- O campo Solar Vale apresentou o melhor desempenho operacional.
- O campo Solar Norte requer atenção imediata devido à quantidade de equipamentos defeituosos.
- A manutenção preventiva pode reduzir falhas futuras e melhorar a eficiência operacional.

---

## 🛠️ Habilidades Demonstradas

- Limpeza de Dados
- Análise Exploratória
- Aplicação de Regras de Negócio
- Geração de Relatórios
- Interpretação de Indicadores
- Pensamento Analítico

---

## 📚 Projeto Desenvolvido Para Estudos

Projeto criado para prática de Análise de Dados utilizando dados fictícios de energia solar, como parte da construção de portfólio profissional.
