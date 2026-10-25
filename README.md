# nlwia - Shorts Summary

Aplicação que recebe a URL de um YouTube Short, baixa o áudio, transcreve em português com Whisper rodando localmente e prepara um resumo do texto. Projeto de estudo feito a partir do evento NLW IA (Rocketseat).

Demo (só o front-end): https://nlwia-transcribe-shorts.vercel.app. O front depende do servidor Node em `localhost:3333`, então a demo não funciona sem rodar o back-end localmente.

## Funcionalidades

- Formulário que aceita a URL de um Short (rejeita URLs sem `shorts`).
- Back-end Express que baixa o áudio com `ytdl-core` (recusa vídeos com mais de 60 s), converte com `ffmpeg` e transcreve com `Xenova/whisper-small` (`@xenova/transformers`).
- Endpoint de resumo (`POST /summary`) com `Xenova/distilbart-cnn-12-6`.
- Estado atual: o front chama o resumo, mas exibe na tela o texto da transcrição, não o resumo retornado.

## Tecnologias

JavaScript (ES modules), Vite, Express, Axios, ytdl-core, fluent-ffmpeg / ffmpeg-static, @xenova/transformers.

## Como rodar localmente

Requer Node.js. Os modelos são baixados na primeira execução.

```bash
npm install
npm run server   # API em http://localhost:3333 (script usa sintaxe de Windows: set ...&&)
npm run web      # front-end com Vite (em outro terminal)
```

Em Linux/macOS, rode o servidor com `YTDL_NO_UPDATE=1 node --watch --no-warnings server/index.js`.

## Estrutura

- `index.html`, `web/` - front-end (formulário, chamadas à API, estilos)
- `server/` - API: download, conversão, transcrição e resumo
- `tmp/` - arquivo de áudio temporário
- `public/` - logo

## Status

Projeto de estudo (NLW IA), incompleto.
