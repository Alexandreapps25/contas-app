# Contas do Mês — App

## Arquivos
- index.html — o app
- manifest.json — configuração do PWA
- sw.js — funcionamento offline
- icon-192.png / icon-512.png — ícones

## Passo 1: Publicar no GitHub Pages

1. Crie um repositório novo (ex: "contas-app") na sua conta `Alexandreapps25`
2. Suba estes 5 arquivos na raiz do repositório
3. Vá em Settings → Pages → Source: branch "main", pasta "/ (root)"
4. Aguarde 1-2 minutos. URL será algo como:
   https://alexandreapps25.github.io/contas-app/

## Passo 2: Gerar o APK

1. Acesse https://www.pwabuilder.com
2. Cole a URL do GitHub Pages (do passo 1)
3. Clique em "Start"
4. Vá na aba "Android" → "Generate Package"
5. Baixe o APK gerado

## Passo 3: Instalar no celular

- Transfira o APK para o celular
- Ative "Instalar de fontes desconhecidas" se pedir
- Toque no APK para instalar

## Observação
Os dados ficam salvos no celular (localStorage). Se desinstalar o app, os dados são perdidos. Sem login, sem nuvem — tudo local.
