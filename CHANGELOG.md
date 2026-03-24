# CHANGELOG — workspace-governance

## [1.1.0] — 2026-03-24

### Added
- Secao 9: Tratamento de excecoes (multi-dominio, >3K tokens, binarios, orfaos, arquivamento)
- Secao 10: Protocolo multi-agente (autoria, conflitos, comunicacao inter-agente)
- Secao 11: Evolucao da skill (SemVer, RFC, revisao periodica, anti-padroes)
- Tabela Mestra de Dominios vinculando pasta/domain/tag (Secao 3)
- Glossario de termos tecnicos (RAG, ChromaDB, embeddings, wikilinks)
- Exemplos de anti-padroes (Secao 11)
- Regra de consistencia related_to vs wikilinks

### Changed
- Tabela de domains expandida para Tabela Mestra com alinhamento obrigatorio
- Versao bumped para 1.1.0

### CANN Audit
- Ciclo 1: 8.17/10 (REPROVADO) — GPT 8.6, Gemini 8.0, Grok 7.9
- Ciclo 2: 9.47/10 (APROVADO) — GPT 9.8, Gemini 9.6, Grok 9.0
- Origin: 6 correcoes obrigatorias consolidadas dos 3 auditores

## [1.0.0] — 2026-03-24

### Added
- Estrutura de pastas com decision tree (Secao 1)
- Convencoes de nomes kebab-case (Secao 2)
- Frontmatter obrigatorio compativel BRACHA OS + ChromaDB (Secao 3)
- Taxonomia de 35 tags em 4 eixos: dom-, tipo-, ciclo-, pri- (Secao 4)
- Formato de escrita RAG-optimized com wikilinks, callouts, embeds (Secao 5)
- Memory tiers (Tier 1/2/3) com regras de higiene (Secao 6)
- Template rapido (Secao 7)
- Governanca de tags (Secao 8)

### Context
- Baseada em pesquisa de 4 fontes (Perplexity, web search, docs OpenClaw, mapeamento VPS)
- Preparada para split multi-agente (Clara, Ops, Content, Analyst)
