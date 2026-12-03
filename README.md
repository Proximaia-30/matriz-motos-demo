# Matriz Motos · demo de apresentação (Próxima IA)

Prévia comercial (noindex): https://proximaia-30.github.io/matriz-motos-demo/

## Proposta
Site de uma página para a Matriz Motos (Rua da Matriz 1820, São João de Meriti, RJ). Cena de rolagem por modelo (giro 360°), catálogo só com modelos que têm 360, clientes satisfeitos, WhatsApp da loja em abertura, cards e rodapé.
Diferença visual: noite dourada e preta, com a moto girando sob o dedo em cenas de rolagem por modelo (Duact, X13, Veloster), em vez de vitrine de cards.

## Fontes dos ativos
- Duact: fotos reais do perfil @matriz_motos (Instagram) e do fabricante. Quadro traseiro 3/4 esquerdo gerado no Flow a partir dessas fotos (reconstrução).
- X13: https://greenscootereletrica.com.br/modelos/x13 (referência: https://greenscootereletrica.com.br/modelos-de-motos/x13/). Giro reconstruído no Flow.
- Apollo Veloster: https://bicicletariadopovo.com.br/produto/apollo-rs-veloster/. Giro reconstruído no Flow.
- Cliente: reel https://www.instagram.com/p/Dd7qEvdMOWz/ (consentimento além da publicação da loja não comprovado).
- Preços: "sob consulta".

## Referências de design (21st.dev)
Usadas só como inspiração de padrão. Nenhum código foi incorporado. A página dos componentes não mostra licença; verificar antes de qualquer reuso.
- Scroll media expansion hero: https://21st.dev/@arunachalam/components/scroll-expansion-hero
- Video Scroll Hero: https://21st.dev/@isaiahbjork/components/video-scroll-hero
- 3D Parallax Unfurling Gallery: https://21st.dev/@piyushxdev/components/3d-parallax-unfurling-gallery
- Artigo de padrões: https://21st.dev/blog/react-scroll-animation-components

## Desenvolver, testar, publicar
Site estático (index.html + img/). Abrir index.html no navegador. Publicação: GitHub Pages, branch main, raiz.
Testes feitos: Lighthouse mobile na URL publicada (desempenho 99, acessibilidade 100, boas práticas 100, SEO 66 por causa do noindex proposital), capturas em 390, 820 e 1440 px.
