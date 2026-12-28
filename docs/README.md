# Documentação visual do projeto

Este repositório reúne as anotações do curso de OpenTelemetry (`aulas/`) e um laboratório prático (`app-telemetria/`): três microsserviços FastAPI que enviam traces, métricas e logs a um OpenTelemetry Collector.

Os diagramas foram gerados com o [archify](https://github.com/tt-a1i/archify) a partir do código no commit `a999805`. Cada um tem uma versão HTML interativa. O GitHub não a renderiza: clone o repositório e abra o arquivo no navegador.

## 1. Arquitetura

O código em `src/` é o mesmo nos três serviços; as variáveis de ambiente definem o papel de cada um. O Collector recebe tudo por OTLP, envia traces ao Jaeger e logs ao Loki e expõe as métricas, que o Prometheus busca na porta 8889. O Grafana consulta os três.

![Arquitetura do laboratório](arquitetura.svg)

[Versão interativa](arquitetura.html)

### Docker Compose e Kubernetes

O diagrama mostra o ambiente do Docker Compose. No Kubernetes há estas diferenças:

| | Docker Compose | Kubernetes |
|---|---|---|
| Chamadas entre apps | app-a → app-b → app-c, e app-a → app-c | app-a → app-b → app-c |
| Configuração do Collector | `.docker/collector.yaml` | Helm, com `k8s/values.yaml` |
| Envio de logs ao Loki | exporter `otlphttp` | exporter `loki` |
| Acesso ao app-a | porta 8000 | Service na porta 80, NodePort 30001 |
| Acesso ao Grafana | porta 3000 | Service na porta 3000, NodePort 30000 |
| Acesso ao Prometheus | porta 9090 | Service na porta 9090, NodePort 30002 |

## 2. Fluxo de uma requisição

Um `POST /process` passa pelos serviços em sequência, e cada um acrescenta seu nome à lista. O header `traceparent` mantém todos os spans no mesmo trace. Nas respostas, `a`, `b` e `c` abreviam `app-a`, `app-b` e `app-c`.

![Fluxo de um POST /process](fluxo-requisicao.svg)

[Versão interativa](fluxo-requisicao.html)

## 3. Mapa do repositório

![Mapa do repositório](mapa-repositorio.svg)

[Versão interativa](mapa-repositorio.html)

## 4. One-Page de traces

Para onde vão os traces que vejo no Grafana? O Collector envia os spans para o Jaeger. O Grafana consulta o Jaeger em outra porta. A página interativa mostra essas duas conexões e sugere onde começar a investigação quando a busca não retorna o trace.

[Captura da página](traces.png) · [HTML interativo](traces.html) · [Fonte em Markdown](fontes/traces.archify.md)

Depois de clonar o repositório, abra `docs/traces.html` no navegador e use **Play messages** para acompanhar a sequência. O exemplo representa a configuração no commit `a999805`. Não houve medição de tráfego.

Para gerar a página novamente, use o [Archify 3.4.0](https://github.com/tt-a1i/archify/tree/61a8366a3cb50b2c6c69a0b9570adce324bcce15) a partir da raiz do laboratório. Substitua o caminho da CLI pelo da sua instalação.

```bash
node /caminho/para/archify/archify/bin/archify.mjs finalize explainer docs/fontes/traces.archify.md .archify/traces.html --repo-root . --json
```

[Licenças e créditos do Archify](licencas/archify/)

## Como atualizar

Os arquivos em `fontes/` são a origem dos diagramas. Edite o JSON e, com o archify clonado e um Chrome ou Chromium instalado, rode a partir da raiz deste repositório (exemplo para a arquitetura):

```bash
node <archify>/archify/bin/archify.mjs finalize architecture docs/fontes/arquitetura.json .archify/arquitetura.html --repo-root . --quality showcase
node <archify>/archify/bin/export-svg.mjs .archify/arquitetura.html .archify/arquitetura.svg light
```

Depois, copie o HTML e o SVG para `docs/`. Os outros tipos são `sequence` (`fluxo-requisicao`) e `tree` (`mapa-repositorio`). Se o código citado mudou, atualize também `meta.repository.revision` e as linhas em `sources` e `citations`.
