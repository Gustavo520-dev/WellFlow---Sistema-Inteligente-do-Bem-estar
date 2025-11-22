# 📘 WellFlow – Sistema de Acompanhamento de Bem-Estar do Colaborador

> Global Solution – Computational Thinking with Python  
> **Curso:** Engenharia de Software | **FIAP**

## 👨‍💻 Autor
**Nome:** Gustavo Cavalcanti  
**Disciplina:** Computational Thinking with Python

---

## 🎯 Objetivo do Projeto
O **WellFlow** é uma solução desenvolvida em Python para monitorar a saúde mental e o clima organizacional de uma equipe. O sistema simula a coleta diária de feedback dos colaboradores, processa esses dados cruzando com perfis pré-existentes e gera diagnósticos automáticos para auxiliar a gestão na tomada de decisão.

O projeto foi construído atendendo rigorosamente aos requisitos de estruturas de programação fundamentais, incluindo manipulação de dados com Pandas e visualização com Matplotlib.

## 🚀 Funcionalidades
- **Área do Funcionário:**
  - Login via ID.
  - Registro de humor, conflitos e sobrecarga diária.
  - Feedback imediato com recomendações personalizadas.
- **Área do Gerente:**
  - Acesso protegido por senha.
  - Visualização de relatórios consolidados.
  - Geração de gráficos de desempenho/risco.
  - Consulta de dados cadastrais dos funcionários.
- **Inteligência de Dados:**
  - Cálculo de score de risco baseado em múltiplos fatores.
  - "Mini-IA" que seleciona a melhor situação/solução baseada no score.

## 🛠 Tecnologias Utilizadas
- **Python 3.x**
- **Pandas** (Manipulação de DataFrames e leitura de Excel/CSV)
- **Matplotlib** (Geração de gráficos)
- **OS/Sys** (Manipulação de sistema de arquivos e fluxo)

## 📋 Estruturas Obrigatórias Implementadas (Checklist GS)
O código integra os seguintes pilares de avaliação:

| Estrutura | Implementação no Código |
| :--- | :--- |
| **Entrada** | Coleta de dados via `input()` com validação de tipos. |
| **Saída** | Relatórios em console, exportação para CSV e Gráficos PNG. |
| **Repetição** | Loops `while True` para menus e validação de dados. |
| **Condição** | Estruturas `if/else/elif` para fluxo de decisão e lógica de negócio. |
| **Funções** | Código 100% modularizado em funções específicas. |
| **Função Interna** | Uso de *Nested Functions* (`submenu` dentro de `menu_gerente`). |
| **DataFrame** | Leitura de base de dados (`xlsx`) e escrita de relatórios (`csv`). |

## ⚙️ Como Executar o Projeto

### Pré-requisitos
Certifique-se de ter as bibliotecas necessárias instaladas:
```bash
pip install pandas matplotlib openpyxl
