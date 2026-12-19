# Registro de mudanças — Gerador de Litofania 3D

## v1.2.0 — 18/12/2026

### Novidades
- **Configuração da Bambu Lab P1S integrada** no novo cartão **6 — Impressora e impressão** (seletor de impressora com a P1S 256 × 256 × 256 mm / bico 0,4 mm como padrão e opção Genérica sem limite de placa):
  - **Aviso de cabimento**: a pegada da peça (com brim) e do suporte escolhido é conferida contra a placa da P1S; quando algo passa do tamanho, o app avisa, sugere o maior tamanho que cabe e oferece o botão **Ajustar tamanhos para caber na P1S**. O arquivo “tudo num STL só” do abajur quadrado é avisado como grande demais para uma placa só.
  - **Tabela de configuração recomendada** para a combinação peça + suporte escolhida, com estimativa de peso e tempo de impressão.
  - **Presets do Bambu Studio** para baixar: processo `Litofania P1S 0.12`, processo `Suportes P1S 0.20` e filamento `PLA Branco Litofania` (JSON, individuais ou em ZIP).
  - **Exportação 3MF**: peça e suporte já posicionados no centro da placa da P1S, com as configurações embutidas (projeto Bambu Studio). Chaveiro e enfeite saem deitados (foto para cima). O abajur quadrado sai em 3 placas (base, painéis e topo).
- Dica nova de impressão para a P1S (placa PEI limpa, PLA seco, primeira camada conferida).

### Observações
- Os 7 tipos de peça, os suportes da v1.1.0 e os downloads de STL não mudaram; o STL continua saindo em pé (no 3MF, chaveiro e enfeite já vêm deitados).
- Se o Bambu Studio não aceitar o 3MF ou algum preset, use o STL + a tabela de configurações do cartão 6 — o resultado é o mesmo.

## v1.1.0 — 18/12/2026

### Novidades
- **Suportes e bases** no cartão 5 (Tipo de peça): ao escolher o tipo, o app oferece os suportes compatíveis, com STL próprio para download e prévia 3D da peça montada.
  - Suporte de mesa com sulco e apoio inclinado de 75° (Plana e Quadro), com opção de par de pés para peças grandes.
  - Suporte de parede: par de apoios com furo escareado de Ø 4,5 mm para parafuso com bucha.
  - Base curva com LED para a peça Curva: sulco em arco no raio da peça, canal de 12 mm para fita de LED, rebaixo para soquete e passagem de cabo.
  - Base redonda com LED para o Abajur cilíndrico: sulco circular, canal de LED em anel, furo central de 8 mm e canaleta de cabo.
  - Abajur quadrado: base com 4 canaletas + moldura superior; painéis com a foto nos 4 lados ou foto na frente e difusores lisos; STL completo com todas as peças.
  - Opção de compartimento para fita de LED USB nas bases.
- Folga do sulco ajustável (0,2–1,0 mm, padrão 0,4 mm) e estimativa de tamanho/peso do suporte na tela.
- Versão visível no cabeçalho da página (v1.1.0).

### Observações
- Todas as malhas de suporte são fechadas (validadas) e imprimíveis sem suportes de impressão.
- Nas bases com luz, use só LED fria.
- Os 7 tipos de peça e os downloads existentes não mudaram.

## v1.0.0 — versão inicial
- 7 tipos de peça: Plana, Curva/luminária, Ímã de geladeira, Chaveiro, Quadro, Abajur cilíndrico e Enfeite.
- Prévias contra a luz e 3D, ajustes de imagem e exportação de STL binário em mm.
