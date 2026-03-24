# BACKLOG — workspace-governance

## Bugs

(nenhum bug registrado)

## Enhancements

### ENH-001: Script de validacao de frontmatter
- **Prioridade:** P2
- **Descricao:** Script Python que valida frontmatter de todos os arquivos em knowledge/ contra o schema. Verificar: domain/pasta/tag alinhados, campos obrigatorios presentes, tags no vocabulario.
- **Origem:** CANN Ciclo 1 (Praticidade) + Ciclo 2 (Gemini, Grok)
- **Status:** Pendente

### ENH-002: Templates por tipo de documento
- **Prioridade:** P3
- **Descricao:** Criar templates .md para cada document type (briefing, lead, legal, asset, data, draft)
- **Origem:** CANN Ciclo 2 (GPT — exemplos praticos)
- **Status:** Pendente

### ENH-003: Retrofit documentos existentes
- **Prioridade:** P2
- **Descricao:** Script para adicionar frontmatter obrigatorio aos ~100 arquivos existentes em knowledge/
- **Origem:** Criacao v1.0.0
- **Status:** Pendente

### ENH-004: Tags reservadas multi-agent
- **Prioridade:** P3
- **Descricao:** Quando split multi-agente acontecer, adicionar tags agent-ops, agent-content, agent-analyst
- **Origem:** Criacao v1.0.0
- **Status:** Pendente (aguardando split)

### ENH-005: Diagrama Mermaid de fluxo de decisao
- **Prioridade:** P3
- **Descricao:** Adicionar diagrama visual para decision tree (Secao 1) e memory tiers (Secao 6)
- **Origem:** CANN Ciclo 2 (Gemini — architecture visualization)
- **Status:** Pendente

### ENH-006: KPIs de saude do workspace
- **Prioridade:** P3
- **Descricao:** Definir metricas: % compliance frontmatter, contagem de orfaos, taxa de uso de tags, idade media de drafts
- **Origem:** CANN Ciclo 2 (Gemini — workspace health metrics)
- **Status:** Pendente

### ENH-007: Cheat sheet 1-pagina
- **Prioridade:** P3
- **Descricao:** Resumo de 1 pagina para onboarding rapido de novos agentes/humanos
- **Origem:** CANN Ciclo 2 (Grok — facilidade de adocao)
- **Status:** Pendente

### ENH-008: SLAs no processo RFC
- **Prioridade:** P3
- **Descricao:** Definir prazos para avaliacao e aprovacao de mudancas estruturais
- **Origem:** CANN Ciclo 2 (Grok)
- **Status:** Pendente
