# 📊 Análise de Dados — Steam Store Games (Power BI)

Projeto de Business Intelligence desenvolvido no Power BI com o objetivo de analisar o mercado de jogos da Steam, apoiando decisões de publicação e investimento com base em volume de lançamentos, precificação, suporte a plataformas e taxa de aprovação dos jogadores.

## 🎯 Principais Indicadores (KPIs)

- **Total de Jogos Analisados:** ~27 mil títulos
- **Taxa de Aprovação Média:** 81,22%
- **Jogos Gratuitos (Free-to-Play):** 44,61% do catálogo

## 🖥️ Estrutura do Dashboard

### 1. Visão Geral
Apresenta os principais KPIs do catálogo, distribuição por perfil de plataforma, evolução de lançamentos ao longo dos anos e segmentação temporal por ano.

### 2. Preço e Mercado
Compara o volume de jogos e a taxa de aprovação por faixa de preço, além de trazer uma tabela detalhada de títulos com filtro interativo por plataforma (`Apenas Windows` vs. `Multiplataforma`).

## 🛠️ Arquitetura e Recursos Técnicos

- **Modelagem de Dados:** Esquema Estrela (Star Schema) conectando a tabela fato `steam` às dimensões `d_calendario`, `d_plataforma`, `d_desenvolvedor` e `d_faixa_preco`.
- **Medidas DAX:** Tabela dedicada `_Medidas` com 13 métricas criadas (incluindo `Total de Jogos`, `Taxa de Aprovação %`, `Preço Médio` e `% Jogos Gratuitos`).
- **Segurança em Nível de Linha (RLS):** Perfis configurados e validados para `Apenas Windows` e `Multiplataforma`.
- **Formato do projeto:** Power BI Project (PBIP), com modelo semântico em TMDL.

## 📁 Arquivos do Repositório

- `steam.bi.pbip` — Projeto do Power BI (abrir este arquivo no Power BI Desktop)
- `steam.bi.Report/` — Definição do relatório (páginas e visuais)
- `steam.bi.SemanticModel/` — Modelo semântico em TMDL (tabelas, medidas, relações e RLS)
- `steam.csv` — Base de dados utilizada na análise
- `projeto_steam (2).zip` — Pacote completo do projeto compactado

## ▶️ Como abrir o projeto

1. Baixe o repositório (**Code → Download ZIP**) e extraia em uma pasta.
2. Abra o arquivo `steam.bi.pbip` no Power BI Desktop.
3. Se os dados não carregarem, ajuste o caminho da fonte: **Transformar dados → Configurações da fonte de dados → Alterar origem** e selecione o `steam.csv` da pasta extraída.
4. Clique em **Atualizar** para recarregar os dados.

> **Observação:** a fonte de dados original aponta para um caminho local (`C:\Users\heito\Downloads\steam.csv\steam.csv`), por isso o passo 3 pode ser necessário em outro computador.
