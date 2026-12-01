ANDRÉIA RODRIGUES — PÁGINA INTERATIVA EM REACT

Prévia para aprovação. Desenvolvido por Guilherme Lima.

EXECUTAR E EDITAR
npm install
npm run dev
npm run build

React + Vite. O resultado para hospedagem estática fica em dist.
Não envie node_modules ou .git para a hospedagem.
src/main.jsx contém componentes, textos, links e endereço.
src/style.css contém o visual responsivo e as animações.
public/assets contém as imagens e símbolos usados no site.

ABERTURA DE 3 SEGUNDOS
0,0–0,8 s: círculo e símbolo aparecem com opacidade e escala de 90% para 100%.
0,6–1,5 s: leve movimento horizontal das asas, com o corpo parado.
0,8–1,4 s: nome aparece de baixo para cima (10 px).
1,1–1,7 s: subtítulo aparece suavemente.
1,35–1,8 s: linha aparece.
2,2–3,0 s: a cortina sobe e revela a página.
O componente sai do DOM em 3,05 s. A preferência de reduzir movimento
desativa a abertura e os efeitos. Não depende do carregamento do Google Maps.
Rever apenas a marca: /?abertura=1.
Imagem fixa original: /abertura-estatica.html.

IMAGENS
Fundo e edição do retrato feitos com image_gen integrada (built-in).
Prompts completos: design-assets/prompts-imagens.json.
Originais gerados: design-assets/fundo-aquarela.png e andreia-retrato.png.
Versões leves: public/assets/fundo-aquarela.webp e andreia-retrato.webp.
Foto pública original: public/assets/andreia-original.jpg.
O retrato foi tratado a partir de uma foto de baixa resolução e deve ser aprovado
pela Andréia antes do uso definitivo. Marca original preservada separadamente.

MAPA GRATUITO
Leaflet 1.9.4 com mosaicos públicos OpenStreetMap, sempre visível, com marcador,
zoom e endereço ao tocar no pin. Link de rota continua abrindo o Google Maps.
Não precisa de chave, cadastro de cartão ou uma API faturada do Google.
src/ConsultorioMap.jsx contém coordenadas, mosaicos e comportamento.
Tonalização dos mosaicos com CSS em rosa suave; créditos e controles ficam
fora do filtro. Preservados os créditos Leaflet e OpenStreetMap visíveis.
Carregamento apenas quando o mapa se aproxima da área visível, sem baixar
mapas em lote. Respeitados os cabeçalhos normais de cache e referrer do navegador.
O serviço público OSM é gratuito e funciona em regime de melhor esforço;
se houver tráfego elevado, escolher um provedor adequado à política de uso.
https://leafletjs.com/reference-1.9.4.html
https://operations.osmfoundation.org/policies/tiles/

ÍCONES
React Icons, conjunto Font Awesome 6. WhatsApp, Instagram e Facebook usam os
símbolos de marcas da coleção; demais ícones seguem a mesma biblioteca.
Font Awesome Free: https://fontawesome.com/license/free (ícones CC BY 4.0).
React Icons: https://github.com/react-icons/react-icons (MIT).

FONTES DOS CONTEÚDOS — CONFERIDAS EM 01/12/2026
https://linktr.ee/andreiarodriguespsico — WhatsApp, Facebook e localização.
https://beacons.ai/andreiapsicologa — site profissional e e-book da Amazon.
https://www.instagram.com/psicolog.ar.sorocaba/ — foto, nome e CRP.
https://sites.google.com/view/psicologaandreiarodrigues/in%C3%ADcio — frase,
modalidade de atendimento e endereço.

Links externos abrem em nova aba. Sem formulários ou coleta própria de dados.
O mapa conecta o navegador ao OpenStreetMap; o botão de rota abre o Google Maps.
Publicação no Sites privada para o proprietário; acesso preservado.
