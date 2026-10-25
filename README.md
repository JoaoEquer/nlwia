# nlwia - Shorts Summary

Recebe a URL de um YouTube Short, transcreve o áudio em português com IA rodando localmente e prepara um resumo.

![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/-Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/-Express-000000?logo=express&logoColor=white)
![Vite](https://img.shields.io/badge/-Vite-646CFF?logo=vite&logoColor=white)
![Axios](https://img.shields.io/badge/-Axios-5A29E4?logo=axios&logoColor=white)
![FFmpeg](https://img.shields.io/badge/-FFmpeg-007808?logo=ffmpeg&logoColor=white)
![Hugging Face](https://img.shields.io/badge/-Transformers.js-FFD21E?logo=huggingface&logoColor=black)

## Sobre

Projeto de estudo feito a partir do evento NLW IA (Rocketseat). O front-end depende da API Node em `localhost:3333`, então só funciona rodando o back-end localmente. Está incompleto.

## Funcionalidades

- Formulário que aceita a URL de um Short (rejeita URLs sem `shorts`).
- API Express que baixa o áudio (`ytdl-core`, recusa vídeos com mais de 60 s) e converte com ffmpeg.
- Transcrição em português com `Xenova/whisper-small`.
- Endpoint `POST /summary` com `Xenova/distilbart-cnn-12-6`.
- Limitação atual: o front chama o resumo, mas exibe na tela a transcrição, não o resumo retornado.

## Stack

| Tecnologia | Para que serve aqui |
|---|---|
| JavaScript (ES modules) | Front-end e back-end |
| Node.js + Express | API em `localhost:3333` |
| Vite | Servidor de desenvolvimento do front-end |
| Axios | Chamadas do front à API |
| ytdl-core | Download do áudio do YouTube |
| fluent-ffmpeg / ffmpeg-static | Conversão do áudio |
| @xenova/transformers | Whisper (transcrição) e DistilBART (resumo) locais |

## Como rodar

Requer Node.js. Os modelos são baixados na primeira execução. Sem variáveis de ambiente.

```bash
npm install
npm run server   # API em http://localhost:3333 (script usa sintaxe de Windows: set ...&&)
npm run web      # front-end com Vite, em outro terminal
```

Em Linux/macOS: `YTDL_NO_UPDATE=1 node --watch --no-warnings server/index.js`.

## Estrutura

```
index.html, web/   front-end (formulário, chamadas à API, estilos)
server/            API: download, conversão, transcrição e resumo
public/            logo
tmp/               áudio temporário
```

## Status

Projeto de estudo, incompleto.
