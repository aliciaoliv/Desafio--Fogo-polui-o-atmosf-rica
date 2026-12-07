# Análise da Relação entre Focos de Calor e Qualidade do Ar ($\text{PM}_{2.5}$)

Projeto desenvolvido para investigar o impacto temporal das queimadas na concentração de material particulado fino ($\text{PM}_{2.5}$) e classificar a criticidade ambiental nos municípios de **São Paulo (SP)** e **Rio de Janeiro (RJ)** entre **01/11/2025 e 31/12/2025**.

🔗 **[Abrir Notebook no Google Colab](https://colab.research.google.com/drive/14E5SkgMt8B3TImboH0eHmf66e24RUeSF#scrollTo=_EROglHTXgrl)**

---

## 1. A solução:

1. **Integração e Padronização de Bases do INPE:** Cruza dados diários de reanálise calibrada de $\text{PM}_{2.5}$ (**SISAM**) com detecções pontuais de satélites (**BDQueimadas**), normalizando nomes de estados/municípios e agregando ocorrências por dia.
2. **Análise de Defasagem Temporal (*Lags*):** Avalia a **Correlação de Spearman ($\rho$)** entre os focos registrados no dia $t$, $t-1$ e $t-2$ e a qualidade do ar no dia $t$, identificando o tempo de resposta atmosférica (significativo no *lag* de 2 dias para ambos os municípios).
3. **Índice de Criticidade Fogo-Ar (ICFA):** Sintetiza a severidade ambiental em uma escala de `0` a `100` (classificada em *Baixa*, *Moderada*, *Alta* e *Crítica*), ponderando a concentração média de $\text{PM}_{2.5}$ em relação às metas da OMS ($60\%$) e a frequência de dias com focos de calor ($40\%$).

---

## 2. Como executar no Google Colab:

1. **Acesse o notebook:** Clique no link do Google Colab no topo deste documento.
2. **Prepare os arquivos de entrada:** No menu lateral esquerdo do Colab, clique no ícone de **Arquivos** (pasta) e faça o upload dos três arquivos `.zip` originais diretamente na raiz (`/`):
   * `sisam_municipio_reanalise_pm2_5_calibrado_diario_2025-11-01_2025-12-31.zip`
   * `focos_AmericaDoSul_Brasil_SaoPaulo_2025-11-01_2025-12-31-v2.zip`
   * `focos_AmericaDoSul_Brasil_RioDeJaneiro_RioDeJaneiro_2025-11-01_2025-12-31.zip`
3. **Execute o pipeline:** No menu superior, clique em **Ambiente de execução** (`Runtime`) > **Executar tudo** (`Run all`).
4. **Resultados:** O notebook exibirá as tabelas consolidadas do ICFA e das correlações de Spearman, além de gerar e salvar o gráfico comparativo (`grafico_serie_temporal.png`).