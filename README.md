# tonypinheiro.com

Site oficial do Tony Pinheiro: uma página em formato de story que leva quem chega para o canal do WhatsApp e para as redes (Instagram, TikTok, Twitch e Kick).

## Como está organizado

```
index.html            a página inteira (HTML, CSS e JavaScript no mesmo arquivo)
404.html              página de "não encontrado"
whatsapp/ instagram/  links curtos: tonypinheiro.com/whatsapp abre o canal direto
tiktok/ twitch/ kick/ (o mesmo vale para as outras redes)
assets/img/           fotos dos stories (.webp)
assets/brand/         logo, padrão de azulejo, ícones e a imagem de compartilhamento (og.jpg)
assets/fonts/         fontes Anybody e Figtree, hospedadas no próprio site
CNAME                 liga o GitHub Pages ao domínio tonypinheiro.com (não apague)
```

## Como editar

- **Textos e links:** tudo fica no `index.html`. Cada story é uma `<section class="cena">`, na ordem em que aparece.
- **Tempo de cada story:** o atributo `data-dur` da seção, em segundos.
- **Trocar uma foto:** substitua o arquivo em `assets/img/` mantendo o nome (formato vertical, de preferência 900 × 1600).
- **Trocar um link de rede:** altere no `index.html` e também no `index.html` da pasta do link curto correspondente (por exemplo, `twitch/index.html`).
- **Endereços diretos de cada story:** `tonypinheiro.com/#whatsapp`, `/#lives`, `/#sobre`, `/#links`.

## Créditos

A versão anterior deste site usava o template [google-web-stories-template](https://github.com/killshot13/google-web-stories-template), de @killshot13 (licença Apache 2.0). Esta versão foi reescrita do zero e não usa código do template.

Ícones das marcas: [Simple Icons](https://simpleicons.org) (CC0). Fontes: Anybody e Figtree (SIL Open Font License).

Código, fotos e identidade visual © 2026 Tony Pinheiro. Todos os direitos reservados.
