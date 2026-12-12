# Pamela Lopes Assessoria Contábil — site institucional

Site one-page em **HTML, CSS e JavaScript puros** (sem frameworks e sem etapa de build), responsivo e mobile-first, pronto para o **GitHub Pages**.

## Estrutura

```
index.html   → página inteira (HTML + CSS + JS, comentado por seção)
img/
  logo.png              → logo (monograma PL no hexágono)
  favicon-32.png        → favicon
  apple-touch-icon.png  → ícone para iPhone/Android
  og-image.jpg          → imagem de compartilhamento (WhatsApp, Facebook etc.), 1200×630
  pamela.jpg            → (opcional) foto da seção "Sobre"
```

## Onde editar

| O quê | Onde |
|---|---|
| Número do WhatsApp, chave Pix, mensagens automáticas, horário ("Aberto agora") | objeto `CONFIG` no `<script>` do fim do `index.html` |
| Textos das seções | `index.html`, cada seção tem um comentário com o nome (`1. HEADER`, `4. SERVIÇOS`...) |
| Texto do "Sobre" | seção `6. SOBRE` (está marcado como **TEXTO PROVISÓRIO**) |
| Foto do "Sobre" | `img/pamela.jpg` (retrato 4:5; se apagar o arquivo, aparece um placeholder com o logo) |
| Endereço / Como chegar | blocos comentados na `2. BARRA DE DESTAQUE` e no rodapé |
| Mapa do Google e avaliações | blocos comentados no fim da seção `8. CONTATO` |
| Cores, fontes e espaçamentos | variáveis em `:root` no `<style>` |
| Título, descrição, Open Graph e dados estruturados (SEO) | `<head>` do `index.html` |

> O `img/logo.png` incluído é uma versão provisória do monograma. Para usar o logo oficial, basta substituir o arquivo
> mantendo o nome (de preferência PNG quadrado, com fundo transparente). Se quiser, gere também
> `favicon-32.png`, `apple-touch-icon.png` e `og-image.jpg` a partir dele.

## Publicar no GitHub Pages

1. No GitHub, abra **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. O site fica em `https://fagundesnfc.github.io/<nome-do-repositório>/`.

Se o nome do repositório ou o domínio mudar, atualize as URLs absolutas de `canonical`, `og:url`, `og:image`
e do JSON-LD no `<head>` (os demais caminhos são relativos e funcionam em qualquer endereço).

## Testar localmente

Basta abrir o `index.html` no navegador, ou rodar um servidor simples:

```bash
python3 -m http.server 8000
```
