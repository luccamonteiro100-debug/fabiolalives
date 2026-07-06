# Landing — Lives da Fabíola Lacerda

Página de captação para as lives gratuitas (terças e quintas, 8h30, ao vivo no Instagram).
Leva os cadastros para o **Grupo VIP no WhatsApp**, com os dados coletados via **Formspree**.

## Estrutura
```
fabiola-lacerda-live/
├── index.html        # página COMPLETA (HTML + CSS + JS embutidos, arquivo único)
├── vercel.json       # config de deploy (cache dos assets)
└── assets/fotos/     # fotos da Fabíola (já otimizadas para web)
```

> O CSS e o JavaScript estão **embutidos dentro do `index.html`**. Isso garante que a
> página sempre apareça estilizada — não importa se você abre o arquivo direto no
> navegador (clicando duas vezes) ou hospeda na Vercel. Só a pasta `assets/fotos/`
> precisa acompanhar o `index.html`.

## Formspree (já configurado)
Endpoint em uso (dentro do `<script>` no `index.html`):

```js
const FORMSPREE_ENDPOINT = "https://formspree.io/f/xeebvwdy";
```

> Os dois formulários da página (topo e final) usam o mesmo endpoint. No painel do
> Formspree os cadastros chegam com os campos `nome`, `email`, `whatsapp` e
> `origem: landing-lives-fabiola`.
>
> **Atenção:** a primeira submissão de um formulário novo no Formspree dispara um
> e-mail de confirmação para o dono ativar o formulário. Faça um cadastro de teste
> depois de publicar e confirme esse e-mail.

O link do Grupo VIP já está configurado em `WHATSAPP_VIP_LINK`.

## Deploy na Vercel
**Opção A — arrastar a pasta (mais simples):**
1. Entre em https://vercel.com e faça login.
2. "Add New… → Project".
3. Arraste a pasta `fabiola-lacerda-live` (ou faça upload dela).
4. Framework Preset: **Other** (site estático). Não precisa de build command.
5. Deploy. Em segundos a página fica no ar com um link `.vercel.app`.

**Opção B — via GitHub:**
1. Suba esta pasta para um repositório no GitHub.
2. Na Vercel, "Import Git Repository" e selecione o repo.
3. Root Directory: a pasta `fabiola-lacerda-live` (se o repo tiver mais coisa).
4. Deploy.

## Dias/horário das lives
Definidos no `<script>` do `index.html`, na função `getNextLiveDate` (`LIVE_DAYS = [2, 4]`
= terça e quinta; `LIVE_HOUR = 8`, `LIVE_MINUTE = 30`). Ajuste ali se o horário mudar.
