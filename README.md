# Portfólio — Francisco Bahia Pena

Portfólio profissional de Francisco Bahia Pena, consultor de processos e projetos.
Posicionamento: transformação digital, automação e IA aplicada, Lean Six Sigma Black Belt.
O texto público usa só fato conferido: resultado medido, sem cargo inflado.

## Stack
Site estático de página única (`index.html`): HTML + CSS inline + JS vanilla. Sem build.
- Fontes: Archivo (display), Inter (corpo), JetBrains Mono (números) via Google Fonts.
- i18n PT/EN via objeto `translations` + atributos `data-key`.
- Identidade dark, acento latão sobre tinta. Fundo do hero em `images/hero-bg.webp`.
- Botão de voz clonada (click-to-play) no hero: `assets/hero-vo.mp3`.

## Rodar local
```
python -m http.server 8000
# abrir http://localhost:8000
```

## Deploy
Vercel (estático). `vercel.json` define cache imutável pra assets e revalidação pro HTML.
