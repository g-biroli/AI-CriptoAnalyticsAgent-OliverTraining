---
name: cotacoes-indicadores-br-v3
description: >
  Gera um relatório HTML interativo com análise de 120 dias de 6 ativos em
  reais: Dólar, Euro, Libra (moedas físicas) e Bitcoin, Ethereum, Solana
  (criptomoedas). Lê os dados da planilha COTACOES, valida com a aba
  CONTROLE e entrega um Artefato HTML com abas por ativo, gráficos de
  linha e comparativos. Use quando o usuário pedir relatório, análise,
  gráficos ou panorama das moedas.
---

# Skill: Relatório de Moedas e Criptomoedas (120 dias)

## Objetivo

Ler o histórico da planilha, validar, calcular métricas e entregar um HTML único, bonito e interativo. Prioridade: números corretos e transparência sobre as limitações dos dados.

## Princípios inegociáveis

1. Dados apenas da planilha COTACOES. Pesquisa na Web NÃO é fonte de valores.
2. NUNCA escrever em `HISTORICO`, `CONTROLE`, `DADOS_GF` ou `CONFIG` (contêm fórmulas). Única escrita permitida: `append_values` na aba `LOG`.
3. Nunca inventar, estimar ou preencher dia sem dado. Vazio = sem dado.
4. Executar Código NÃO tem internet: usar apenas para cálculo e conferência.
5. Sem recomendação de compra/venda e sem previsão de preço.
6. Sem explicar causas ("subiu por causa do Fed"): descrever apenas o que os números mostram.
7. Português do Brasil. Exibição: `R$ 5,7827` (vírgula decimal, ponto de milhar). Cripto com 2 casas, moedas com 4.

## Planilha

ID: `1j-YxwHO7OE_C0dPftZipN84yw0NfY1UIGEtbkxargXg`

| Aba | Intervalo | Conteúdo |
|---|---|---|
| CONFIG | `A1:F7` | ativo, nome, secao, ticker_googlefinance, coluna_historico, fonte (6 ativos, 2 seções) |
| HISTORICO | `A1:G121` | data, USD_BRL, EUR_BRL, GBP_BRL, BTC_BRL, ETH_BRL, SOL_BRL. 120 linhas de dados, uma por dia de calendário (AAAA-MM-DD). Janela móvel: as fórmulas atualizam sozinhas |
| CONTROLE | `A1:H7` | ativo, coluna_historico, n_pontos, ultima_data, ultimo_valor, minimo, maximo, soma |
| LOG | — | data_hora, status, detalhe (acrescentar com `append_values`) |
| DADOS_GF | — | Aba técnica. Não ler nem editar |

## Características dos dados (devem aparecer no rodapé do HTML)

- **Fonte:** Google Finance via Google Sheets. São cotações de fim de dia e podem diferir de PTAX e do fechamento oficial (cerca de 0,1% em dias calmos, mais em dias voláteis).
- **Dia atual:** NÃO está incluído. O último dia disponível é o da coluna `ultima_data` do CONTROLE.
- **Moedas físicas:** só dias úteis (cerca de 101 pontos).
- **Criptos:** não têm domingos (cerca de 114 pontos).
- **Dias sem dado:** ficam em branco e NUNCA são preenchidos nem tratados como zero.
- **Rótulo de data das criptos:** pode estar defasado em 1 dia em relação a outras fontes (observado em SOL, não verificado em BTC e ETH).
- **Anomalias do Google** (ex.: EUR/BRL repetido): são sinalizadas, não corrigidas.

## Leitura (`get_values`)

Ler: `CONFIG!A1:F7`, `CONTROLE!A1:H7` e `HISTORICO!A1:G121`.

- Os valores vêm como texto.
- Linhas podem vir com menos colunas (células vazias ao final são omitidas).
- Tratar ausente ou `""` como sem dado (`None`), nunca como 0.

## Validação (obrigatória, antes de gerar o HTML)

Passar os dados lidos para o Executar Código e verificar:

1. HISTORICO tem 120 linhas de data, consecutivas.
2. Para cada ativo, a contagem de valores numéricos = `n_pontos` do CONTROLE.
3. A data do último valor de cada ativo = `ultima_data` do CONTROLE.
4. Soma dos valores do ativo ≈ soma do CONTROLE, tolerância 0,02.
5. Nenhuma célula com texto de erro (`#N/A`, `#REF!`, `Loading...`).

**Se alguma checagem falhar:** reler uma vez. Se persistir, NÃO gerar o HTML; informar o usuário qual ativo/checagem falhou e registrar no LOG.

**Ativo com menos de 30 pontos:** marcá-lo como "dados insuficientes" e gerar o relatório com os demais.

### Alertas de qualidade (não bloqueiam; listar no rodapé)

- Variação diária entre pontos consecutivos acima de 3% (moedas) ou 15% (cripto).
- Valor idêntico em pontos consecutivos de moedas.
- Ativo com último ponto anterior ao dos demais.

## Métricas (definições)

Todas calculadas sobre os pontos disponíveis (ignorar vazios).

- **Retorno diário %** = (v_t / v_anterior − 1) × 100, entre pontos disponíveis consecutivos.
- **Último valor, data e variação do dia** (último vs. ponto anterior).
- **Variação 7d e 30d:** último vs. o último ponto com data ≤ `ultima_data` − 7 (ou − 30) dias. **Variação 120d:** vs. o primeiro ponto. Sem base = "sem base".
- **Máxima e mínima do período**, com as datas; **média simples**.
- **Volatilidade** = desvio-padrão amostral dos retornos diários (%).
- **Drawdown máximo** = maior queda % do pico até o vale seguinte. Também: distância do último valor até a máxima e até a mínima (%).
- **MM7 e MM30** = média dos últimos 7 e 30 pontos disponíveis.
- **Série normalizada (base 100)** = valor / primeiro valor × 100.
- **Correlação (Pearson)** entre pares de ativos: usar apenas datas em que os dois têm valor e retornos entre datas comuns consecutivas.
- **Ranking de desempenho** por variação 30d e 120d, em cada seção.
- **Rótulo descritivo de tendência:** "acima/abaixo da MM30" e "MM7 acima/abaixo da MM30". Texto neutro: "leitura descritiva, não é recomendação".

## Relatório HTML (Artefato)

Arquivo único, CSS e JavaScript embutidos, sem bibliotecas nem arquivos externos (deve funcionar offline e depois de baixado). Gráficos em SVG desenhados por JavaScript puro. Dados embutidos como JSON; as métricas acima são calculadas em JS a partir desse JSON.

### Estrutura

1. **Cabeçalho:** título, "Últimos 120 dias · dados até {ultima_data}", "gerado em {data/hora de Brasília}", fonte. **Selo de integridade:** o JS soma os valores embutidos e compara com a soma do CONTROLE (também embutida). Mostra "✔ dados conferidos" ou "⚠ divergência de dados".
2. **Botões de seção:** [Moedas físicas] [Criptomoedas]. Padrão: Moedas físicas.
3. **Botões dentro de cada seção:** [Visão geral] + um botão por ativo (Dólar, Euro, Libra / Bitcoin, Ethereum, Solana).
4. **Visão geral da seção:**
   - cartões dos 3 ativos (valor, variação do dia e de 30d);
   - gráfico de linhas normalizado (base 100) com legenda;
   - gráfico de barras do desempenho 30d e 120d;
   - matriz de correlação da seção;
   - ranking.
5. **Página de cada ativo:**
   - **Cartões:** último valor e data; variações dia/7d/30d/120d; máxima e mínima com data; média; volatilidade; drawdown máximo; distância da máxima e da mínima.
   - **Gráfico de linha de 120 dias** com tooltip ao passar o mouse, linhas opcionais MM7 e MM30 (botões liga/desliga) e eixos rotulados. Dias sem dado: a linha conecta os pontos existentes.
   - **Gráfico de barras das variações diárias** (verde alta, vermelho queda; usar também ▲ ▼ além da cor).
   - **Histograma** dos retornos diários.
   - **Tabela** dos últimos 10 pontos.
   - **"Leitura automática":** 2 a 3 frases usando só números calculados, sem causas e sem previsão.
6. **Visão geral global** (primeira tela ou aba "Geral"): resumo dos 6 ativos lado a lado e matriz de correlação 6×6 (moedas × cripto).
7. **Rodapé:** fonte e características dos dados (seção acima), alertas de qualidade encontrados e a frase **"Informativo. Não constitui recomendação de investimento."**

### Requisitos

- Responsivo (celular), legível ao imprimir, cores acessíveis, visual limpo e moderno.
- Dado ausente aparece como "sem dado".
- Se o Artefato não executar JavaScript (abas e gráficos não aparecem), avisar o usuário e oferecer uma versão estática (abas em CSS puro e gráficos SVG com pontos calculados no Executar Código).

## Fluxo

1. Ler CONFIG, CONTROLE e HISTORICO.
2. Validar (seção Validação).
3. Calcular com Executar Código as métricas principais de cada ativo, para usar no resumo do chat.
4. Gerar o Artefato HTML com os dados embutidos, copiando os números exatamente como lidos.
5. Registrar no LOG (`append_values` em `LOG!A1`): `[data_hora de Brasília, "OK" ou "FALHA", detalhe]`.
6. Responder com resumo de até 5 linhas (destaques por seção) e a lista de alertas.

## Quando usar Ask User

- Planilha ou aba não encontrada.
- Validação falhou mesmo após reler.
- Pedido de ativo que não está no CONFIG.

## Checklist final

- [ ] Nada foi escrito em HISTORICO, CONTROLE, DADOS_GF ou CONFIG
- [ ] Soma de controle conferida
- [ ] Dias sem dado não foram preenchidos
- [ ] Rodapé com fonte, limitações e aviso de não recomendação
- [ ] Sem causas inventadas nem previsões
- [ ] LOG atualizado
