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
