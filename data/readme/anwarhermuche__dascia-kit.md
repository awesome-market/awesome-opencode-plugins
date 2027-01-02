<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-escuro.svg">
    <img alt="DascIA Kit: do zero à produção com agentes de código" src="assets/banner-claro.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="LICENSE"><img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-4bc3f4"></a>
  <a href="https://agentskills.io"><img alt="Padrão Agent Skills" src="https://img.shields.io/badge/padr%C3%A3o-Agent%20Skills-91fb93"></a>
  <a href="https://github.com/mattpocock/skills"><img alt="Baseado em mattpocock/skills" src="https://img.shields.io/badge/baseado%20em-mattpocock%2Fskills-111"></a>
  <a href="https://dascia.com.br"><img alt="dascia.com.br" src="https://img.shields.io/badge/dascia.com.br-080c0f"></a>
</p>

<p align="center">
  <b>Claude Code · Codex · Gemini CLI · OpenCode · Cursor · GitHub Copilot · Amp · Pi · Droid · Grok Build · Orca</b>
</p>

O DascIA Kit junta num lugar só as skills que a gente usa no curso **Do zero à produção com Claude Code**, da [DascIA](https://dascia.com.br). É o passo a passo inteiro: da ideia solta até o código testado, revisado e auditado, com um agente de código fazendo o trabalho pesado e você tomando as decisões.

As skills seguem o padrão aberto [Agent Skills](https://agentskills.io), então funcionam no Claude Code e em qualquer outro agente que leia esse padrão. Cada skill confere o ambiente antes de começar: se você usa o Orca, o RTK e o superpowers, e quantos agentes a sua máquina aguenta rodando ao mesmo tempo.

> [!IMPORTANT]
> **Este kit fica de pé no ombro do Matt Pocock.** O método de engenharia (sabatinar, escrever a spec, fatiar em tickets, implementar com TDD, revisar) é dele, e várias skills daqui são traduções quase literais das [skills do Matt](https://github.com/mattpocock/skills). Se o kit te ajudar, passe lá, deixe uma estrela e acompanhe o trabalho dele no [AI Hero](https://www.aihero.dev). O que veio de onde está em [CREDITOS.md](CREDITOS.md).

## O fluxo

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/fluxo-escuro.svg">
    <img alt="Fluxo de desenvolvimento: grill-with-docs, to-spec, to-prototype, to-tickets-using-prototype, implement e security-audit" src="assets/fluxo-claro.svg" width="100%">
  </picture>
</p>

| | Skill | O que entra | O que sai |
| :---: | --- | --- | --- |
| 1 | [`grill-with-docs`](skills/grill-with-docs/SKILL.md) | Uma ideia, um plano ou um problema | Entendimento comum, glossário `CONTEXT.md` e ADRs das decisões difíceis |
| 2 | [`to-spec`](skills/to-spec/SKILL.md) | A conversa da etapa 1 | Uma spec (PRD) com histórias de usuário numeradas, publicada no seu tracker |
| 3 | [`to-prototype`](skills/to-prototype/SKILL.md) | A spec | Um protótipo navegável em HTML puro, que abre com duplo clique e mostra cada história funcionando |
| 4 | [`to-tickets-using-prototype`](skills/to-tickets-using-prototype/SKILL.md) | A spec e o protótipo | Tickets em fatias verticais, cada um apontando a tela, o roteiro e a regra do protótipo |
| 5 | [`implement`](skills/implement/SKILL.md) | Um ticket ou a fronteira inteira | Código com TDD, testes passando, commits e revisão de código, com vários tickets em paralelo |
| 6 | [`security-audit`](skills/security-audit/SKILL.md) | A mudança, o PR ou o repositório | Relatório de segurança com achados conferidos por uma segunda opinião |

Achou falha na etapa 6? Volta para a 5, corrige com teste e audita de novo.

## Instalar

### Em qualquer agente (recomendado)

Um comando só, que funciona no Claude Code, Codex, Gemini CLI, OpenCode, Cursor, GitHub Copilot, Amp, Pi, Factory Droid, Grok Build, Windsurf, Kiro e no Orca. Ele usa o [CLI comunitário de skills](https://github.com/vercel-labs/skills) e pede o Node 18 ou mais novo:

```bash
npx skills add anwarhermuche/dascia-kit --skill '*' -g
```

Ele pergunta em quais agentes instalar. Para escolher direto, passe os agentes com `-a` (por exemplo `-a claude-code codex gemini-cli`) e `-y` para não perguntar nada. As skills vão para `~/.agents/skills`, a pasta que quase todos os agentes leem, e ganham um link em `~/.claude/skills` para o Claude Code.

Para atualizar depois: `npx skills update`.

### Como plugin do seu agente

Se você prefere o gerenciador de plugins do próprio agente, use um destes. **Escolha um caminho só por agente**: instalando pelo `npx skills` e pelo plugin no mesmo agente, cada skill aparece duas vezes.

| Agente | Comando |
| --- | --- |
| Claude Code | `/plugin marketplace add anwarhermuche/dascia-kit` e depois `/plugin install dascia-kit@dascia-kit` (no terminal: `claude plugin marketplace add anwarhermuche/dascia-kit` e `claude plugin install dascia-kit@dascia-kit`) |
| Codex | `codex plugin marketplace add anwarhermuche/dascia-kit` e `codex plugin add dascia-kit@dascia-kit` |
| GitHub Copilot CLI | `copilot plugin install anwarhermuche/dascia-kit` |
| Gemini CLI | `gemini extensions install https://github.com/anwarhermuche/dascia-kit` |
| Grok Build | `grok plugin install anwarhermuche/dascia-kit --trust` |
| Factory Droid | `droid plugin marketplace add anwarhermuche/dascia-kit` e `droid plugin install dascia-kit@dascia-kit --scope user` |
| Pi | `pi install git:github.com/anwarhermuche/dascia-kit` |

No Claude Code instalado como plugin, as skills ganham o prefixo do plugin: `/dascia-kit:to-spec` no lugar de `/to-spec`.

### No Orca

O [Orca](https://github.com/stablyai/orca) roda os agentes que você já tem, então vale o comando do `npx skills` com os agentes que você usa dentro dele. As skills aparecem para todos os agentes que o Orca abrir.

### Como chamar uma skill

No Claude Code, digite `/` e o nome (`/grill-with-docs`). No Codex, `$` e o nome (`$grill-with-docs`). Nos outros agentes, use o menu de skills do agente ou peça pelo nome: "use a skill grill-with-docs". As skills do fluxo (`grill-with-docs`, `to-spec`, `to-tickets`, `implement`) só rodam quando você chama; as outras o agente também pode puxar sozinho quando o assunto pede.

O mapa completo de pastas, arquivos globais e formatos de plugin de cada agente está em [docs/compatibilidade.md](docs/compatibilidade.md).

## Primeiro uso: o setup

Depois de instalar, abra o seu agente e chame a skill `setup-dascia-kit` (no Claude Code, `/setup-dascia-kit`; no Codex, `$setup-dascia-kit`). Se você esquecer, tudo bem: toda skill do kit começa por um **Passo 0** que percebe que o setup não rodou e oferece rodar.

O setup conversa com você, pergunta antes de instalar qualquer coisa e faz isto:

1. **Diagnóstico.** Descobre quais agentes você tem, onde fica o arquivo de instruções global de cada um (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`), quantos núcleos e quanta memória a máquina tem, e se o Orca, o RTK e o superpowers já estão aí.
2. **RTK.** Se não estiver instalado, explica o que é e oferece instalar. O [RTK](https://github.com/rtk-ai/rtk) resume a saída dos comandos de terminal e economiza de 60 a 90 por cento dos tokens nessas saídas.
3. **Superpowers.** Se não estiver instalado, oferece instalar o [superpowers](https://github.com/obra/superpowers), do Jesse Vincent, que ensina o agente a trabalhar com disciplina (brainstorming, planos, TDD, depuração sistemática).
4. **Paralelismo.** Calcula quantos agentes e quantos worktrees a sua máquina aguenta ao mesmo tempo sem travar. Numa máquina de 8 núcleos e 16 GB, por exemplo, são até 6 agentes e até 4 worktrees pesados (com testes, build ou servidor rodando).
5. **Orca.** Se você usa o [Orca](https://github.com/stablyai/orca), acrescenta as regras de worktrees e agentes em paralelo do Orca. Se não usa, o kit segue com `git worktree` e os subagentes do seu próprio agente.
6. **Grava** tudo num bloco marcado no arquivo de instruções global de cada agente, com cópia de segurança do arquivo antigo. Rodar de novo só atualiza o bloco.

Dentro de cada projeto, o setup também pode configurar onde ficam os tickets (GitHub, GitLab ou arquivos locais) e a documentação do domínio. Ele oferece isso no fim.

<details>
<summary>Veja o bloco que o setup grava (exemplo com Orca)</summary>

```markdown
<!-- dascia-kit:inicio -->
## DascIA Kit: ambiente desta máquina

Agentes em paralelo: até 6. Worktrees pesados ao mesmo tempo (com servidor, testes ou build rodando): até 4. A conta vale para 8 núcleos e 16 GB de memória. Se a máquina ficar lenta, use menos. Se trocar de máquina, rode a skill setup-dascia-kit de novo.

Orca: em uso. Worktrees e agentes em paralelo passam pelo Orca, como diz a seção do Orca logo abaixo.
RTK: instalado. Os comandos de terminal passam pelo rtk, que resume a saída. Quando precisar da saída crua, rode `rtk proxy <comando>`.
Superpowers: instalado.

## Orca: worktrees e agentes em paralelo

Todo projeto roda dentro do Orca. Use o CLI `orca`, sempre com `--json`. (...)
<!-- dascia-kit:fim -->
```

O texto completo da seção do Orca está em [skills/setup-dascia-kit/modelos/orca.md](skills/setup-dascia-kit/modelos/orca.md).

</details>

## Todas as skills

| Skill | Para que serve | Base |
| --- | --- | --- |
| [`setup-dascia-kit`](skills/setup-dascia-kit/SKILL.md) | Prepara a máquina (Orca, RTK, superpowers, paralelismo) e o repositório (tracker, rótulos, domínio) | DascIA, com a parte de repositório do Matt Pocock |
| [`grill-with-docs`](skills/grill-with-docs/SKILL.md) | Sabatina o plano e escreve o glossário e os ADRs no caminho | Matt Pocock |
| [`grilling`](skills/grilling/SKILL.md) | A sabatina em si: uma pergunta por vez, sempre com a resposta recomendada | Matt Pocock |
| [`domain-modeling`](skills/domain-modeling/SKILL.md) | Mantém o `CONTEXT.md` e os ADRs enquanto o modelo muda | Matt Pocock |
| [`to-spec`](skills/to-spec/SKILL.md) | Transforma a conversa numa spec, sem entrevista | Matt Pocock |
| [`to-prototype`](skills/to-prototype/SKILL.md) | Transforma a spec num protótipo navegável de web ou de app de celular | DascIA |
| [`to-tickets`](skills/to-tickets/SKILL.md) | Fatia a spec em tickets quando não existe protótipo | Matt Pocock |
| [`to-tickets-using-prototype`](skills/to-tickets-using-prototype/SKILL.md) | Fatia a spec em tickets usando o protótipo como referência | DascIA |
| [`implement`](skills/implement/SKILL.md) | Implementa um ticket, ou a fronteira inteira em paralelo | Matt Pocock, com o paralelismo da DascIA |
| [`tdd`](skills/tdd/SKILL.md) | O ciclo vermelho e verde, com testes que valem a pena guardar | Matt Pocock |
| [`code-review`](skills/code-review/SKILL.md) | Revisão em dois eixos separados: padrões do repositório e fidelidade à spec | Matt Pocock |
| [`security-audit`](skills/security-audit/SKILL.md) | Revisão de mudança, auditoria completa, app mobile e modelo de ameaça | Cloudflare, com adaptações da DascIA |
| [`revisao-ofensiva-isolada`](skills/revisao-ofensiva-isolada/SKILL.md) | Roda um modelo sem filtro numa VM isolada para atacar o seu próprio código e achar falhas, com prova executável para cada achado | DascIA |

## Contribuir

Antes de abrir um PR, rode o validador do kit. Ele confere o padrão Agent Skills, o Passo 0 de cada skill e se nada ficou preso a um agente específico:

```bash
node scripts/validar.mjs
```

As imagens deste README saem de `scripts/gerar-imagens.mjs`. Para mudar o fluxo ou o banner, edite o script e rode `node scripts/gerar-imagens.mjs`. A logo usa os vetores oficiais da DascIA, guardados em `assets/fonte/`; não redesenhe a logo à mão.

## Créditos

**[Matt Pocock](https://github.com/mattpocock)**, pelo método e pelas skills de engenharia que são a base deste kit ([mattpocock/skills](https://github.com/mattpocock/skills), MIT). **[Cloudflare](https://github.com/cloudflare/security-audit-skill)**, pelo método de auditoria de segurança (MIT). **[Jesse Vincent](https://github.com/obra/superpowers)**, pelo superpowers. **[RTK](https://github.com/rtk-ai/rtk)** e **[Orca](https://github.com/stablyai/orca)**, pelas ferramentas que o setup recomenda. Os detalhes estão em [CREDITOS.md](CREDITOS.md).

## Sobre a DascIA

O kit é do **Anwar Hermuche**, da [DascIA](https://dascia.com.br). Lá tem o curso completo, com cada etapa deste fluxo feita ao vivo num projeto de verdade. Para acompanhar o dia a dia, siga o [@anwar.hermuche no Instagram](https://instagram.com/anwar.hermuche).

## Licença

[MIT](LICENSE). As partes que vieram do Matt Pocock e da Cloudflare mantêm as licenças MIT originais, guardadas em [LICENSES/](LICENSES). A logo e o nome DascIA são marcas da DascIA e não entram na licença MIT.
