# MF Soluções Digitais — Landing page

Site estático (HTML + CSS + JS puro). Não precisa de build nem de dependências.

## Estrutura

```
index.html        página completa (estilos e scripts embutidos)
vercel.json       configuração da Vercel (headers e cleanUrls)
robots.txt        liberação para buscadores
assets/           logo, favicon e imagem de compartilhamento
```

## Deploy na Vercel (via GitHub)

1. Crie um repositório no GitHub e envie esta pasta:
   ```bash
   git init
   git add .
   git commit -m "Landing page MF Soluções Digitais"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/mf-solucoes-digitais.git
   git push -u origin main
   ```
2. Acesse vercel.com, clique em **Add New → Project** e importe o repositório.
3. Em **Framework Preset** deixe **Other**. Deixe **Build Command** e **Output Directory** vazios. Clique em **Deploy**.

A cada `git push` na branch `main`, a Vercel publica a atualização automaticamente.

## Depois do deploy

- **Domínio próprio:** Project → Settings → Domains.
- **Pré-visualização no WhatsApp e redes:** em `index.html`, troque `https://SEU-DOMINIO.vercel.app` na tag `og:image` pelo endereço real do site.
- **Número do WhatsApp:** está na constante `WA` do script e nos links `https://wa.me/5562996464210` do `index.html`. Troque nos dois lugares se mudar.
