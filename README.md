# My Skill Ledger

Skills pessoais para engenharia e produção de aplicativos, agrupadas por finalidade. Cada skill é uma pasta com um `SKILL.md`; o nome da pasta é igual ao `name` da skill.

Os nomes das skills (`name`) ficam em inglês porque são identificadores: é por eles que uma skill cita a outra e que as ferramentas as encontram. Todo o resto está em pt-BR.

## Catálogo

### product
| Skill | Finalidade |
|---|---|
| [product-evaluation](product/product-evaluation/SKILL.md) | Põe uma ideia de produto à prova e devolve um veredito GO / WEAK GO / NO-GO. |

### requirements
| Skill | Finalidade |
|---|---|
| [requirements-elicitation](requirements/requirements-elicitation/SKILL.md) | Extrai o conhecimento das partes interessadas e registra achados com fonte, conflitos e lacunas. |
| [requirements-gathering](requirements/requirements-gathering/SKILL.md) | Transforma os achados numa especificação de requisitos verificável. |

### planning
| Skill | Finalidade |
|---|---|
| [backlog-slicing](planning/backlog-slicing/SKILL.md) | Divide os requisitos em histórias verticais pequenas, com critérios de aceite e tamanhos. |

### design
| Skill | Finalidade |
|---|---|
| [event-storming](design/event-storming/SKILL.md) | Descobre eventos de domínio, comandos, políticas e pontos críticos antes de modelar. |
| [bounded-context-mapping](design/bounded-context-mapping/SKILL.md) | Mapeia os contextos delimitados e suas relações (Cliente–Fornecedor, Camada Anticorrupção, Kernel Compartilhado…). |
| [domain-modeling](design/domain-modeling/SKILL.md) | Modela agregados, entidades, objetos de valor, invariantes e políticas. |
| [architecture-decision-record](design/architecture-decision-record/SKILL.md) | Registra uma decisão técnica com alternativas, consequências e reversibilidade. |
| [technical-spike](design/technical-spike/SKILL.md) | Planeja e registra uma prova de conceito com tempo limitado para uma incerteza técnica. |
| [api-design](design/api-design/SKILL.md) | Desenha um contrato HTTP a partir do modelo de domínio e rascunha o OpenAPI. |
| [data-migrations](design/data-migrations/SKILL.md) | Mapeia agregados para um esquema e planeja migrações sem downtime, com rollbacks. |

### quality
| Skill | Finalidade |
|---|---|
| [testing](quality/testing/SKILL.md) | Decide o que testar e onde, em qualquer linguagem, seguindo os idiomas do código. |

### typescript
| Skill | Finalidade |
|---|---|
| [ts-module-layout](typescript/ts-module-layout/SKILL.md) | Organiza os módulos por contexto, sem ciclos, barrel files ou pastas genéricas; verifica as regras no CI. |
| [ts-async-patterns](typescript/ts-async-patterns/SKILL.md) | Escolhe de propósito concorrência limitada, timeouts com AbortSignal, backpressure e desligamento limpo. |
| [ts-testing](typescript/ts-testing/SKILL.md) | Idiomas de TypeScript/JavaScript para escrever os testes. Use com `testing`. |
| [ts-code-review](typescript/ts-code-review/SKILL.md) | Revisa código TS/JS: segurança de tipos, fronteiras, erros, vazamentos assíncronos, acoplamento e idiomas. |

### frontend
| Skill | Finalidade |
|---|---|
| [frontend-architecture](frontend/frontend-architecture/SKILL.md) | Organiza um front-end React/Next.js por funcionalidade: Server × Client Components, estado do servidor × do cliente, formulários e fronteiras de erro. |
| [accessibility-review](frontend/accessibility-review/SKILL.md) | Revisa telas contra a WCAG 2.2 AA com ferramentas e testes manuais (teclado, leitor de tela, contraste). |
| [web-performance](frontend/web-performance/SKILL.md) | Diagnostica LCP, INP e CLS com dados de campo e de laboratório e propõe correções medidas. |

### security
| Skill | Finalidade |
|---|---|
| [threat-modeling](security/threat-modeling/SKILL.md) | Encontra ameaças com STRIDE e transforma as mitigações em requisitos e testes. |

### operations
| Skill | Finalidade |
|---|---|
| [observability](operations/observability/SKILL.md) | Deriva SLOs, métricas, logs, traces e alertas a partir dos requisitos. |
| [query-performance](operations/query-performance/SKILL.md) | Lê planos de EXPLAIN ANALYZE e propõe índices e reescritas. |
| [incident-postmortem](operations/incident-postmortem/SKILL.md) | Escreve um postmortem sem culpados, com linha do tempo, fatores contribuintes e ações. |

### delivery
| Skill | Finalidade |
|---|---|
| [ci-pipeline-review](delivery/ci-pipeline-review/SKILL.md) | Revisa o GitHub Actions: cache, matriz, gates, segredos e permissões. |
| [docker-compose-review](delivery/docker-compose-review/SKILL.md) | Revisa healthchecks, redes, volumes, imagens e paridade dev/prod. |
| [release-checklist](delivery/release-checklist/SKILL.md) | Verificação de go/no-go de migrações, flags, rollback, observabilidade e comunicação. |
| [dependency-upgrade](delivery/dependency-upgrade/SKILL.md) | Atualiza dependências com segurança: um major por vez, changelogs lidos, conflitos de peer sem forçar. |

### ai
| Skill | Finalidade |
|---|---|
| [prompt-spec](ai/prompt-spec/SKILL.md) | Escreve prompts diretivos de backend/frontend para agentes de código, com análise do código primeiro. |

### compliance
| Skill | Finalidade |
|---|---|
| [lgpd-compliance](compliance/lgpd-compliance/SKILL.md) | Classifica dados pessoais sob a LGPD e deriva bases legais, retenção e controles. |

### communication
| Skill | Finalidade |
|---|---|
| [executive-writing](communication/executive-writing/SKILL.md) | Transforma análises em resumos, memorandos e comunicados orientados à decisão. |

### git
| Skill | Finalidade |
|---|---|
| [commit-message](git/commit-message/SKILL.md) | Escreve mensagens no Conventional Commits a partir do diff e da finalidade do branch; faz o commit com aprovação. |
| [pull-request](git/pull-request/SKILL.md) | Escreve o título e o corpo de um PR a partir do branch; abre o PR com aprovação. |
| [release-notes](git/release-notes/SKILL.md) | Escolhe o incremento semver e escreve as notas de release para os usuários; cria a tag com aprovação. |

## Encadeamento típico

`product-evaluation` → `requirements-elicitation` → `event-storming` → `requirements-gathering` → `backlog-slicing` → `bounded-context-mapping` → `domain-modeling` / `api-design` / `data-migrations` / `ts-module-layout` / `architecture-decision-record` / `technical-spike` → `frontend-architecture` → `threat-modeling` → `prompt-spec` (quando um agente implementa) → `testing` + `ts-testing` → `ts-code-review` → `observability` → `commit-message` → `pull-request` → `ci-pipeline-review` → `release-checklist` → `release-notes` → `executive-writing`

`lgpd-compliance` acompanha qualquer passo que mexa com dados pessoais. `commit-message` fecha qualquer passo que altere o repositório. `ts-async-patterns` se aplica sempre que código TypeScript/JavaScript precisar de concorrência, e `docker-compose-review` sempre que arquivos compose ou Dockerfiles mudarem. `accessibility-review` e `web-performance` acompanham toda tela nova ou alterada. `dependency-upgrade` roda sempre que pacotes ou o runtime mudam. `query-performance` e `incident-postmortem` rodam sob demanda, em produção.

## Instalação

As ferramentas esperam uma pasta por skill, não os catálogos. Faça link ou upload das pastas-folha, por exemplo:

```sh
ln -s "$PWD"/*/*/ ~/.claude/skills/
```
