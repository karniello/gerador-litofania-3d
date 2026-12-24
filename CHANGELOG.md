# Registro de mudanças — Gerador de Litofania 3D

## v1.8.0 — 24/12/2026

- **Só as opções da peça escolhida** (pedido do Apio: "de acordo com o tipo de peça que é escolhido, libera as opções referentes à peça... tem itens que acaba confundindo"): cada tipo mostra apenas os controles que fazem sentido para ele. O painel de suporte some nos tipos que não usam suporte (chaveiro, ímã, enfeite, bola de Natal, CMYK, porta-retrato duplo e os Foto 3D chaveiro/ímã); nos Foto 3D somem curva de luz, espessuras de litofania, camada 0,08, tira de calibração, inverter (negativo) e os presets de litofania/filamento branco — ficam o preset de relevo e os ajustes de relevo; o preset de suportes só aparece quando um suporte está escolhido; as **dicas de impressão** também são filtradas por peça. Ajustes finos comuns continuam recolhidos em "Ajustes avançados".
- **Ajustes guardados por peça**: trocar de tipo não apaga mais o que você ajustou — voltar para uma peça restaura tamanho, espessuras, suporte/base, furo e demais ajustes dela (na primeira visita vale o padrão do tipo). O furo para pendurar também não é mais zerado ao passar por peças sem furo.

## v1.7.1 — 24/12/2026

- **Foto 3D em destaque no começo do site** (pedido do Apio): o começo rápido ganha o bloco **"Foto 3D (relevo) — sua foto em escultura, sem luz atrás"** no topo, com **"Quero fazer um quadro 3D"** (160 mm) e o novo **"Quero fazer um chaveiro 3D"** (58 mm) em destaque visual; abaixo, o bloco "Litofania — com luz atrás" com chaveiro, quadrinho, bola de Natal e o novo **"Quero fazer uma luminária cilíndrica"**. Subir a foto e tocar no botão cai na peça pronta para ajustar e baixar.
- **Base das luminárias circulares em destaque**: nos tipos Luminária cilíndrica, Abajur, Globo e Curva, o painel de suporte vira **"Base da luminária"** com moldura de destaque e linguagem leiga ("com LED (padrão) / giratória / sem base"), em vez de "Suporte / base (opcional)" no fim do cartão. Padrões inalterados: a base redonda com LED continua escolhida por padrão na luminária cilíndrica.

## v1.7.0 — 24/12/2026

- **Novo tipo de peça: Luminária cilíndrica** (pedido do Apio): cilindro **aberto em cima** (sem tampa), foto enrolada nos 360° com a emenda atrás e **base redonda com LED já escolhida por padrão** (sulco de encaixe com folga ajustável, padrão 0,4 mm; canal para fita de LED; passagem de cabo). Diâmetro de 70 a 210 mm e altura de 60 a 220 mm (padrão Ø 120 × 140 mm), dentro da placa da P1S já contando brim e base. Foto ao redor em **Automático** (repete sem deformar), **1 vez** ou **2 vezes**; anéis de reforço no topo e na base opcionais. Espessuras 0,8–3,4 mm com a curva de luz Natural, preset Litofania P1S 0.12 (0,08 pelo interruptor do cartão 6), STL do cilindro e da base separados e **3MF em 2 placas** (cilindro + base; na base, trocar o processo para Suportes P1S 0.20). Ajustes entram no link de compartilhamento.
- **Preset de litofania sem diálogo no Bambu Studio**: preenchimento esparso muda de retilíneo 100% para **cúbico 99%** (com 999 paredes não há região esparsa; some o aviso/diálogo de substituição ao abrir o 3MF).

## v1.6.0 — 20/12/2026

### Site mais intuitivo (pedido do Apio)
- **Fluxo guiado em 4 passos** no topo (Foto → Peça → Ajustes → Baixar e imprimir), clicável, com passo atual acompanhando a rolagem e marca de concluído.
- **Começo rápido**: "Quero fazer um chaveiro / um quadrinho / uma bola de Natal" pré-configura tipo e tamanho e leva direto à foto.
- **Cartões de peça com ícone e explicação leiga**, agrupados em Litofania (luz atrás), Especiais e Foto 3D (relevo, sem luz).
- **Linguagem leiga**: "Branco da foto (espessura mínima)" e "Preto da foto (espessura máxima)", com microexplicações ("mais grosso = preto mais escuro contra a luz").
- **Ajustes avançados recolhíveis** (curva de luz, detalhe da malha, gama e suavização de fundo), fechados por padrão — o caminho feliz fica curto.
- **Resumo "Sua peça"** antes de baixar: miniatura, tipo, dimensões, estimativa de filamento e tempo, checklist de impressão em 3 itens e botão grande do 3MF pronto para a P1S.
- Acessibilidade/mobile: alvos de toque maiores, foco visível, sem rolagem horizontal no celular. Nenhuma função removida; padrões de espessura e presets iguais aos da v1.5.x.

## v1.6.1 — 20/12/2026

- **Extras de intuitividade**: quarto botão de começo rápido ("Quero fazer um quadro 3D", 160 mm) e barra de baixar fixa no celular (botão do projeto 3MF sempre à mão), iguais aos do espaço no Muse.

## v1.6.0 — 20/12/2026

- **Site mais intuitivo**: fluxo guiado em 4 passos, começo rápido (chaveiro/quadrinho/bola), cartões de peça com ícone e explicação simples, linguagem leiga nos controles, ajustes avançados recolhidos e resumo "Sua peça" antes de baixar.

## v1.5.1 — 20/12/2026

- **Texto inicial em largura total**: o parágrafo de apresentação no topo da página deixa de ficar numa coluna estreita à esquerda e passa a ocupar a página inteira, com o texto justificado (pedido do Apio).

## v1.5.0 — 19/12/2026

### Qualidade da litofania
Motivação: o primeiro chaveiro de litofania impresso saiu com camadas visíveis e a imagem estranha contra a luz do sol. Três causas atacadas:

- **Curva de luz (Beer-Lambert)** no cartão **3 — Tamanho e espessura**: a luz que atravessa o PLA cai exponencialmente com a espessura, então o mapeamento linear antigo lavava os meios-tons. A nova curva **Natural** (padrão) faz a espessura proporcional a −ln(transmissão alvo) e o cinza percebido contra a luz volta a ser linear na foto. A curva **Linear** (clássica) continua disponível. Vale para todos os tipos de litofania, incluindo as camadas CMYK, e entra no link de compartilhamento.
- **Espessuras das peças pequenas**: chaveiro, ímã e enfeite passam a 0,7–3,4 mm (antes 1,2/2,8/1,0 de mínima — grossas demais para luz forte). No ímã, a frente engrossa sozinha perto dos bolsos (bolso + 0,8 mm), sem furar a peça.
- **Gama tonal completa**: as peças grandes (plana, curva, quadro, CMYK, duplo) sobem a espessura máxima para 3,6 mm e abajur/bola/globo para 3,4 mm — pretos mais profundos e degradês mais longos contra a luz, com o relevo da frente mais legível mesmo sem luz atrás.
- **Preset Litofania P1S 0.08** (camada de 0,08 mm, primeira camada 0,2 mm, 999 paredes/100% sólido): vira o padrão das peças pequenas (chaveiro, ímã, enfeite e litofanias de até ~105 mm) no cartão 6, no 3MF embutido e nas estimativas de tempo — os degraus de camada somem da foto acesa. Um interruptor novo no cartão 6 (“Camada 0,08 também nas peças médias e grandes”) estende o 0,08 para qualquer peça. O ZIP de presets agora traz os 5 presets.
- **Detalhe da malha "Alta"** refinado: passo de 0,4 mm → **0,2 mm** (chaveiro, ímã e enfeite já abrem em Alta).
- **Sem pontinhos nem microfuros**: o ruído fino da foto (grão/JPEG) criava vértices isolados muito mais finos ou grossos que os vizinhos, que contra a luz viravam pontinhos e microfuros. A luminância ganha uma suavização leve extra no detalhe Alta e a grade de espessura passa por uma antiespícula (mistura com a média 3×3, mantendo o piso de parede de 0,8 mm) — some o ruído sem borrar os rostos.
- **Orientação**: chaveiro e enfeite de litofania agora imprimem **em pé** (STL e 3MF), com brim — deitados, a espessura virava degraus de camada e os tons bandavam contra a luz. Dicas e textos de orientação atualizados. (Foto 3D relevo continua deitada, como deve ser.)

### Observações
- A tira de calibração (0,8–4,0 mm) continua a referência para escolher mínima/máxima do seu filamento.
- Presets/3MFs validados estruturalmente; ainda não abertos num Bambu Studio real. A camada de 0,08 mm leva ~1,5× o tempo da de 0,12 mm nas peças pequenas.

## v1.4.0 — 19/12/2026

### Novidades
- **Família Foto 3D (relevo)** no cartão **5 — Tipo de peça**, ao lado das litofanias: a foto vira uma escultura em relevo sobre base sólida (claro sobe, escuro desce), para ver com a luz do ambiente — **sem luz atrás**. Imprime deitado, foto para cima, em qualquer cor de PLA.
  - **Quadro 3D**: largura 60–220 mm, moldura elevada em relevo com chanfro e sulco decorativo; **pé cavalete** separado (imprime deitado, o quadro encaixa no sulco), furo opcional para pendurar, texto na moldura e suportes de mesa, parede e base giratória.
  - **Quadrinho 3D**: largura 40–130 mm, moldura em relevo, furo opcional e suportes de mesa/parede.
  - **Chaveiro 3D**: largura 30–90 mm, aba reforçada com furo de 5 mm para a argola e cantos arredondados.
  - **Ímã 3D**: largura 40–160 mm, bolsos atrás para ímãs de neodímio (diâmetro/profundidade/quantidade ajustáveis; profundidade limitada para não furar a base, com aviso).
- **Controles do relevo** no cartão **3 — Tamanho e espessura** (substituem as espessuras da litofania nesses tipos): altura do relevo (0,6–4,0 mm), espessura da base (1,2–3,0 mm), suavização do relevo (0–6) e **inverter relevo**. Brilho/contraste/gama, recorte por rostos, texto na moldura, galeria de exemplos e link de compartilhamento funcionam nos tipos novos.
- **Prévia “Relevo”**: sombreamento da luz do ambiente sobre a altura da peça (a sombra desenha a imagem), com a aba “Contra a luz” renomeada nesses tipos; a prévia 3D mostra o relevo girando, inclusive montado no suporte.
- **Preset Relevo P1S 0.16** no cartão 6 (camada 0,16 mm, 3 paredes, 15% giroide, brim de 3 mm, sem suportes de impressão e sem ironing), com cabimento na placa da P1S, estimativas próprias (3 paredes + 15%) e 3MF deitado e posicionado — o Quadro 3D com cavalete vem em 2 placas. O ZIP de presets agora traz os 4 presets.
- Os sulcos dos suportes de mesa/parede/giratória usam a espessura real da peça de relevo (base + relevo + moldura, incluindo o texto em relevo).

### Observações
- O relevo nasce do brilho da foto — não é um escaneamento 3D de verdade. Fotos com bom contraste e rostos bem iluminados funcionam melhor; branco e cinza mostram o relevo melhor sob a luz.
- Malhas de relevo validadas como fechadas (sem arestas abertas) em 10 configurações; presets/3MFs validados estruturalmente, ainda não impressos num Bambu Studio real.
- Os 11 tipos de litofania, suportes, presets e ferramentas anteriores foram preservados.

## v1.3.0 — 19/12/2026

### Novidades
- **Quatro tipos novos de peça** no cartão **5 — Tipo de peça**:
  - **Bola de Natal**: esfera de litofania de Ø 60–100 mm com tampa, boss e argola superior para pendurar; abertura inferior para velinha LED ou módulo LED. Imprime em pé sobre o aro, com brim de 8 mm e sem suportes de impressão.
  - **Globo luminária**: esfera de Ø 100–160 mm com abertura inferior para LED, compatível com a base redonda e com a nova base giratória.
  - **Colorida CMYK**: separa a foto em quatro camadas empilháveis — Branco/K, Amarelo, Magenta e Ciano — com base e pinos de registro; inclui prévia simulada da cor contra a luz e exportação 3MF em 5 placas.
  - **Porta-retrato duplo giratório**: moldura para duas fotos costas com costas, painéis frente/verso e base com pivô de giro manual livre; a segunda foto é opcional (sem ela, o verso repete a foto principal).
- **Texto na moldura** (Plana, Quadro, Ímã e porta-retrato duplo): texto opcional em relevo ou gravado, com fonte vetorial embutida, posição inferior/superior e tamanho ajustável. A moldura é alargada automaticamente quando necessário para caber a fonte.
- **Recorte da foto** no cartão **1 — Foto**: botão **Recortar nos rostos** usando a detecção de rostos do navegador quando disponível, margem ajustável e recorte manual por margens (esquerda/direita/topo/base), com restauração da foto original.
- **Galeria de exemplos** no cartão 1: paisagem, retrato, animal e padrão gerados no próprio navegador, sem baixar imagens externas.
- **Fundo mais liso** no cartão **4 — Ajustes da imagem**: controle de suavização de áreas de fundo com baixa variação local e limiar de brilho para clarear o fundo. É uma aproximação sem inteligência artificial: funciona melhor em fundos simples e pode afetar áreas lisas do assunto.
- **Novas bases e opções de suporte**:
  - **Base giratória** para Plana, Quadro, Curva, Abajur e Globo: disco com bolso para rolamento 608 (22 × 7 × 8 mm), giro manual e furo central opcional para eixo de motor externo.
  - **Dimmer USB-C** nas bases de mesa, curva, redonda e quadrada: rebaixo para botão touch/dimmer, entalhe para conector USB-C e passagem de cabo.
  - **Compartimento de bateria** nas bases curva, redonda e quadrada: espaço inferior parametrizado para powerbank pequeno ou bateria 18650 com suporte, furo para interruptor e passagem de cabo.
- **Cartão 7 — Ferramentas**:
  - **Tira de calibração** imprimível com degraus de 0,8 a 4,0 mm numerados em relevo; depois de imprimir e testar contra a luz, o app salva a faixa escolhida no navegador e aplica como espessuras mínima/máxima sugeridas.
  - **Link de compartilhamento**: codifica os ajustes na URL (sem a foto), com botão para copiar e restauração automática ao abrir o link.
- O cartão **6 — Impressora e impressão** foi atualizado para os novos tipos e bases: cabimento na P1S, brim de 8 mm para esferas, filamentos CMYK, rolamento 608, estimativas e projetos 3MF em múltiplas placas quando necessário.

### Observações
- A detecção de rostos depende do navegador; quando não está disponível ou não encontra rostos, use o recorte manual.
- A cor CMYK depende dos filamentos reais (ciano, magenta, amarelo e branco) e da luz usada; a prévia é uma simulação aproximada.
- Pesos e tempos continuam estimados por volume e configurações típicas; confira no fatiador antes de imprimir.
- Os 7 tipos originais, os suportes anteriores e os presets P1S foram preservados.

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
