# Cocar Sagrado

Reescrita do site [cocarsagrado.com.br](https://cocarsagrado.com.br), de leituras e atendimentos espirituais com a Camila e o Matheus.

- Este projeto é só o front. Os dados (leituras, agenda, pedido, cupom, pagamento) vêm da API do Curumirim (`/home/matheus/Documentos/pessoal/curumirim`); aqui não há banco nem back-end.
- O site que está no ar hoje é o de Laravel, em outro repositório.
- A maior parte do público chega pelo celular, e SEO importa.
- Decisão de negócio é do Matheus: dúvida de regra vira pergunta curta pra ele.

Stack: Astro 7 + React 19 só nas partes interativas (ilhas) + TypeScript no modo estrito + CSS + GSAP com ScrollTrigger.

## Comandos

```bash
npm install          # Node 22.23.4 ou mais novo
npm run dev          # dev: http://localhost:4321
npm run build        # gera o site em ./dist/
npm run preview      # abre o build localmente
```

O projeto ainda não tem testes automatizados nem CI.

## Regras que não se negociam

- **Dinheiro nasce no Curumirim**: preço, desconto e total vêm da API. O site só mostra o que ela devolve, nunca calcula.

## Convenções

- Commits e interface em português (pt-BR).
- Páginas em `src/pages/`. React só onde há interação; o resto é Astro.
- CSS e JS com nome próprio da tela, sem classe ou seletor genérico que alcance outra tela.
- Segredos só no `.env`. Nunca pedir segredo colado na conversa.

## Como se trabalha aqui

- Quem conversa com o Matheus é a sessão `host` (skill `host`): entende o pedido, delega o código ao agente `thread`, revisa o que volta e commita.
- O `thread` (`.claude/agents/thread.md`) só escreve código, numa worktree com branch própria, e devolve sem commit.
- Fim de um trabalho: build verde → revisão do `host` → commit pequeno em português na `master`. Push só com a ordem do Matheus.
- Tela se confere uma vez, só quando a aparência mudou: o `thread` tira os prints no navegador sem janela, em 1366 e no celular, e o `host` olha os prints. O Matheus confere o trabalho pronto, no fim.
- Todo `CLAUDE.md` abaixo deste guarda só armadilha, uma linha cada, pra o trabalho não cair de novo no mesmo lugar. Como a coisa funciona, o código mostra: não se descreve.
- As armadilhas do projeto estão em `.claude/CLAUDE.md`.
