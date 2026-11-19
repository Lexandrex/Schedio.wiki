# Monitoramento e observabilidade

## O que é observado

| Sinal | Ferramenta | Onde ver |
|---|---|---|
| Disponibilidade | Monitor externo (UptimeRobot) chamando `GET /api/health` a cada 5 min | Painel do UptimeRobot; alerta por e-mail |
| Logs ao vivo | App Service Log Stream | *Portal do Azure → App Service → Monitoring → Log stream* |
| Histórico de logs (30 dias) | Log Analytics (`log-schedio-prod`) | *Logs*, consultas abaixo |
| Métricas | Métricas do App Service (requisições, tempo de resposta, erros HTTP, CPU, memória) | *App Service → Monitoring → Metrics* |
| Deploy | GitHub Actions + smoke test | Aba *Actions* |

## Health check

`GET /api/health` responde o estado de cada parte:

| Situação | Resposta |
|---|---|
| Tudo certo | `200`, `status: ok` |
| Banco fora | `500` — o monitor alerta |
| SMTP com problema | `200`, `smtp: error` — só os logs mostram |
| Cloudinary sem configuração | `200`, `storage: not-configured` |

## Consultas úteis (Log Analytics)

```kusto
// Saída do servidor (console.log e console.error)
AppServiceConsoleLogs
| where TimeGenerated > ago(24h)
| order by TimeGenerated desc
```

```kusto
// Requisições que terminaram em erro 5xx
AppServiceHTTPLogs
| where ScStatus >= 500
| project TimeGenerated, CsMethod, CsUriStem, ScStatus, TimeTaken
| order by TimeGenerated desc
```

```kusto
// Tempo de resposta médio por rota (RNF-01: < 2 s)
AppServiceHTTPLogs
| where TimeGenerated > ago(7d)
| summarize media_ms = avg(TimeTaken), p95_ms = percentile(TimeTaken, 95), total = count() by CsUriStem
| order by p95_ms desc
```

## Quando algo dá errado

1. O alerta do monitor chega por e-mail.
2. O **Log stream** mostra o `console.error` do handler de erro do `server.js`, com a pilha.
3. Se o problema veio de um deploy, faça o rollback (ver [[CI CD e deploy]]).
