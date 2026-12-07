# Roteiro da apresentação: Time de agents (vibe coding)

O que falar em cada slide de `apresentacao-agent-team.html`. Navegação: setas do teclado, ou os botões Anterior e Próximo.

Grupo: Fabricio Varisco, Gustavo Potrich, Lucas Krug, Matheus Thiesen.

---

## 1. Capa — Vibe coding com um time de agents

Abrir apresentando o grupo e o tema.

> "Somos o Fabricio, o Gustavo, o Lucas e o Matheus. Nesta apresentação vamos mostrar como um time de agents do Claude Code organiza o vibe coding: um issue vira contrato, trabalho paralelo em worktrees, testes, review e um draft PR. Quem decide o merge continua sendo o humano."

Apontar o repo e a branch na tela: `lauren-tan-agentslop`, branch `claude-agent-team`.

## 2. Um agent sozinho vira um time com papéis

Contraste rápido: vibe coding solto versus time com papéis.

> "Sem guarda, um agent edita tudo no mesmo checkout, trata mock verde como pronto e às vezes abre PR sem evidência. Com o time deste repo, cada papel tem ownership de arquivo, a aprovação fica amarrada a um SHA, o repair para em dois ciclos e a entrega é só draft."

Percorrer a faixa da esquerda para a direita: Entrada → Build → Integração → Prova → Saída.

> "O ponto de partida não é o chat. É um contrato aprovado."

## 3. Quem faz o quê

Apontar os seis cartões, sem ler todos os detalhes.

> "São seis papéis em `.claude/agents/`. O Architect é a sessão principal: lê o issue, fecha o contrato, dispara os workers e coordena o repair. Backend, frontend e test implementam em worktree isolada. O reviewer só lê e devolve PASS ou CHANGES_REQUESTED. O release integra os commits e abre o draft PR — nunca mergeia."

Fechar com a nota de baixo:

> "Os três de build usam `isolation: worktree`. Reviewer e release não. Todos herdam o modelo com `model: inherit`."

## 4. Sem contrato aprovado, o time para

Mostrar o lado esquerdo (checklist) e o exemplo à direita.

> "Antes de qualquer worker subir, o Architect fecha o contrato com o humano: critérios de aceite, contrato de API ou dados, ownership por arquivo — um arquivo, um worker —, dependências e os checks obrigatórios. Enquanto estiver DRAFT, o time não parte. O contrato precisa estar commitado antes das worktrees."

Se perguntarem do arquivo: `docs/work-items/issue-N.md`, a partir do template do repo.

## 5. Worktrees evitam um agent pisar no outro

Explicar o isolamento e o comando de abertura.

> "Backend, frontend e test rodam em worktrees separadas, a partir do mesmo HEAD gravado. A config usa `worktree.baseRef: head` e ignora `.claude/worktrees/`. A branch de integração é `ai-team/issue-N`. Cada worker confere o starting SHA antes de editar; se não bater, reporta e para."

Ler o comando:

> "`claude --agent architect --model claude-opus-5-5 --effort medium`. Essa é a sessão que orquestra o restante."

## 6. Do batch ao draft PR

Seguir a faixa 1 a 6.

> "Contract, batch, integrate, verify, review, deliver. No batch, independentes sobem juntos e dependentes em sequência. No integrate, o release aplica os commits na ordem; conflito aborta e volta pro Architect, sem push. No repair, no máximo dois ciclos — cada falha vai pro papel dono do arquivo. Qualquer mudança de código reinicia verify e review."

Frase de fechamento do slide:

> "Done significa verificado no commit integrado. Mock sozinho ou a suite antiga verde não prova o requisito novo."

## 7. Handoff sem evidência não conta

Ler o bloco de handoff de cima para baixo, destacando SHA e checks.

> "O Architect só aceita handoff com role, worktree, branch, starting SHA, commits, arquivos alterados, checks com exit code e blockers. Sem isso, não integra."

Apontar a tabela da direita:

> "Frontend verde com mock ainda precisa do backend real. Unit verde ainda precisa do fluxo completo. Suite antiga verde ainda precisa cobrir o requisito novo. Se o teste não rodou, a verificação fica bloqueada. E nunca se enfraquece o teste para fazer o código passar."

## 8. Guardrails que mantêm o vibe sob controle

Tabela à esquerda, regras à direita.

> "Os limites operacionais: timeout de 30 minutos, 80 turns, budget estimado de 10 dólares, dois repair cycles, um workflow ativo por vez, e draft PR only. Nas regras de completion: requisito ambíguo para e pergunta; um writer por worktree; aprovação pertence a um commit; não entrega com check falhando; Agent Teams experimental fica desligado."

## 9. Nove prompts, uma esteira manual

Passar pelos cartões em blocos.

> "Os prompts 01 e 02 fazem preflight e montam o time. 03 e 04 fecham o assignment e o isolamento. 05 e 06 lançam o batch e integram. 07 e 08 verificam e entregam. O 09 empacota o runbook em `docs/agent-workflow.md`. Os scripts automatizam o que o curso descreve em prosa: preflight, record-sha, check-delivery, publish-draft-pr e install-into."

Mostrar o snippet:

> "Para levar o kit a outro repo: `scripts/install-into.sh`, depois `preflight.sh`, e abrir o Architect."

## 10. O mesmo fluxo, sem supervisão — até o draft

Fechar ligando o manual ao GitHub Actions.

> "O workflow `ai-team.yml` dispara por `workflow_dispatch` com o número do issue. A action do Claude Code segue o mesmo runbook. Se o contrato não existir, para. Os mesmos tetos: 30 minutos, 80 turns, 10 dólares."

Apontar o cartão laranja:

> "O que o vibe coding ganha: paralelismo com ownership, prova amarrada a SHA, review independente, repair limitado e humano no merge. O clone está em `~/Developer/lauren-tan-agentslop`, branch `claude-agent-team`."

Encerrar:

> "O time entrega o rascunho. Quem mergeia somos nós."
