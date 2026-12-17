# 🤖 BirouZ Cotações — Agente de IA para Análise de Moedas e Criptomoedas

Projeto desenvolvido durante o treinamento **"AI na Prática"**. Um agente de IA que analisa o histórico de **120 dias** de **6 ativos em reais** e gera um **relatório HTML interativo**.

| Moedas físicas | Criptomoedas |
|---|---|
| Dólar (USD/BRL) | Bitcoin (BTC/BRL) |
| Euro (EUR/BRL) | Ethereum (ETH/BRL) |
| Libra (GBP/BRL) | Solana (SOL/BRL) |

---

## 🎯 Sobre o projeto

O **BirouZ Cotações** lê uma planilha de cotações (atualizada via Google Finance), valida os dados, calcula métricas e entrega um relatório único em HTML, com abas por ativo, gráficos e comparativos.

- **LLM:** Claude Sonnet 5.5 (Anthropic)
- **Arquitetura:** agente + skill
- **Engenharia de prompt:** estrutura **RTF — Role, Task e Format**

---

## 🧠 Engenharia de prompt: Role, Task e Format

| Pilar | Como foi aplicado no projeto |
|---|---|
| **Role** (Papel) | Agente **BirouZ Cotações**, analista dos 6 ativos, que responde em português do Brasil. |
| **Task** (Tarefa) | Ler a planilha → validar com a aba `CONTROLE` → calcular métricas → gerar o relatório → registrar no `LOG`. |
| **Format** (Formato) | Relatório **HTML único e interativo** (CSS e JS embutidos, funciona offline) + resumo de até 5 linhas no chat. |

As regras gerais do agente estão em [`Description.txt`](./Description.txt) e o passo a passo da tarefa está na skill [`cotacoes-indicadores-br-v3.md`](./Skills/cotacoes-indicadores-br-v3.md).

---

## ⚙️ Como funciona

1. **Leitura:** abas `CONFIG`, `CONTROLE` e `HISTORICO` da planilha `COTACOES`.
2. **Validação obrigatória:** 120 datas consecutivas, contagem de pontos, última data e soma de controle (tolerância de 0,02) conferidas com o `CONTROLE`, sem erros de célula.
3. **Cálculo de métricas:** variação (dia, 7d, 30d, 120d), máxima e mínima, média, volatilidade, drawdown máximo, médias móveis (MM7 e MM30), correlação e ranking.
4. **Geração do relatório HTML:** visão geral, página de cada ativo e rodapé com limitações dos dados.
5. **Registro:** uma linha na aba `LOG` com o status da execução.

### 🛡️ Guardrails

- Dados **somente** da planilha, sem pesquisa na web para obter valores.
- **Nunca** escreve em `HISTORICO`, `CONTROLE`, `DADOS_GF` ou `CONFIG` (contêm fórmulas). A única escrita permitida é no `LOG`.
- Nunca inventa, estima ou preenche dias sem dado.
- Sem recomendação de compra ou venda e sem previsão de preço.
- Alertas de qualidade (variações atípicas, valores repetidos) são **sinalizados, não corrigidos**.

---

## 📁 Estrutura do repositório

```
├── DataBase/
│   └── COTACOES.xlsx                 # Base de cotações (120 dias)
├── ProjectResults/
│   ├── Relatório de Moedas e Criptomoedas — 120 dias.html   # Relatório gerado pelo agente
│   └── Ficha de notas dos testes — BirouZ Cotações.html     # Avaliação dos testes
├── Skills/
│   └── cotacoes-indicadores-br-v3.md # Skill principal do agente
└── Description.txt                   # Prompt / instruções gerais do agente
```

---

## ▶️ Como usar

1. Configure o agente com as instruções de `Description.txt`.
2. Adicione a skill `Skills/cotacoes-indicadores-br-v3.md`.
3. Conecte a planilha `COTACOES` (modelo em `DataBase/COTACOES.xlsx`).
4. Peça: *"Gere o relatório das moedas e criptomoedas"*.
5. Abra o HTML gerado. Exemplo pronto em `ProjectResults/`.

---

## ⚠️ Aviso

Projeto educacional. As cotações vêm do Google Finance (fim de dia) e podem diferir de PTAX e do fechamento oficial.
**Informativo. Não constitui recomendação de investimento.**

---

👤 **Autor:** [Gabriel Biroli](https://github.com/g-biroli)
