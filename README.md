# framefrog-infra-gateway

Terraform da porta de entrada do FrameFrog: **API Gateway REST** (`api.framefrog.com.br`),
**API Gateway WebSocket** (`ws.framefrog.com.br`), a **Lambda authorizer**, o **VPC Link** e os
**NLBs internos** que levam as requisições até os serviços no EKS. Faz parte da **camada
efêmera**.

> **Status:** repositório inicializado. Código será gerado na Construction (AI-DLC).
> Detalhes marcados como *proposta* serão confirmados na Inception.
> Documentação geral: [framefrog-docs](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-docs).

## Arquitetura

```mermaid
flowchart LR
  C[Cliente] -->|HTTPS| REST[API Gateway REST<br/>api.framefrog.com.br]
  C -->|WSS| WS[API Gateway WebSocket<br/>ws.framefrog.com.br]
  REST --> LA[Lambda authorizer<br/>framefrog-auth-lambda]
  WS -->|$connect| LA
  REST -->|VPC Link| NLBV[NLB interno<br/>video-service]
  REST -->|VPC Link| NLBN[NLB interno<br/>notification-service]
  WS -->|VPC Link| NLBV
  NLBV -->|TargetGroupBinding| PODV[pods video-service]
  NLBN -->|TargetGroupBinding| PODN[pods notification-service]
```

## Recursos

| Recurso | Uso |
|---|---|
| API Gateway REST | Rotas `/videos/*`, `/admin/*`, `/notifications/*`; domínio próprio com ACM |
| API Gateway WebSocket | `$connect`, `$disconnect`, push via `@connections` pelo `video-service` |
| Lambda authorizer | Função Java 21 do repositório `framefrog-auth-lambda`; cache de 5 min por token |
| VPC Link | Liga os gateways aos NLBs internos |
| NLBs internos | Um por serviço HTTP; target groups ligados aos pods pelo AWS Load Balancer Controller |
| Throttling | Limites de taxa e de rajada por estágio e por rota |
| Logs de acesso | CloudWatch, sem cabeçalho `Authorization` nem dados pessoais |
| DNS | Registros `api.` e `ws.` na hosted zone do `framefrog-infra-storage` |

## Segurança

- Todas as rotas exigem o authorizer, exceto as explicitamente públicas (ex.: health).
- Serviços sem exposição pública: só são alcançáveis pelo VPC Link.
- CORS restrito a `https://app.framefrog.com.br`.
- TLS 1.2+ nos domínios próprios.
- *Em aberto:* exposição do Keycloak (`auth.framefrog.com.br`) por uma rota sem authorizer
  neste gateway ou por um ALB público.

## Estrutura (proposta)

```text
terraform/
├── rest-api.tf  websocket-api.tf  authorizer.tf  vpc-link.tf  nlb.tf  domains.tf
├── variables.tf
└── outputs.tf
```

## CI/CD

- **PR**: `fmt`, `validate`, Checkov/tfsec, `plan`.
- **`master`**: `apply` (usa o artefato mais recente da `framefrog-auth-lambda`).
- **Workflow manual `destroy`**.
