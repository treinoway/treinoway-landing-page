# Teufit Landing Page — CLAUDE.md

Landing page de marketing do **TeuFit** para personal trainers que atendem online (tráfego de Google Ads). Objetivo: o visitante preenche o formulário (nome, WhatsApp, quantidade de alunos) e cria a conta no app web.

- URL: https://teufit.com.br (o app web fica em https://app.teufit.com.br)
- Deploy: GitHub Pages, branch `master`, domínio pelo arquivo `CNAME`. Push em `master` publica.
- Stack: HTML + CSS + JavaScript vanilla em `index.html`, **sem framework, sem build, sem dependências**.
- Fonte do design: canvas do Claude, projeto TeuFit. `index.html` é exportado de lá; mudança grande de layout ou texto se faz lá e se exporta de novo, reaplicando os ajustes da seção "Ajustes sobre o export".

## Arquivos

| Arquivo | Função |
|---|---|
| `index.html` | A landing inteira (estilos inline, script no fim) |
| `politica-de-privacidade.html` | Política de privacidade da landing (LGPD) |
| `assets/img/`, `assets/video/` | Prints, foto, logo e os 3 Reels (720p) com capas |
| `privacy-policy.html`, `terms.html`, `account-deletion.html` | Redirecionam para o app web. **Não remover:** versões antigas do app mobile e as lojas apontam para `teufit.com.br/privacy-policy`, `/terms` e `/account-deletion` |
| `404.html` | Redireciona qualquer outro caminho para `app.teufit.com.br` mantendo caminho e query (links antigos de login, convite, senha) |
| `CNAME`, `robots.txt`, `sitemap.xml` | Domínio e SEO |

## Configuração

`TEUFIT_CONFIG`, perto do fim de `index.html`: `FORM_ENDPOINT`, `FORM_NO_CORS`, `CNPJ`, `ADS_CONVERSION`. Contato é por e-mail (`contato@teufit.com.br`) e Instagram (`@teufitapp`): botão "Fala com a gente", Dúvidas e rodapé. Não há WhatsApp de atendimento. O formulário envia POST `application/x-www-form-urlencoded` com `nome`, `whatsapp`, `alunos`, `pagina`, `data`, UTMs e ids de clique (`gclid` etc.). Em sucesso dispara o evento `teufit_cadastro` no `dataLayer`.

Medição: Google Tag Manager `GTM-PTGTK49Z` (snippet oficial no `<head>` + `noscript` logo após `<body>`). O GA4 `G-Z7552EEG7H` e a conversão do Google Ads são configurados **dentro do GTM**, não no código; por isso `ADS_CONVERSION` fica vazio. Pra medir o cadastro, o GTM usa um acionador de evento personalizado `teufit_cadastro`.

## Ajustes sobre o export

`index.html` já não é o export puro. Se exportar de novo do canvas, leve estes ajustes pro canvas ou reaplique:

- **Domínio:** `canonical`, `og:url` e `og:image` absolutos em `https://teufit.com.br/`.
- **Fluxo:** o formulário guarda o lead e a tela de sucesso manda criar a conta em `https://app.teufit.com.br/signup`. Falha no envio do lead não trava o personal; só a conversão deixa de ser contada. Não existe promessa de acesso por WhatsApp.
- **Preço:** a seção `#planos` mostra Grátis, Starter, Pro e Diamond e destaca o desconto de fundador (40% no Pro e no Diamond, na primeira assinatura, enquanto durar; nunca no Starter). Preços e limites têm que bater com `src/constants/platform-plan.js` do service. Eles se repetem no hero, na seção `#teste`, na tela de sucesso, nas Dúvidas e no JSON-LD (`offers` e FAQPage). Não anunciar "tudo grátis" nem "sem limite de alunos": o plano Grátis vai até 3 alunos e não tem iArnold.
- **Calculadora:** conta de alunos que saem (perda), limitada a 5 por mês. Não voltar pra conta de crescimento, que lê como promessa de renda.
- **Texto:** só afirmar automação que existe (pedido de feedback automático, briefing do iArnold).
- **Celular:** CTAs apontam pro cartão `#cadastro`, que vem antes dos 3 passos; barra fixa some com o CTA do hero ou o formulário na tela e depois do envio; manifesto e duas linhas do antes/depois ficam ocultos; prints largos trocam por recortes `*-m.webp` via `<picture>`.
- **Acessibilidade:** chips do formulário são `radio` de verdade, rótulos SEM/COM TEUFIT em cada card, bordas e textos pequenos com contraste AA, foco em dois tons.
- **Movimento:** entrada dos blocos ao rolar (`.tf-rv`), hero animado e vídeo que só toca quando aparece. Tudo dentro de `prefers-reduced-motion: no-preference`; sem JavaScript nada fica escondido.
- **Mídia:** prints de celular em WebP 480px, vídeo sem `autoplay` e com `preload="none"`.
- Valores de `TEUFIT_CONFIG` e a tag do Google no `<head>`.
- **SEO:** `meta robots` com `max-image-preview:large`, `og:site_name`, `og:image` = `assets/img/og-teufit.jpg` (1200×630) com largura/altura/alt, `twitter:*`, ícones (`/favicon.ico`, `assets/favicon.png` quadrado 256×256, `assets/apple-touch-icon.png`), `alt` descritivo nos prints do app do aluno e o bloco JSON-LD (`@graph`: Organization, WebSite, WebPage, SoftwareApplication, FAQPage, VideoObject dos 3 Reels) no fim do `<head>`. O FAQPage repete as perguntas da seção Dúvidas palavra por palavra: mudou o texto lá, muda no JSON-LD. Vídeo novo ganha um VideoObject; imagem nova importante entra no `sitemap.xml`.

## Regras

1. Todo texto visível em **pt-BR**, no tom da página (direto, "tu").
2. Um `<h1>` por página; alt descritivo em toda imagem.
3. Nenhum nome de aluno real em print ou vídeo.
4. Manter `title`, `description`, `og:*` e `canonical`.
5. Mídia nova entra otimizada (vídeo 720p perto de 1 MB, imagens comprimidas).
6. Antes de publicar: formulário testado com um cadastro real chegando, página conferida no celular.
