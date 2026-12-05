# FXPPL — DataForge Enterprise Platform

> [!WARNING]
> **🚧 PROJETO EM DESENVOLVIMENTO ATIVO / UNDER ACTIVE DEVELOPMENT 🚧**
>
> Este repositório é a vitrine pública de acompanhamento do projeto **FXPPL / DataForge Enterprise**.
> O código-fonte, pipelines internos, contratos de dados e infraestrutura operacional permanecem em repositório privado enquanto a arquitetura passa pelos ciclos de desenvolvimento, auditoria de segurança e validação.

---

## Visão Geral

**DataForge** é uma plataforma modular e orientada a metadados para **ingestão, validação, transformação e governança de dados** em camadas (*Bronze → Silver → Quarantine / Gold*).

### Pilares Arquiteturais em Construção
- **Ingestão Agnóstica e Segura**: suporte a múltiplos formatos (`CSV`, `JSON`, `JSONL`, `XLS`, `XLSX`), diretório monitorado (*Directory Watcher*) e endpoint HTTP local de intake, com verificação de assinatura/magic bytes, limites de tamanho e proteção contra path traversal.
- **Imutabilidade e Rastreabilidade**: preservação dos arquivos originais na camada *Bronze* com hash `SHA-256`, `run_id` único e relatórios estruturados de execução.
- **Qualidade Determinística e Quarentena**: separação explícita entre registros aceitos (*Silver Parquet*) e rejeitados (*Quarantine*), sem descarte silencioso de dados.
- **Contratos de Dados & Governança**: evolução planejada para contratos YAML versionados, catálogo de metadados em PostgreSQL, object storage compatível com S3 e camada analítica read-only (API/BI).

---

## Status do Roadmap

| Fase | Escopo | Status |
|---|---|---|
| **Phase 0** | Baseline de engenharia, governança e fronteiras de domínio (Ports & Adapters) | ✅ Concluída (Interno) |
| **Phase 1** | MVP Ingestion (CSV/JSON/XLS/XLSX, Storage atômico, Directory Watcher, API Intake, CLI) | ✅ Concluída (Interno) |
| **Phase 2** | Contratos YAML versionados, regras determinísticas de qualidade e quarentena auditável | 🚧 Próxima Sprint |
| **Phase 3–6** | Catálogo PostgreSQL, S3, orquestração, benchmark de escala e serving API/BI | 🗓️ Planejado |

---

> **Nota:** Este repositório público exibe intencionalmente apenas este `README.md` durante a fase de desenvolvimento (`v0.x`). Nenhuma credencial, dataset privado ou código interno é publicado aqui.
