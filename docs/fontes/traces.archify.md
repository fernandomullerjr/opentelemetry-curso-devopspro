# Para onde vão os traces que vejo no Grafana? {#traces}

O Collector envia os traces ao **Jaeger**. Quando você pesquisa um trace, o **Grafana consulta o Jaeger**. São duas conexões diferentes.

- O destino do Collector é `jaeger:4317`.[](source:exportador)
- A fonte de dados do Grafana aponta para `http://jaeger:16686`.[](source:consulta)

@answer scope="OpenTelemetry · Docker Compose · leitura do código em a999805"
@meta locale=pt-BR style=clean repo_url=https://github.com/fernandomullerjr/opentelemetry-curso-devopspro repo_revision=a99980560aeaf2a462964965259163fd4dfb1cac
@source envio title="Destino OTLP do app-a" path=app-telemetria/compose.yaml lines=9:14
@source python title="Exportador HTTP da aplicação" path=app-telemetria/src/otel/tracing.py lines=22:30
@source registro title="Criação e registro do exportador OTLP" path=app-telemetria/src/otel/tracing.py lines=59:76
@source exportador title="Exportador e pipeline de traces" path=app-telemetria/.docker/collector.yaml lines=18:30
@source consulta title="Fonte Jaeger no Grafana" path=app-telemetria/compose.yaml lines=115:121

## Quem inicia cada conexão? {#caminho}

@sequence id=percurso title="Do app-a à consulta de um trace"
| actor app | app-a | backend | source:envio |
| actor col | Collector | backend | source:exportador |
| actor jaeger | Jaeger | database | source:exportador |
| actor graf | Grafana | frontend | source:consulta |
| phase | Envio dos spans |
| app | col | OTLP HTTP · 4318 |
| col | jaeger | OTLP gRPC · 4317 |
| phase | Consulta no Grafana |
| graf | jaeger | Busca pelo trace ID · 16686 | emphasis |
| jaeger | graf | Spans encontrados | return |

@steps id=leitura
| entrada | app-a | O Python define o destino `/v1/traces`.[](source:python) O processador registrado no provedor envia os spans pelo exportador HTTP.[](source:registro) | percurso | app |
| rota | Collector | O pipeline de traces inclui o exportador `otlp/jaeger`. | percurso | col |
| destino | Jaeger | Recebe os spans e atende às buscas em outra porta. | percurso | jaeger |
| busca | Grafana | Usa a fonte Jaeger para consultar o trace solicitado. | percurso | graf |

## O trace sumiu. Por onde começar? {#triagem}

| O que você observa | O que conferir |
| --- | --- |
| O trace aparece no Jaeger, mas não no Grafana | Confira a fonte Jaeger, o ID e o intervalo da busca no Grafana. |
| O trace também não aparece no Jaeger | Confira se a aplicação gerou spans e se o Collector conseguiu exportá-los. |

@callout level=note title="Limite deste exemplo"
| O diagrama mostra o caminho configurado. Para confirmar a entrega, acompanhe uma requisição real pelo trace ID. |
