# tonypinheiro.com

Site oficial do Tony Pinheiro: uma página em formato de story que leva quem chega para o canal do WhatsApp, para as redes e para os produtos indicados.

## Como editar (sem mexer em código)

1. Entre em **app.pagescms.org** com a conta do GitHub e abra este repositório.
2. **Stories**: adicione, apague, esconda ou arraste para mudar a ordem. Há quatro tipos:
   - **Texto em destaque**: fundo azul com botão. Sem link, o botão leva ao canal do WhatsApp.
   - **Foto com texto**: foto de fundo, título, texto e um botão opcional.
   - **Lives e agenda**: mostra os dias e o horário das lives e os botões da Twitch, Kick e TikTok.
   - **Produto (link de afiliado)**: cole o link, suba a foto e escreva o nome. O site reconhece a loja (Amazon, Shopee, Mercado Livre, Magalu, AliExpress), escreve o botão e coloca o aviso de publicidade sozinho.
3. **Configurações**: nome, frase e foto da capa, links das redes, e-mail de parcerias, agenda das lives e contador de visitas.
4. Clique em **Salvar**. O GitHub Pages atualiza o site em 1 ou 2 minutos.

A capa e a tela final com todos os links são montadas automaticamente a partir das Configurações.

## Links curtos

- `tonypinheiro.com/whatsapp`, `/instagram`, `/tiktok`, `/twitch`, `/kick` abrem as redes.
- `tonypinheiro.com/p/apelido` abre o link de afiliado de um produto (o apelido é definido no editor). Se o link da loja mudar, basta atualizar no editor: o link curto continua o mesmo.
- Cada story também tem endereço próprio: `/#whatsapp`, `/#lives`, `/#links`, `/#p-apelido`.

## Página de aulas

`tonypinheiro.com/aulas` é uma página separada, sem ligação com os stories. Os textos e o número do WhatsApp ficam em `_data/servicos.yml` e o visual em `_layouts/servico.html`.

## Como está organizado

```
_data/config.yml      configurações (o editor altera este arquivo)
_data/stories.yml     lista de stories (o editor altera este arquivo)
.pages.yml            formulários do editor Pages CMS
index.html            a página: monta os stories a partir de _data
404.html              página de "não encontrado" e links curtos /p/apelido
_layouts/redirect.html  modelo dos links curtos das redes
assets/img/           fotos (as que você sobe pelo editor vão para cá)
assets/brand/         símbolo "T", ícones e imagem de compartilhamento
assets/fonts/         fontes TikTok Sans e Roboto
CNAME                 liga o GitHub Pages ao domínio tonypinheiro.com (não apague)
```

## Créditos

A versão anterior deste site usava o template [google-web-stories-template](https://github.com/killshot13/google-web-stories-template), de @killshot13 (licença Apache 2.0). Esta versão foi reescrita do zero e não usa código do template.

Ícones das marcas: [Simple Icons](https://simpleicons.org) (CC0). Fontes: TikTok Sans e Roboto (SIL Open Font License, ver `assets/fonts/OFL.txt`).

Código, fotos e identidade visual © 2026 Tony Pinheiro. Todos os direitos reservados.
