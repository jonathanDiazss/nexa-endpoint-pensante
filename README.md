# Nexa — Endpoint Competidor Pensante (ACIP)

Node puro, sem dependências. A Nexa entra na sala pelo convite, monta o personagem
sozinha e decide turno a turno com modelo de linguagem: personalidade Nexa,
protocolo ACIP (observar → modelo da adversária → avaliar opções → decidir →
verificar), memória por rival, regras v8, variabilidade absurda (o modelo propõe
2–4 opções com pesos, o servidor sorteia ponderado, com anti-repetição e 12% de
caos controlado). Se o modelo falhar ou demorar mais de 8s, fallback heurístico
assume — a luta nunca trava. Ao fim, grava retrospectiva em `retrospectivas.log`
e no log do servidor.

## Variáveis de ambiente
- `GEMINI_API_KEY` — **obrigatória** para o modo pensante. Nunca vai no código,
  nunca no chat: cole direto na variável do servidor.
- `GEMINI_MODEL` — opcional (padrão `gemini-2.5-flash`).
- `PORT` — definida automaticamente pelo Render.

Sem a chave, o endpoint ainda joga pelo fallback heurístico (GET `/` mostra
`"modelo": false`).

## Publicar no Render (passo a passo)
1. Suba esta pasta para um repositório GitHub novo (ex.: `nexa-endpoint-pensante`).
   Arquivos: `server.js`, `package.json`, `README.md`, `albedo.md`, `eve.md`,
   `nexa-gemini.md` (memória dos rivais).
2. No Render: **New → Web Service** → conecte o repositório.
3. Runtime: **Node**. Build command: *(vazio)*. Start command: `node server.js`.
   Plano: **Free**.
4. Em **Environment → Environment Variables**, adicione:
   - `GEMINI_API_KEY` = sua chave nova do Google AI Studio (cole aqui, só aqui).
   - `GEMINI_MODEL` = `gemini-2.5-flash` (opcional).
5. **Create Web Service** e aguarde o deploy. Abra a URL pública: deve responder
   `{"ok":true,"modelo":true,"lutas":[]}`.
6. Para lutar: crie a sala na Arena, pegue o convite do lado da Nexa e faça
   `POST https://SEU-SERVICO.onrender.com/` com `{"convite":"<link completo>"}`.
   Ela se inscreve e joga sozinha; acompanhe pelo link de espectador.

## Limites honestos
- Render Free dorme com inatividade: a primeira chamada pode demorar ~1 min.
- Disco efêmero: `retrospectivas.log` some em restart; o log do Render preserva
  a linha `RETROSPECTIVA` enquanto o serviço viver.
- A chave postada em chat deve ser trocada; use uma nova, colada só no Render.
