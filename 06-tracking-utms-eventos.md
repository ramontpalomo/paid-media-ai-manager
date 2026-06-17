# Tracking, UTMs e eventos


### 6.1 UTM padrao

```text
utm_source=<meta|google|linkedin|tiktok>
utm_medium=<paid_social|paid_search|display|video>
utm_campaign=<slug_da_campanha>
utm_content=<slug_do_criativo>
utm_term=<keyword_ou_audience>
```

Exemplo:

```text
https://site.com/lp?utm_source=meta&utm_medium=paid_social&utm_campaign=auditoria_maturidade_ia_001&utm_content=banner_indice_maturidade
```

### 6.2 Eventos recomendados

Lead generation:

- PageView
- ViewContent ou LandingPageView
- Lead
- Contact
- Schedule

Ecommerce:

- ViewContent
- AddToCart
- InitiateCheckout
- Purchase

B2B complexo:

- Lead
- QualifiedLead
- MeetingBooked
- OpportunityCreated
- ClosedWon

### 6.3 Validacao minima

Antes de ativar:

- Pixel/tag dispara na LP.
- Evento principal dispara no formulario/CTA correto.
- UTMs aparecem no CRM/analytics.
- Conversao e atribuida ao canal certo.
- Dashboard consegue ler campanhas, anuncios e performance.

---

