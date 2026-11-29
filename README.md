# AINO PHOTOS — site oficial de Aino Lehtonen

Site estático publicado pelo GitHub Pages a partir da branch `main`.

## Objetivo
Apresentar Aino Lehtonen, modelo virtual criada com IA, e direcionar visitantes aos perfis oficiais:
- Fanvue: https://www.fanvue.com/aino_lehtonen_6202
- Privacy: https://privacy.com.br/profile/Aino_Lehtonen_

O site é uma vitrine institucional. Não vende produtos diretamente e não possui checkout.

## Estrutura
- `index.html`: página única, responsiva e sem dependências de build.
- `assets/`: imagens editoriais existentes, reaproveitadas pelo site.
- Portão de idade 18+ com chave localStorage `aino18`.
- Aviso explícito de que Aino é uma modelo virtual criada com IA.
- Coleções publicadas: Silk Morning, Midnight Blue e Blush.
- Botões de saída para Fanvue e Privacy, com UTMs adicionadas pelo bloco `CONFIG` no script.
- Barra fixa inferior no celular com os dois destinos.

## Configuração dos destinos e UTMs
No início do script de `index.html`, edite:
```js
const CONFIG = {
  fanvue: 'https://www.fanvue.com/aino_lehtonen_6202',
  privacy: 'https://privacy.com.br/profile/Aino_Lehtonen_',
  utm: { source: 'ainophotos', medium: 'site' }
};
```
Os links da Fanvue recebem `utm_source`, `utm_medium` e `utm_campaign` conforme a seção de origem. O link da Privacy permanece no endereço canônico, sem parâmetros, porque não foi possível validar externamente se a plataforma preserva parâmetros de campanha.

## Regras editoriais
- Sem nudez.
- Aviso de IA visível no topo, na seção Sobre e no rodapé.
- O portão 18+ deve ser mantido.
- Não inserir checkout, venda direta ou links Kiwify.
- Não remover `meta robots noai, noimageai`.
- Preservar a identidade visual vinho, dourado e rosa, com Cormorant Garamond e Manrope.

## Publicação
Alterações devem ser feitas na branch `main`. O site é servido pelo GitHub Pages.

## Endereço público para redes sociais
- Principal: https://aino-photos.onrender.com/ — site estático gratuito no Render, conectado à branch main com publicação automática.
- Alternativo: https://betinho-da-montanha-0364.github.io/aino-photos/ — GitHub Pages preservado.
- O HTML define canonical e OG para o endereço do Render; não divulgar o endereço alternativo em novas bios, salvo indisponibilidade.
- Instagram oficial: https://www.instagram.com/ainolehtonen77/
- Facebook oficial: https://www.facebook.com/profile.php?id=61597150377355
- TikTok: a cargo do Claude.

## Atualização editorial em 29/11/2026
- As revistas Silk Morning, Midnight Blue e Blush aparecem antes da seção de apresentação.
- O layout de capas ganhou masthead editorial AINO PHOTOS.
- Botões de Fanvue em verde e Privacy em laranja.
- Texto da Fanvue distingue seguir gratuitamente de conteúdo pago; conferir valores e condições no perfil.
- Os arquivos fotográficos atuais permanecem inalterados; troca da foto da Privacy e substituição da imagem com enquadramento problemático exigem publicação de novas imagens no repositório.

## Execução de 29/11/2026 — pedidos do proprietário
- ✅ Revistas (Silk Morning, Midnight Blue, Blush) colocadas como primeira seção do site, com masthead editorial AINO PHOTOS. Commit `2d09926`.
- ✅ Fanvue com botões verdes; Privacy com botões laranja. Mesmo commit.
- ✅ Texto explica o ato de seguir grátis na Fanvue sem confundir com assinatura paga.
- ✅ Foto principal de enquadramento problemático substituída por foto existente `assets/aino-02.webp`, na qual as duas pernas são visíveis. Commit `e0b8846`. A nova imagem gerada durante o atendimento não foi incorporada ao repositório.
- ✅ Site estático gratuito criado no Render: https://aino-photos.onrender.com/ ; implantação do commit `e0b8846` confirmada `live` (`dep-dc6ac017lnhs73egtmj0`). GitHub Pages preservado como fallback.
- ✅ URL canonical, Open Graph e navegação revistas ajustados; commits `dff3789` e `703656a` no README.
- ✅ Endereços oficiais Instagram/Facebook já constam no rodapé do site; instruções de bio/link foram preparadas em `SOCIAIS.md` (repositório de coordenação).
- ⚠️ Foto na seção **Sobre** continua `assets/aino-06.webp`: a foto exata do perfil Privacy não pôde ser obtida de forma verificável; **não afirmar que foi substituída**.
- ⚠️ As contas do Instagram e Facebook **não foram alteradas**: publicar os links/bios exige autorização de sessão na respectiva plataforma. TikTok ficou com Claude.
- ⚠️ O novo layout passou por verificação estática do código e o Render confirmou deploy, mas não foi possível realizar inspeção visual externa por navegador nesta execução.

## Estante de revistas — 29/11/2026
- Oito capas reais recuperadas de `assets/capa-1.webp` a `assets/capa-8.webp`, com molduras e diagramação editorial responsiva.
- **Todos os oito cartões de capa** direcionam para `https://privacy.com.br/profile/Aino_Lehtonen_` (sem UTM na Privacy).
- Nomes verificados: Silk Morning (capa-1), Blush (capa-3), Midnight Blue (capa-4), Rouge (capa-7, coleção planejada).
- Capas 2, 5, 6, 8 identificadas como **Arquivo** até obter título oficial confirmado; não anunciar publicações inexistentes na Privacy.
- Referência estilística consultada: PDF de acervo SIGNATURE REALISM, entrada 061 `VINTAGE WINDOW LOUNGE` (luz de janela, anatomia e microtextura). A identidade deve sempre vir da Aino oficial.
- Uma nova imagem exclusiva sem marca d'água foi gerada na conversa, mas **NÃO foi enviada ao GitHub** porque não houve mecanismo confirmado para upload binário de imagens neste fluxo. As fotos hero e Sobre continuam as anteriores, ainda marcadas JANNE PRÉVIA.
- Revisão do site: commit `3c5030815c7d77fbf2f0615cbc93ab225c41f2fa`; Render deploy `dep-dc6aloui0phs738bf3ag` confirmado **live**.
- Pendência: colocar as duas novas imagens exclusivas no repositório após aprovação visual e disponibilidade de upload, com revisão de dimensões/qualidade. Não afirmar substituição antes de verificar o HTML e arquivos binários.
