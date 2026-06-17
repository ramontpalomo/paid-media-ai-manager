# Indice de arquivos — conhecimento reutilizavel de midia paga

Gerado em: 2026-06-10
Objetivo: listar arquivos-fonte que contem conhecimento de gestao de midia paga, criacao de campanha, criacao de anuncio, diagnostico, tracking e operacao. O arquivo `exports/paid-media-ai-manager-starter-kit.md` e a versao consolidada e ja sanitizada para reutilizar com outra marca.

## Arquivo consolidado recomendado

- `/home/node/.openclaw/workspace/exports/paid-media-ai-manager-starter-kit.md`
  - Melhor ponto de partida. Ja esta escrito de forma generica, sem depender da Pareto.

## Skills de raciocinio e operacao

- `/home/node/.openclaw/workspace/skills/campaign-analysis-protocol/SKILL.md`
  - Diagnostico de performance, decomposicao de metricas, modelos mentais e anti-padroes.
- `/home/node/.openclaw/workspace/skills/data-freshness-protocol/SKILL.md`
  - Protocolo obrigatorio para nao usar dados antigos em analises de performance.
- `/home/node/.openclaw/workspace/skills/pareto-campaign-plan/SKILL.md`
  - Estrutura de brief de campanha. Contem informacoes especificas da Pareto; usar como fonte, nao copiar diretamente.
- `/home/node/.openclaw/workspace/skills/pareto-performance-report/SKILL.md`
  - Estrutura de relatorios de performance. Sanitizar referencias Pareto antes de reutilizar.
- `/home/node/.openclaw/workspace/skills/pareto-copywriting/SKILL.md`
  - Guia de copywriting e anti-texto generico. Adaptar para o tom de voz da nova marca.
- `/home/node/.openclaw/workspace/skills/autonomy-framework/SKILL.md`
  - Regras de autonomia, aprovacao e acoes com efeito real.

## Skills de plataformas/API

- `/home/node/shared-skills/meta-ads/SKILL.md`
  - Uso basico da CLI Meta Ads.
- `/home/node/shared-skills/meta-ads/references/queries.md`
  - Comandos Meta Ads para contas, campanhas, insights, anuncios e modificacoes.
- `/home/node/shared-skills/google-ads/SKILL.md`
  - Uso basico da CLI Google Ads.
- `/home/node/shared-skills/google-ads/references/queries.md`
  - GAQL, exemplos de queries e conversao de cost_micros.

## Conceitos reutilizaveis do vault

Estes arquivos podem conter alguma referencia Pareto/cliente; revisar antes de copiar.

- `/home/node/.openclaw/workspace/wiki/concepts/creative-fatigue-in-paid-media.md`
- `/home/node/.openclaw/workspace/wiki/concepts/audience-fatigue-in-paid-media.md`
- `/home/node/.openclaw/workspace/wiki/concepts/cpm-as-campaign-saturation-signal.md`
- `/home/node/.openclaw/workspace/wiki/concepts/meta-ads-budget-efficiency-quadrant.md`
- `/home/node/.openclaw/workspace/wiki/concepts/meta-ads-vs-ga4-attribution-divergence.md`
- `/home/node/.openclaw/workspace/wiki/concepts/meta-ads-conversion-event-mapping.md`
- `/home/node/.openclaw/workspace/wiki/concepts/paid-media-gating-criteria.md`
- `/home/node/.openclaw/workspace/wiki/concepts/google-ads-utm-tracking-pattern.md`
- `/home/node/.openclaw/workspace/wiki/concepts/negative-keyword-strategy-for-google-ads-lead-quality.md`
- `/home/node/.openclaw/workspace/wiki/concepts/landing-page-quality-as-ad-creative-input.md`
- `/home/node/.openclaw/workspace/wiki/concepts/lp-conversion-funnel-diagnosis.md`
- `/home/node/.openclaw/workspace/wiki/concepts/html-css-to-screenshot-ad-creative-generation.md`
- `/home/node/.openclaw/workspace/wiki/concepts/paused-first-campaign-creation-policy.md`
- `/home/node/.openclaw/workspace/wiki/concepts/conversion-tracking-inconsistency.md`
- `/home/node/.openclaw/workspace/wiki/concepts/creative-format-adaptation-for-ad-placements.md`
- `/home/node/.openclaw/workspace/wiki/concepts/ai-driven-b2b-paid-media-targeting.md`
- `/home/node/.openclaw/workspace/wiki/concepts/ai-driven-creative-a-b-testing-for-meta-ads.md`
- `/home/node/.openclaw/workspace/wiki/concepts/b2b-vs-b2c-creative-restrictions.md`
- `/home/node/.openclaw/workspace/wiki/concepts/meta-ads-outcome-leads-campaign-requirements.md`
- `/home/node/.openclaw/workspace/wiki/concepts/google-ads-structured-snippet-pt-br-header-constraint.md`

## Arquivos que NAO recomendo reaproveitar diretamente

- `wiki/entities/*` e `wiki/syntheses/*` sobre campanhas da Pareto: contem historico, IDs, decisoes e dados especificos.
- `scripts/paid-media-sync/*`: contem integracao especifica com Supabase/contas/segredos. Use apenas como referencia tecnica apos sanitizacao.
- `assets/*` e `criativos-*`: contem pecas de campanha especificas, nao conhecimento generico.

## Como usar

1. Comece pelo `paid-media-ai-manager-starter-kit.md`.
2. Use os arquivos de skills como aprofundamento.
3. Use os conceitos do vault como biblioteca complementar.
4. Preencha as perguntas de onboarding com o time da nova marca.
5. Configure a nova IA com as regras de aprovacao e fontes de dados antes de permitir qualquer acao operacional.
