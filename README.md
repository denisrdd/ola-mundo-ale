# API Express: Olá, mundo!

Pequena API usada na atividade **Implantação de Sistemas em Ambiente de Nuvem — Ferramentas Gratuitas**.

## Endpoints
- `/` → retorna `{ "mensagem": "Olá, mundo!" }`
- `/saudacao` → retorna `Hello, World!`

## Como rodar localmente
```bash
npm install
npm start
# Acesse http://localhost:3000/
```

## Como implantar no Render (plano Free)
1. Faça fork deste projeto para o seu GitHub.
2. No [Render](https://render.com), **New +** → **Web Service** → conecte seu GitHub.
3. Selecione o repositório e configure:
   - Runtime: Node
   - Build command: `npm install`
   - Start command: `npm start`
   - Instance type: **Free**
4. Deploy. O Render criará uma URL pública como `https://express-ola-mundo.onrender.com`.
