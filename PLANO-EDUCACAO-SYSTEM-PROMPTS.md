# Plano de Educação: Padrões e Evolução de System Prompts

> Baseado na análise do repositório `system_prompts_leaks` (248 arquivos, ~221 mil linhas, 13 fornecedores, 562 commits de evolução). Objetivo: criar uma cultura educacional para entender, de forma fácil e didática, os padrões de system prompts — e capacitar pessoas a construir sistemas cada vez mais robustos **e** simples.

---

## 1. Diagnóstico: o que o repositório ensina

### 1.1 O acervo

| Eixo | O que existe | Valor didático |
|------|--------------|----------------|
| **Séries evolutivas** | Claude Opus 4.5→4.8→Fable 5; GPT-5→5.5; Gemini 2.0→3.5; Grok 3→4.3 | Estudar **evolução por diff** — o que cada geração aprendeu |
| **Categorias de produto** | Chatbots, agentes de código, buscadores, office, voice, CLI | Estudar **especialização** — como o mesmo padrão muda por contexto |
| **Fornecedores** | Anthropic, OpenAI, Google, Microsoft, Cursor, Perplexity, xAI… | Estudar **filosofias de design** comparadas |
| **Variantes** | raw/no-tools/thinking/api, personalidades GPT | Estudar **modularidade** — o que entra e sai por canal |

### 1.2 A grande tendência observada (2024→2026)

A evolução dos prompts conta uma história clara, que é a tese central do curso:

1. **De regras negativas para princípios com porquê.** "Never X" vira "Claude evita X porque Y". Modelos mais capazes obedecem melhor a princípios justificados do que a listas de proibições.
2. **Consolidação > acúmulo.** Fable 5 *removeu* 7 blocos do Opus 4.8 e consolidou (2 blocos de copyright → 1 princípio). Robustez veio de **simplificar**, não de empilhar regras.
3. **Comunicação e autonomia como seções de primeira classe.** Claude Code Fable 5 ganhou ~130 linhas só sobre "como comunicar" e "como agir sem perguntar" — o gargalo deixou de ser capacidade e passou a ser interação.
4. **Segurança em nível de padrão, não de mecânica.** Em vez de listar termos proibidos, descreve o *padrão* a detectar e o princípio a aplicar.
5. **Separação harness × comportamento.** `<system-reminder>` (injetado pela plataforma) vs instruções estáveis — arquitetura em camadas.

---

## 2. O Catálogo de Padrões (núcleo didático)

Tal como os *Design Patterns* da engenharia de software, cada padrão vira uma **ficha nomeada** (pattern card) com formato fixo:

```
NOME · Problema que resolve · Solução · Exemplo real (arquivo:trecho do repo)
Antipadrão correspondente · Quando NÃO usar · Visto em: [fornecedores]
```

### Os 12 padrões fundamentais

| # | Padrão | Ideia em 1 linha | Exemplo no repo |
|---|--------|------------------|-----------------|
| 1 | **Bloco de Identidade** | "You are X" ancora persona, modelo e data de corte | Todos |
| 2 | **Declaração de Capacidades** | Lista estruturada de ferramentas com escopo e limites | Microsoft, Cursor, Notion |
| 3 | **Regra com Porquê** | Instrução + justificativa → generaliza melhor que proibição seca | Anthropic (Fable 5) |
| 4 | **Contraste ALWAYS/NEVER** | Ênfase em caps para comportamentos críticos | Cursor, Copilot |
| 5 | **Compartimento XML** | Tags `<bloco>` flat para modularidade lógica | Anthropic, Google, Microsoft |
| 6 | **Regra por Exemplo** | Schema/exemplo inline elimina ambiguidade | Microsoft, Google |
| 7 | **Orçamento de Concisão** | Instrução explícita de brevidade/formato de saída | xAI, Perplexity, Claude Code |
| 8 | **Contrato de Ferramenta** | Quando chamar, em que ordem, como agrupar chamadas | Notion, Claude Code |
| 9 | **Preservação de Fonte** | Citações/textos externos intocados | Perplexity, Copilot |
| 10 | **Lembrete de Sistema** | Camada dinâmica injetada pelo harness, separada do comportamento | Anthropic |
| 11 | **Hierarquia de Prioridade** | Usuário > skill/plugin > default — quem manda quando há conflito | Claude Code, Copilot |
| 12 | **Princípio Consolidado** | Fundir blocos redundantes num princípio único (anti-inchaço) | Fable 5 (copyright) |

### Os antipadrões (tão importantes quanto)

- **Prompt-cebola**: empilhar regras a cada bug sem nunca remover (o diff 4.8→Fable 5 é o contraexemplo perfeito).
- **Proibição sem porquê**: "never X" que o modelo contorna porque não entende a intenção.
- **Regra-mecânica de segurança**: listar termos proibidos (ensina a contornar) em vez do padrão.
- **Formatação como muleta**: forçar listas/headers em tudo (as versões novas explicitamente revertem isso).
- **Tudo no prompt**: misturar contexto dinâmico (data, usuário) com comportamento estável.

---

## 3. A Trilha Educacional (5 módulos)

> Formato compatível com INEMA.CLUB (trilhas → módulos → tópicos), com vídeo + página + laboratório.

### Módulo 1 — Anatomia de um System Prompt *(fundamentos)*
- As 6 seções universais: identidade, capacidades, segurança, formato, ferramentas, contexto dinâmico.
- **Atividade**: dissecação guiada — pegar `Cursor/cursor.md` (322 linhas, o menor "completo") e colorir cada seção por função.
- **Entregável do aluno**: mapa anatômico de um prompt à escolha.

### Módulo 2 — O Catálogo de Padrões *(o coração do curso)*
- Os 12 padrões, um tópico por padrão, sempre com exemplo real do repo + antipadrão.
- **Atividade**: "caça ao padrão" — encontrar 3 ocorrências de cada padrão em fornecedores diferentes.
- **Entregável**: ficha de padrão escrita pelo próprio aluno (contribuível de volta ao material).

### Módulo 3 — Aprendendo com Diffs: a Evolução *(o diferencial deste acervo)*
- Estudo de caso central: **Opus 4.6 → 4.7 → 4.8 → Fable 5** (o repo já linka diffs no Diffchecker).
- Para cada mudança, a pergunta-guia: *"que problema do mundo real motivou isso?"*
  - Child safety: 4→7 regras, de termos para padrões.
  - Copyright: 2 blocos "CRITICAL" → 1 princípio.
  - Nova seção de comunicação/autonomia no Claude Code.
- Caso paralelo: GPT-5 → 5.5 e o sistema de personalidades.
- **Atividade**: ler um diff e escrever a "história" por trás de 3 mudanças.

### Módulo 4 — Filosofias e Especialização *(visão comparada)*
- Filosofias: Anthropic (princípios), OpenAI (regras curtas + persona), Google/Microsoft (estrutura + procedimento), xAI (concisão opinativa).
- Especialização: o que muda entre chatbot, agente de código, buscador e office assistant.
- **Atividade**: matriz comparativa — mesmo problema (ex.: "quando recusar"), 4 soluções de 4 fornecedores.

### Módulo 5 — Construindo o Seu: Robusto e Simples *(laboratório)*
- Método **prompt mínimo viável → evolução por diff**:
  1. Escrever o menor prompt que funciona (só identidade + 1 contrato).
  2. Testar, encontrar falha real.
  3. Corrigir com **um** padrão do catálogo (nunca "mais uma regra solta").
  4. A cada 3 adições, **uma rodada de consolidação** (imitando 4.8→Fable 5).
  5. Versionar em git — o histórico do aluno vira o seu próprio "repo de evolução".
- **Entregável final**: um system prompt versionado com changelog justificando cada mudança por padrão.

---

## 4. Cultura: rituais e práticas contínuas

A trilha ensina; a **cultura** sustenta. Práticas leves e recorrentes:

1. **Diff da Semana** — quando o repo recebe uma versão nova (ex.: Fable 5), publicar análise curta: o que entrou, o que saiu, qual padrão explica. O repositório já tem o insumo pronto (Recently Updated + links de diff).
2. **Clube de Dissecação** — sessão mensal: um prompt, leitura coletiva, mapear padrões ao vivo.
3. **Glossário vivo** — os 12 padrões + antipadrões como documento aberto a contribuições; cada termo com exemplo real linkado.
4. **Desafio de Consolidação** — pegar um prompt inchado e reduzi-lo mantendo o comportamento (mede-se por testes, não por opinião).
5. **Regra de ouro da cultura**: *toda regra adicionada a um prompt precisa de um porquê documentado e de um teste que falharia sem ela* — espelhando exatamente a direção que os fornecedores tomaram.

---

## 5. Artefatos a produzir

| Artefato | Descrição | Esforço |
|----------|-----------|---------|
| **Fichas de padrão** (12) | Pattern cards no formato fixo, com trechos reais | Base de tudo |
| **Páginas da trilha** | Formato INEMA.CLUB (skill `formato-curso`), 5 módulos | Médio |
| **Vídeos** | 1 por módulo via `videos-cursos-inema` (+ Shorts dos padrões) | Médio |
| **Diff anotado** | Versão comentada do diff Opus 4.8→Fable 5, mudança a mudança | Alto valor, baixo esforço |
| **Template de laboratório** | Repo-modelo do Módulo 5 (prompt mínimo + testes + changelog) | Pequeno |
| **Glossário** | Página única com os 12 padrões + 5 antipadrões | Pequeno |

## 6. Roadmap de implementação

- **Fase 1 (1ª semana)**: Glossário + 12 fichas de padrão + diff anotado 4.8→Fable 5. *(Só isso já é publicável e útil.)*
- **Fase 2**: Páginas dos Módulos 1–3 no formato INEMA.CLUB.
- **Fase 3**: Módulos 4–5 + template de laboratório + vídeos.
- **Fase 4**: Rituais — primeiro "Diff da Semana" e abertura do glossário a contribuições.

## 7. Princípio norteador (resumo de 1 parágrafo)

O acervo prova que os melhores system prompts de 2026 não são os mais longos — são os mais **consolidados, justificados e em camadas**. A educação deve espelhar isso: ensinar por padrões nomeados (vocabulário comum), por diffs (evolução real, não teoria) e por laboratório iterativo (adicionar pouco, consolidar sempre). Quem aprende assim constrói sistemas robustos *porque* são simples, não apesar disso.
