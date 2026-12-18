# Christian Costa Engenharia Civil — Site Institucional (v3.3)

Site estático em HTML, CSS e JavaScript puro, publicado no GitHub Pages:
https://engchristiancosta.github.io/engchristiancosta/

## Arquivos

```
index.html            # Estrutura completa (10 seções)
style.css             # Estilos (70% branco, azul como acento) — ajustes v3.3 no final
script.js             # Menu mobile, navbar, animações, nav ativo, ano do rodapé
vercel.json           # Só é usado se o site for publicado na Vercel
logo-branco.png       # Logo branca — navbar, rodapé, marca d'água
logo-colorido.png     # Logo colorida — seção Sobre e ícone da aba
foto-christian.jpg    # Foto do engenheiro — hero e Sobre
projetos.jpg          # Card destaque (recorte do portfolio-09)
apartamento.jpg       # Card Reforma (recorte do portfolio-07)
apoio-tecnico.jpg     # Card Apoio Técnico e seção Empresas (recorte do portfolio-08)
portfolio-04.jpg … portfolio-09.jpg   # Portfólio (trabalhos reais)
```

## Imagens que ainda faltam

Enquanto não existem, o site usa uma foto do Unsplash no lugar (ou deixa o item oculto).

| Arquivo | Onde aparece | Situação atual |
|---|---|---|
| `regularizacao.jpg` | Card Regularização de Imóveis | foto Unsplash |
| `laudos.jpg` | Card Laudos e Vistorias | foto Unsplash |
| `portfolio-01.jpg`, `-02`, `-03`, `-10` | Portfólio | **itens ocultos** (comentados no HTML) para não mostrar banco de imagens como trabalho realizado |

Boas opções: foto de vistoria em campo (fissura com régua/fissurômetro, sem identificar o imóvel), habite-se/planta aprovada com dados do cliente cobertos, levantamento com trena laser.
Proporção ideal: serviços 16:10 · portfólio 3:2 (as pranchas atuais já são 3:2) · foto do engenheiro 3:4.
Antes de publicar foto de imóvel de cliente, peça autorização.

## Avaliações do Google

Os 3 cards de exemplo ficam ocultos e o site mostra um painel que leva ao perfil do Google.
Para publicar avaliações reais: em `index.html`, seção `7 · DEPOIMENTOS`, tire os cards do comentário, cole nome/texto/data reais e apague o bloco `reviews-empty`.

## Como publicar

GitHub Pages publica automaticamente a cada alteração na branch `main` (leva 1–2 minutos).
`vercel.json` não interfere no GitHub Pages.

## Contato configurado

- **WhatsApp:** (11) 95889-7180
- **E-mail:** eng.christiancosta@outlook.com
- **Instagram:** @eng.christiancosta
- **LinkedIn:** linkedin.com/in/christian-costa-041047137/
- **Registro:** CREA-SP 5070257177

---
Código HTML/CSS/JS puro · Sem frameworks
