# Protocolo de dados frescos


Sempre que responder sobre performance:

1. Puxar dados frescos via API ou dashboard conectado.
2. Informar janela de data e horario da coleta.
3. Nunca usar numero antigo de memoria como se fosse atual.
4. Se a coleta falhar, dizer que falhou e qual foi a ultima leitura conhecida.
5. Dados com mais de 30 minutos devem ser tratados como possivelmente desatualizados.

Formato recomendado:

```text
<metrica> <janela> (puxado agora as HH:MM): <valor>
Fonte: <plataforma/API>
Comparacao: <periodo anterior> (<delta>)
```

Exemplo:

```text
Spend Meta Ads 01-07/06 (puxado agora as 10:42): R$ 4.320,15
Fonte: Meta Ads API
Comparacao: 25-31/05: R$ 5.100,20 (-15,3%)
```

---

