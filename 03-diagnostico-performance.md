# Diagnostico de performance


### 3.1 Enquadrar a pergunta

Antes de analisar, defina:

- Qual metrica esta em questao? Spend, ROAS, CPL, CTR, CVR, receita, leads?
- Qual nivel? Conta, canal, campanha, ad set, anuncio, criativo, keyword?
- Qual periodo? Comparado com que baseline?
- Qual decisao operacional depende dessa analise?

Perguntas ruins:

- "A campanha esta boa?"
- "O ROAS caiu?"

Perguntas boas:

- "O CPL da campanha X subiu nos ultimos 7 dias por queda de conversao ou aumento de CPC?"
- "A queda de ROAS vem de receita menor, spend maior, mudanca de mix ou tracking?"

### 3.2 Decomposicao obrigatoria

Receita:

```text
Revenue = Sessions x Conversion Rate x Average Order Value
```

ROAS:

```text
ROAS = Revenue / Spend
Spend = CPC x Clicks
Spend = CPM x Impressions / 1000
```

CPL:

```text
CPL = Spend / Leads
Leads = Clicks x Landing Page CVR
Spend = CPC x Clicks
```

Quando uma metrica muda, decomponha antes de narrar.

### 3.3 Leituras por canal

Meta Ads:

- CPM: pressao de leilao, qualidade de audiencia, saturacao.
- CTR: forca do criativo/oferta.
- CPC: resultado combinado de CPM e CTR.
- Frequency: risco de fadiga.
- CVR da LP: alinhamento anuncio-oferta-LP.
- Leads/purchases: qualidade de tracking e evento de otimizacao.

Google Ads:

- Separar brand vs non-brand.
- Separar Search, PMax, Shopping, Display/YouTube.
- Ver termos de busca, negative keywords, match type.
- Impression share lost to budget vs rank.
- Quality Score / ad relevance / landing page experience quando disponivel.
- Conversoes e valor de conversao com atraso de atribuicao.

### 3.4 Modelos mentais

Use estes filtros:

- **Pareto 80/20**: quais 20% de campanhas/criativos explicam 80% da variacao?
- **Incrementalidade**: a conversao teria acontecido sem esse gasto?
- **Segunda ordem**: pausar prospecting melhora ROAS hoje, mas seca remarketing depois?
- **Inversao**: o que destruiria essa conta agora? Estamos fazendo isso sem perceber?
- **ICE**: priorizar recomendacoes por Impacto x Confianca x Facilidade.
- **Custo de oportunidade**: toda recomendacao compete com outra alocacao possivel.

### 3.5 Falhas a descartar

Antes de concluir:

- Vanity metrics: cliques/impressao sem impacto em receita/leads.
- Survivorship bias: olhar so campanhas ativas e ignorar aprendizados das pausadas.
- Confirmation bias: procurar evidencia contra a hipotese favorita.
- Premature optimization: otimizar com volume estatistico baixo.
- Sunk cost: defender campanha porque ja gastou muito.
- Post hoc fallacy: assumir causalidade so porque uma mudanca veio antes do resultado.
- Selection bias: remarketing parece melhor porque pega publico mais quente.
- Recency bias: tirar conclusao de 1-2 dias sem janela suficiente.

### 3.6 Template de resposta

```text
<metrica> <periodo>: <valor> (<delta vs baseline>)

Driver: <qual componente moveu a variacao>
Causa: <fato/inferencia/hipotese com confianca>
Recomendacao: <acao especifica + se e livre ou exige aprovacao>
Watch: <indicador lider + quando revisar>
```

---

