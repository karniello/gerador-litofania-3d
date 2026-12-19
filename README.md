# Gerador de Litofania 3D

**Versão atual: v1.2.0** — veja o [CHANGELOG](CHANGELOG.md).

App web para gerar arquivos STL de litofania para impressão 3D a partir de uma foto.

## Tipos de peça
Plana, Curva/luminária, Ímã de geladeira, Chaveiro, Quadro (moldura larga), Abajur (cúpula cilíndrica de 180° a 360°) e Enfeite.

## Como usar
1. Abra o `index.html` no navegador (ou a página publicada).
2. Envie uma foto (arrastar e soltar, selecionar ou colar com Ctrl+V).
3. Ajuste largura, espessuras mínima/máxima, detalhe da malha, brilho/contraste/gama, moldura (com furo opcional para pendurar) e formato plano ou curvo (luminária).
4. Confira a prévia "contra a luz" e a prévia 3D.
5. Clique em **Baixar STL** e fatie no Bambu Studio (ou outro fatiador).

## Suportes e bases (v1.1.0)
No cartão **5 — Tipo de peça**, ao escolher o tipo o app oferece os suportes compatíveis, com download de STL próprio ao lado da peça e prévia 3D da peça montada no suporte. O sulco de encaixe é dimensionado pela espessura da peça mais uma folga ajustável (padrão 0,4 mm).

- **Suporte de mesa** (Plana e Quadro): base com sulco e apoio inclinado de 75°; opção de par de pés para peças grandes.
- **Suporte de parede** (Plana e Quadro): par de apoios com furo escareado de Ø 4,5 mm para parafuso com bucha.
- **Base curva com LED** (Curva): sulco em arco no raio da peça, canal interno de 12 mm para fita de LED, rebaixo para soquete e passagem de cabo.
- **Base redonda com LED** (Abajur): sulco circular, canal de LED em anel, furo central de 8 mm e canaleta de cabo.
- **Abajur quadrado** (Abajur): base quadrada com 4 canaletas + moldura superior que trava os painéis; gera os painéis (foto nos 4 lados ou frente com foto e difusores lisos) e um STL completo com todas as peças na mesa.
- **Compartimento USB** (bases): bolso para fita de LED USB com passagem de cabo mais larga.

Suportes imprimem rápido: camada de 0,2 mm e 15–20% de preenchimento. Nas bases com luz, use **só LED fria** (fita de LED ou lâmpada LED) — nunca lâmpada incandescente ou halógena, que esquenta e pode deformar o PLA.

## Bambu Lab P1S integrada (v1.2.0)
No cartão **6 — Impressora e impressão**, o app já vem configurado para a **Bambu Lab P1S** (placa 256 × 256 × 256 mm, bico 0,4 mm; há também a opção Genérica, sem limite de placa):

- **Cabimento na placa**: o app confere a pegada da peça (com o brim) e do suporte escolhido contra a placa da P1S e avisa quando algo passa do tamanho, sugerindo o maior tamanho que cabe — com botão para ajustar automaticamente.
- **Configuração recomendada** para a combinação peça + suporte escolhida (camada, paredes, velocidades, brim, temperaturas, orientação), com estimativa de peso e tempo.
- **Presets do Bambu Studio** para baixar e importar (Arquivo → Importar → Importar presets): `Litofania P1S 0.12` (camada 0,12 mm, 999 paredes, parede externa 30 mm/s, brim externo 6 mm), `Suportes P1S 0.20` (0,2 mm, 3 paredes, 20% giroide, brim 4 mm) e o filamento `PLA Branco Litofania` (bico 210 °C, mesa 60 °C, ventoinha 100%). Se a sua versão do Bambu Studio recusar algum arquivo, a tabela no cartão 6 traz os mesmos valores para copiar manualmente.
- **Projeto 3MF**: baixe a peça (ou o suporte) já posicionada no centro da placa da P1S, com as configurações embutidas. Chaveiro e enfeite já vêm deitados (foto para cima), que é a orientação mais resistente. O abajur quadrado vem em 3 placas (base, painéis e topo) — para a base e o topo, troque o processo para `Suportes P1S 0.20` antes de fatiar. Se o seu Bambu Studio não aceitar o projeto, o STL + presets dão o mesmo resultado.

## Dicas de impressão
- Filamento branco ou natural (PLA branco funciona muito bem).
- Imprima em pé (vertical) para melhor detalhe.
- Camada de 0,12–0,16 mm, velocidade menor, preenchimento alto.

Tudo é processado localmente no navegador — nenhuma imagem sai do seu computador.
