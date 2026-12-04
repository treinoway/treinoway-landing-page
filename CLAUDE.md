# Teufit Landing Page — CLAUDE.md

Landing page de marketing do **TeuFit** para personal trainers que atendem online (tráfego de Google Ads). Objetivo: converter o visitante em cadastro de teste pelo formulário (nome, WhatsApp, quantidade de alunos).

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

`TEUFIT_CONFIG`, perto do fim de `index.html`: `FORM_ENDPOINT`, `FORM_NO_CORS`, `WHATSAPP`, `WHATSAPP_MSG`, `CNPJ`, `ADS_CONVERSION`. O formulário envia POST `application/x-www-form-urlencoded` com `nome`, `whatsapp`, `alunos`, `pagina`, `data`, UTMs e ids de clique (`gclid` etc.). Em sucesso dispara o evento `teufit_cadastro` no `dataLayer`.

## Ajustes sobre o export

Reaplicar sempre que `index.html` for exportado de novo:

- `canonical`, `og:url` e `og:image` absolutos em `https://teufit.com.br/`.
- `FORM_ENDPOINT` vazio mostra erro em vez de sucesso (o export original mostrava sucesso e perdia o cadastro).
- Valores de `TEUFIT_CONFIG` e a tag do Google no `<head>`.

## Regras

1. Todo texto visível em **pt-BR**, no tom da página (direto, "tu").
2. Um `<h1>` por página; alt descritivo em toda imagem.
3. Nenhum nome de aluno real em print ou vídeo.
4. Manter `title`, `description`, `og:*` e `canonical`.
5. Mídia nova entra otimizada (vídeo 720p perto de 1 MB, imagens comprimidas).
6. Antes de publicar: formulário testado com um cadastro real chegando, página conferida no celular.
