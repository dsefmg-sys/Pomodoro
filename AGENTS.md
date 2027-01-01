# AGENTS.md — Pomodoro

Fonte única de instruções para IA neste repo.

## O produto

- App Pomodoro standalone em HTML puro (PWA instalável, offline via `sw.js`):
  foco/pausa curta/pausa longa configuráveis, ciclos, alarme WebAudio e
  notificação. Sem build, sem framework, sem dependência.
- Arquivos: `index.html` (tela + lógica inline), `manifest.json` (PWA),
  `sw.js` (cache offline), `README.md`.
- O nome certo é `manifest.json` — `index.html` e `sw.js` já apontam para ele.
  Não recrie `mainfest.json` (grafia errada antiga, PWA não instalava).

## Como rodar e testar

- Rodar: servir a pasta num servidor estático qualquer (ex.: `npx serve .`)
  e abrir no navegador; PWA/Service Worker exigem http(s), não `file://`.
- Testar: não há suíte automatizada. Validação manual mínima: timer inicia/
  pausa/reseta, troca de modo, configurações salvam, e o manifest carrega
  sem erro no console (aba Application do DevTools).

## Regras da casa

- Escopo explícito antes de editar; branch + PR sempre, nunca direto na `main`.
- Deploy/publicação só com OK do dono.
- Zero emoji em botão de interface.
- Nunca commitar segredo, token, chave nem e-mail pessoal.
- Orçamento de GitHub Actions: US$ 0. Não crie workflow que gere custo.
- pt-BR direto; commits em conventional commits pt-BR:
  `feat/fix/chore/docs/refactor/test(escopo): descrição`.
- PR preenchido com o template (o que mudou / por quê / como testei / risco).
