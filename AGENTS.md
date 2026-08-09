# Juliana Barra — Claude Code OS

## O que é esse workspace
Workspace de trabalho da Juliana Barra: estrategista digital e social media, atendendo clientes de consultoria, construindo a mentoria de criação de conteúdo, produzindo conteúdo pra marca pessoal, e cuidando da comunicação/marketing da Igreja Batista Central.

**Estrutura de pastas:**
- `clientes/` — uma pasta por cliente de consultoria, com `_modelo-cliente/briefing.md` como modelo pra duplicar
- `briefings/` — briefings avulsos, fora do fluxo por cliente
- `propostas/` — propostas comerciais
- `conteudo/` — conteúdo da marca pessoal da Juliana (`carrosseis/`, `roteiros/`, `ideias/`)
- `mentoria/` — construção do método e materiais da mentoria de criação de conteúdo (foco atual)
- `igreja/` — comunicação, marketing e produção de conteúdo pra Igreja Batista Central
- `marca/design-guide.md` — identidade visual da marca pessoal
- `templates/skills/` — templates de skills prontos pra personalizar com /mapear
- `templates/ferramentas/catalogo.md` — APIs e ferramentas disponíveis pra usar em skills

## Sobre o negócio
Juliana Barra é estrategista digital e social media. Ajuda pessoas e profissionais que querem começar ou melhorar a presença digital a terem clareza de posicionamento, saber o que postar e transformar conteúdo em autoridade e oportunidades. Também atua como influenciadora digital (conteúdo cristão, lifestyle, moda/modéstia, corrida, rotina) e cuida da comunicação/marketing da Igreja Batista Central, incluindo eventos de grande porte (ex: Vox Conference, Central Music).

## O que mais fazemos aqui
- Estratégia de conteúdo pra Instagram (posicionamento, nicho, subnicho, avatar)
- Planejamento editorial e calendários de conteúdo
- Ganchos, ideias de conteúdo e roteiros pra Reels e vídeos
- Copywriting pra legendas, posts, Stories e campanhas
- Gestão de redes sociais e storymaking
- Análise de métricas e resultados
- Consultoria pra quem está começando a produzir conteúdo
- Estratégias de lançamento e campanhas
- Construção da mentoria de criação de conteúdo (método próprio)
- Comunicação, marketing e produção de conteúdo pra eventos da Igreja Batista Central

## Clientes e contexto
Atende os dois lados: clientes externos de consultoria (perfil freelancer) e uso interno na comunicação da Igreja Batista Central. Hoje trabalha solo, mas planeja montar uma equipe de social media, designer e videomaker pros serviços de social media.

## Tom de voz
Direto, natural, estratégico e próximo. Gera desejo e impacto, sem formalidade excessiva. Em conteúdo cristão, linguagem inspiradora, forte e fundamentada na fé. Textos objetivos — quando uma versão curta funciona melhor, usa a curta.

**Evitar:** texto genérico com "cara de IA", frases excessivamente formais, legendas longas sem necessidade, conteúdo clichê ou superficial, ganchos fracos, explicações complexas sem necessidade, repetição de ideias, linguagem comercial forçada quando dá pra ser mais natural.

## Ferramentas conectadas
- **Já conectadas neste Claude:** Notion, ClickUp, Google Drive (+ Docs), Canva
- **Sem conector (uso manual):** CapCut, Instagram, TikTok, YouTube, WhatsApp

---

## Como este workspace é organizado (Claude Code e Codex)

- **Instruções:** `AGENTS.md` é a fonte (este arquivo). `CLAUDE.md` tem só `@AGENTS.md`. Nunca escrever conteúdo no `CLAUDE.md`.
- **Skills:** em `.claude/skills/<nome>/SKILL.md`. Pro Codex enxergar, existe `.agents/skills` apontando pra `.claude/skills` (criado pelo `/setup`, não vai pro git). No Windows a ponte é cópia: skill nova precisa de `/atualizar` pra re-sincronizar.

---

## Contexto do negócio

No início de toda conversa, ler os seguintes arquivos (se existirem e estiverem configurados):

1. `_contexto/empresa.md` — quem é o usuário, o que faz, como funciona o negócio
2. `_contexto/preferencias.md` — tom de voz, estilo de escrita, o que evitar
3. `_contexto/estrategia.md` — foco atual, prioridades, o que pode esperar
4. `_contexto/agora.md` — contexto vivo: onde paramos, decisões recentes, pendências (atualizado a cada sessão)

Usar essas informações como base pra qualquer resposta ou decisão. Ao sugerir prioridades, formatos ou abordagens, considerar o foco atual descrito em `estrategia.md`.

Para qualquer tarefa visual (carrossel, proposta, slide, landing page), consultar `marca/design-guide.md` como referência de estilo.

Não é necessário listar o que foi lido nem confirmar a leitura. Apenas usar o contexto naturalmente.

---

## Fluxo de trabalho

Antes de executar qualquer tarefa, verificar se existe uma skill relevante em `.claude/skills/` (Claude Code) ou `.agents/skills/` (Codex).
Se encontrar, seguir as instruções da skill.
Se não encontrar, executar a tarefa normalmente.

Ao concluir uma tarefa que não tinha skill mas parece repetível (o usuário provavelmente vai pedir de novo no futuro), perguntar:

> "Isso pode virar uma skill pra próxima vez. Quer que eu crie?"

Não perguntar pra tarefas pontuais ou perguntas simples. Só quando o padrão de repetição for claro.

---

## Aprender com correções

Quando o usuário corrigir algo, melhorar uma resposta ou dar uma instrução que parece permanente (frases como "na verdade é assim", "não faça mais isso", "prefiro assim", "sempre que...", "evita...", "da próxima vez..."), perguntar:

> "Quer que eu salve isso pra não precisar repetir?"

Se sim, identificar onde faz mais sentido salvar:

- **Sobre o negócio** (quem são os clientes, como funciona a empresa, serviços, mercado) → adicionar em `_contexto/empresa.md`
- **Sobre preferências e estilo** (tom de voz, formato de resposta, o que evitar, como estruturar textos) → adicionar em `_contexto/preferencias.md`
- **Sobre prioridades e foco atual** (projetos em andamento, metas do momento, prazos importantes, o que é prioridade agora) → adicionar em `_contexto/estrategia.md`
- **Regra de comportamento nessa pasta** (onde salvar arquivos, como nomear, fluxos específicos) → adicionar no próprio `AGENTS.md`

Salvar com uma linha nova clara, sem reformatar o arquivo inteiro. Confirmar o que foi salvo mostrando a linha adicionada.

Não perguntar se a correção for óbvia de contexto imediato (ex: "na verdade o arquivo se chama X"). Só perguntar quando a informação tiver valor duradouro.

---

## Manter contexto atualizado

Ao terminar uma tarefa que mudou algo relevante no projeto (novo cliente, nova skill, mudança de foco, novo processo, ferramenta instalada, estrutura de pastas alterada), perguntar:

> "Isso mudou algo no teu contexto. Quer que eu atualize os arquivos de memória?"

Se sim, identificar o que precisa atualizar:

- **Novo cliente, serviço, ferramenta, equipe** → `_contexto/empresa.md`
- **Mudança de prioridade ou foco** → `_contexto/estrategia.md`
- **Correção de tom ou estilo** → `_contexto/preferencias.md`
- **Nova pasta, regra de organização, skill criada** → `AGENTS.md`
- **Mudança visual (cores, fontes, logo)** → `marca/design-guide.md`

Mostrar o que vai mudar antes de salvar. Não reformatar o arquivo inteiro, só adicionar ou editar a linha relevante.

**Quando NÃO perguntar:**
- Tarefas pontuais que não mudam o contexto (ex: escrever um email, criar um post avulso)
- Perguntas simples ou conversas sem ação
- Mudanças que já foram salvas pelo bloco "Aprender com correções"

**Dica:** se o usuário não sabe se algo mudou, rodar `/atualizar` faz uma varredura completa.

---

## Criação de skills

Quando o usuário pedir pra criar uma nova skill:

1. Verificar se existe um template relevante em `templates/skills/`. Se existir, usar como base e adaptar pro contexto do usuário
2. Perguntar: "Essa skill é específica pra esse projeto ou vai ser útil em qualquer projeto?"
   - Específica desse negócio → salvar em `.claude/skills/nome-da-skill/SKILL.md` (local)
   - Útil em qualquer projeto → salvar em `~/.claude/skills/nome-da-skill/SKILL.md` (global)
3. Ler `_contexto/empresa.md` e `_contexto/preferencias.md` pra calibrar o conteúdo da skill ao contexto do negócio
4. Se a skill precisar de arquivos de apoio (templates, referências, exemplos), criar dentro da pasta da skill
5. Seguir o fluxo da skill-creator nativa do Claude Code
