# Gerador de Litofania 3D

**Versão atual: v1.7.0** — veja o [CHANGELOG](CHANGELOG.md).

**Autor: Ápio Carniello e Silva — Marion**

App web para gerar arquivos STL de litofania e de Foto 3D (relevo) para impressão 3D a partir de uma foto.

**Novo na v1.6.0:** fluxo guiado em 4 passos (Foto → Peça → Ajustes → Baixar e imprimir), começo rápido (chaveiro/quadrinho/bola de Natal), cartões de peça com explicação simples, ajustes avançados recolhíveis e resumo "Sua peça" com estimativa de tempo e filamento antes de baixar.

## Tipos de peça
**Litofania (com luz atrás):** Plana, Curva/luminária, Ímã de geladeira, Chaveiro, Quadro (moldura larga), Abajur (cúpula cilíndrica de 180° a 360°), Luminária cilíndrica (cilindro aberto em cima, foto nos 360°, base redonda com LED), Enfeite, Bola de Natal, Globo luminária, Colorida CMYK e Porta-retrato duplo giratório.

**Foto 3D — relevo (sem luz atrás):** Quadro 3D, Quadrinho 3D, Chaveiro 3D e Ímã 3D. A foto vira uma escultura em relevo sobre uma base sólida: as partes claras sobem e as escuras ficam baixas, e a sombra da luz do ambiente desenha a imagem. Imprime deitado, foto para cima, em qualquer cor de PLA — branco e cinza mostram o relevo melhor sob a luz; colorido fica lindo também. O relevo nasce do brilho da foto (não é um escaneamento 3D de verdade): fotos com bom contraste e rostos bem iluminados funcionam melhor.

## Como usar
1. Abra o `index.html` no navegador (ou a página publicada).
2. Envie uma foto (arrastar e soltar, selecionar ou colar com Ctrl+V) ou clique em um dos exemplos embutidos.
3. Se quiser, use **Recortar nos rostos** (quando o navegador oferece detecção de rostos) ou o recorte manual por margens.
4. Ajuste largura, espessuras mínima/máxima, detalhe da malha, brilho/contraste/gama, moldura (com furo opcional para pendurar), fundo mais liso e texto opcional na moldura.
5. Escolha o tipo de peça e, quando houver, o suporte/base.
6. Confira a prévia "contra a luz" e a prévia 3D.
7. Clique em **Baixar STL** (ou baixe as partes extras e o projeto 3MF no cartão da P1S) e fatie no Bambu Studio ou outro fatiador.

## Suportes e bases (v1.1.0)
No cartão **5 — Tipo de peça**, ao escolher o tipo o app oferece os suportes compatíveis, com download de STL próprio ao lado da peça e prévia 3D da peça montada no suporte. O sulco de encaixe é dimensionado pela espessura da peça mais uma folga ajustável (padrão 0,4 mm).

- **Suporte de mesa** (Plana e Quadro): base com sulco e apoio inclinado de 75°; opção de par de pés para peças grandes.
- **Suporte de parede** (Plana e Quadro): par de apoios com furo escareado de Ø 4,5 mm para parafuso com bucha.
- **Base curva com LED** (Curva): sulco em arco no raio da peça, canal interno de 12 mm para fita de LED, rebaixo para soquete e passagem de cabo.
- **Base redonda com LED** (Abajur e Luminária cilíndrica — nesta, já vem escolhida por padrão): sulco circular, canal de LED em anel, furo central de 8 mm e canaleta de cabo.
- **Abajur quadrado** (Abajur): base quadrada com 4 canaletas + moldura superior que trava os painéis; gera os painéis (foto nos 4 lados ou frente com foto e difusores lisos) e um STL completo com todas as peças na mesa.
- **Compartimento USB** (bases): bolso para fita de LED USB com passagem de cabo mais larga.

Suportes imprimem rápido: camada de 0,2 mm e 15–20% de preenchimento. Nas bases com luz, use **só LED fria** (fita de LED ou lâmpada LED) — nunca lâmpada incandescente ou halógena, que esquenta e pode deformar o PLA.

## Novidades da v1.5.0 — qualidade da litofania

- **Curva de luz Natural** (cartão 3, padrão): compensa a queda exponencial da luz no plástico (Beer-Lambert) — os meios-tons da foto aparecem fiéis contra a luz, sem lavar. A curva Linear clássica continua disponível.
- **Peças pequenas mais finas e fiéis**: chaveiro, ímã e enfeite em 0,7–3,4 mm, malha em detalhe Alta (passo de 0,2 mm) e **preset Litofania P1S 0.08** (camada de 0,08 mm) embutido no 3MF — os degraus de camada somem. Peças grandes vão a 3,6 mm de máxima (gama tonal completa) e podem usar o 0,08 pelo interruptor novo do cartão 6.
- **Chaveiro e enfeite imprimem em pé**, com brim: deitados, os tons viravam degraus de camada contra a luz.
- **Antiespícula no mapa de espessura**: o ruído fino da foto não vira mais pontinhos nem microfuros contra a luz (suavização leve da luminância + mistura com a média dos vizinhos, com piso de parede de 0,8 mm).
- Estimativas de tempo acompanham a camada do preset escolhido; o ZIP de presets traz os 5 presets (litofania 0.12 e 0.08, relevo 0.16, suportes 0.20 e o filamento PLA branco).

## Novidades da v1.4.0 — Foto 3D (relevo)

### Quatro tipos novos, sem luz atrás
- **Quadro 3D**: foto em relevo (largura 60–220 mm) com moldura elevada em relevo, chanfro e sulco decorativo. O **pé cavalete** é uma peça separada, impressa deitada: o quadro encaixa no sulco e fica em pé na mesa ou estante. Também aceita furo para pendurar, texto na moldura e os suportes de mesa, parede e base giratória.
- **Quadrinho 3D**: versão pequena (40–130 mm) com moldura em relevo, furo opcional para pendurar e suportes de mesa/parede.
- **Chaveiro 3D**: relevo de 30–90 mm com aba reforçada e furo de 5 mm para a argola, cantos arredondados. Imprime deitado em minutos — ótimo primeiro teste do relevo.
- **Ímã 3D**: relevo de 40–160 mm com bolsos atrás para ímãs de neodímio de disco (diâmetro, profundidade e quantidade ajustáveis; a profundidade é limitada automaticamente para não furar a base, com aviso na tela).

### Controles do relevo (cartão 3)
- **Altura do relevo** (0,6–4,0 mm): quanto as partes claras sobem acima da base.
- **Espessura da base** (1,2–3,0 mm): a placa sólida embaixo do relevo.
- **Suavização do relevo** (0–6): amacia o relevo e some com o grão da foto.
- **Inverter relevo**: escuro sobe e claro desce (efeito “molde”).
- Brilho, contraste, gama, recorte por rostos, texto na moldura e exemplos funcionam igual nos tipos de relevo; o link de compartilhamento guarda todos os ajustes novos.

### Prévias e impressão
- A prévia **Relevo** mostra o sombreamento da luz do ambiente sobre a peça (a sombra desenha a imagem), e a prévia 3D gira a peça com o relevo de verdade.
- Novo preset **Relevo P1S 0.16** (camada 0,16 mm, 3 paredes, 15% giroide, brim de 3 mm, sem suportes de impressão e sem ironing), com cabimento na placa, estimativas e 3MF já deitado e posicionado na P1S — o Quadro 3D com cavalete vem em 2 placas.

## Novidades da v1.3.0

### Peças novas
- **Bola de Natal**: esfera de litofania de Ø 60–100 mm com tampa, boss e argola superior para pendurar. A abertura inferior recebe velinha LED ou módulo LED. Imprime em pé sobre o aro, com brim de 8 mm e sem suportes de impressão.
- **Globo luminária**: esfera de Ø 100–160 mm com abertura inferior para LED; pode usar a base redonda ou a base giratória.
- **Colorida CMYK**: gera quatro camadas empilháveis — Branco/K, Amarelo, Magenta e Ciano — mais a base com pinos de registro. Use PLA branco, amarelo, magenta e ciano; a prévia contra a luz simula a cor, mas o resultado real depende dos filamentos e da luz.
- **Porta-retrato duplo giratório**: moldura para duas fotos costas com costas sobre base com pivô. Envie uma segunda foto para o verso ou deixe o app repetir a foto principal.

### Foto, texto e ferramentas
- **Recorte nos rostos**: usa a detecção de rostos do navegador quando disponível; se não houver suporte ou nenhum rosto for encontrado, use o recorte manual por margens.
- **Galeria de exemplos**: paisagem, retrato, animal e padrão gerados no navegador, sem baixar imagens externas.
- **Fundo mais liso**: suaviza/clareia áreas de fundo com baixa variação local. É uma aproximação sem inteligência artificial e funciona melhor em fundos simples.
- **Texto na moldura**: texto opcional em relevo ou gravado para Plana, Quadro, Ímã e porta-retrato duplo, com fonte vetorial embutida e tamanho/posição ajustáveis.
- **Tira de calibração** (cartão 7): peça-teste com degraus de 0,8 a 4,0 mm numerados em relevo. Imprima, teste contra a luz, escolha a faixa ideal e o app salva a calibração no navegador.
- **Link de compartilhamento** (cartão 7): copia um link com os ajustes na URL, sem a foto. Ao abrir, o app restaura os ajustes e pede uma foto.

### Bases novas e opções
- **Base giratória**: disco com bolso para rolamento 608 (22 × 7 × 8 mm), giro manual e furo central opcional para eixo de motor externo.
- **Dimmer USB-C**: nas bases compatíveis, adiciona rebaixo para botão touch/dimmer, entalhe para conector USB-C e passagem de cabo.
- **Compartimento de bateria**: nas bases curva, redonda e quadrada, adiciona espaço inferior para powerbank pequeno ou bateria 18650 com suporte, furo para interruptor e passagem de cabo.

## Bambu Lab P1S integrada (v1.2.0)
No cartão **6 — Impressora e impressão**, o app já vem configurado para a **Bambu Lab P1S** (placa 256 × 256 × 256 mm, bico 0,4 mm; há também a opção Genérica, sem limite de placa):

- **Cabimento na placa**: o app confere a pegada da peça (com o brim) e do suporte escolhido contra a placa da P1S e avisa quando algo passa do tamanho, sugerindo o maior tamanho que cabe — com botão para ajustar automaticamente.
- **Configuração recomendada** para a combinação peça + suporte escolhida (camada, paredes, velocidades, brim, temperaturas, orientação), com estimativa de peso e tempo.
- **Presets do Bambu Studio** para baixar e importar (Arquivo → Importar → Importar presets): `Litofania P1S 0.12` (camada 0,12 mm, 999 paredes, parede externa 30 mm/s, brim externo 6 mm), `Litofania P1S 0.08` (camada 0,08 mm para as peças pequenas — o app escolhe sozinho), `Relevo P1S 0.16`, `Suportes P1S 0.20` (0,2 mm, 3 paredes, 20% giroide, brim 4 mm) e o filamento `PLA Branco Litofania` (bico 210 °C, mesa 60 °C, ventoinha 100%). Se a sua versão do Bambu Studio recusar algum arquivo, a tabela no cartão 6 traz os mesmos valores para copiar manualmente.
- **Projeto 3MF**: baixe a peça (ou o suporte) já posicionada no centro da placa da P1S, com as configurações embutidas. Chaveiro e enfeite já vêm em pé, com o preset de 0,08 mm embutido — deitados, os tons viram degraus de camada contra a luz. O abajur quadrado vem em 3 placas (base, painéis e topo) — para a base e o topo, troque o processo para `Suportes P1S 0.20` antes de fatiar. Se o seu Bambu Studio não aceitar o projeto, o STL + presets dão o mesmo resultado.

## Dicas de impressão
- Litofania: filamento branco ou natural (PLA branco funciona muito bem); imprima em pé (vertical) para melhor detalhe; camada de 0,08 mm nas peças pequenas e 0,12 mm nas grandes, velocidade menor, preenchimento alto.
- Foto 3D (relevo): imprima deitado, foto para cima; camada de 0,16 mm, 3 paredes e 15% de preenchimento bastam. Qualquer cor de PLA serve — branco/cinza mostra o relevo melhor; para o relevo aparecer, uma luz vindo de lado ajuda a sombra a desenhar a foto.

Tudo é processado localmente no navegador — nenhuma imagem sai do seu computador.
