# Simuladores Interativos

Coleção de laboratórios que rodam direto no navegador — 3D, CPU, IA, eletrônica, história e jogos.
Sem instalação, sem build, sem dependências externas de CDN: cada app carrega tudo o que precisa do próprio repositório.

**Abrir a galeria:** <https://mjrovai.github.io/simuladores-interativos/> — tema claro/escuro e idioma PT/EN, seguindo a identidade visual de [mjrovai.com](https://mjrovai.com/).

## O que tem aqui

| Simulador | Tema | Rota |
|---|---|---|
| **FOG-MPM · Explorador 3D** | Míssil guiado por fibra óptica da Avibras, em 7 capítulos: anatomia com corte e raio-X, lançamento, jammer de RF, engajamento de 12 km com telemetria e vídeo do seeker | [`apps/fog-mpm-3d/`](apps/fog-mpm-3d/) |
| **V-2 / A4 · Modelo 3D** | Modelo procedural do míssil balístico de 1942, com 14 sistemas, corte seccional, vista explodida e exportação GLB | [`apps/v2-a4/`](apps/v2-a4/) |
| **Z80 Lab** | Dez lições de assembly Z80 com assembler, execução passo a passo e verificador de exercícios | [`apps/z80-lab/z80.html`](apps/z80-lab/z80.html) |
| **Apple 1 Lab** | Dez lições de 6502 no Apple 1, com Woz Monitor, tela, teclado e verificador | [`apps/apple1-lab/a1.html`](apps/apple1-lab/a1.html) |
| **Windows 95** | Boot com BIOS, desktop, menu Iniciar com barra lateral, janelas arrastáveis, Notepad, Paint e Minesweeper jogável, até a tela de desligar | [`apps/windows95/`](apps/windows95/) |
| **Macintosh 128K · 1984** | O gabinete original com chave de força: System Disk, Finder 1.0, MacPaint, Calculator, Note Pad, Puzzle e Alarm Clock em 1 bit | [`apps/mac1984/`](apps/mac1984/) |
| **Deep Learning Simulator** | Neurônio, ativações, forward e backprop com treino de XOR ao vivo; fronteira de decisão e curva de aprendizado. Bilíngue PT/EN | [`apps/deep-learning/`](apps/deep-learning/) |
| **Transformer Lab** | Um GPT de 198k parâmetros treinado do zero (PyTorch) e reimplementado em JS: atenção por camada/cabeça, distribuição do próximo token e geração — em inglês | [`apps/transformer-lab/`](apps/transformer-lab/) · [código](src/transformer-lab/) |
| **Preditor de LLM local** | Tokens/s, TTFT, memória e energia de 23 modelos e 12 quantizações em Apple Silicon | [`apps/llm-predictor/`](apps/llm-predictor/) |
| **Color Palette Generator** | Paletas com harmonia, trava de cores, contraste WCAG e exportação CSS/Tailwind/JSON/SVG (Next.js exportado) | [`apps/color-palette/`](apps/color-palette/) |
| **Polarização de Transistores** | Ponto de operação do BJT: reta de carga, métodos de polarização e calculadoras interativas | [`apps/polarizacao-transistores/`](apps/polarizacao-transistores/) |
| **Tetris** | O clássico em um arquivo, teclado e toque | [`apps/tetris/`](apps/tetris/) |
| **Paciência · Klondike** | Jogo de cartas com arrastar e soltar | [`apps/paciencia/`](apps/paciencia/) |
| **A Corrida Espacial · 1957–1975** | Globo com trinta missões de 1957 a 1975: linha do tempo arrastável, placar de recordes que muda de mãos, trajetória da missão selecionada e fotos históricas de domínio público | [`apps/space-race/`](apps/space-race/) |
| **Osciloscópio · Lissajous** | Modo X-Y com fósforo P1: frequências, fase, deriva e persistência; presets 1:1, 3:2 e 5:4 | [`apps/lissajous/`](apps/lissajous/) |
| **Pêndulo duplo** | Bancada com RK4 e dissipação de Rayleigh: arrastar massas, atrito de mancal ou ar, gêmeo e regimes de caos | [`apps/double-pendulum/`](apps/double-pendulum/) |
| **A História da IA · 1943–2026** | 53 marcos numa constelação em espiral: linha do tempo de 83 anos, grafo de linhagens que se acende, placar de “primeiros” por país e ficha com nota do marco | [`apps/ai-history/`](apps/ai-history/) |
| **Philips EE 20 · kit de montagem** | O kit EE 20 de 1966 em 22 circuitos sem solda: amplificador, rádio, órgão, alarme e teste de falhas, com diagrama, manual e inspeção de cada peça. Repositório próprio | [EE20-Simulator ↗](https://mjrovai.github.io/EE20-Simulator/sim/) |
| **Jules Verne Bot · RNN × Transformer** | GRU de 4,1 M contra transformer de 4,0 M, mesmo vocabulário e mesma base de texto: geração caractere por caractere e comparação de perda, rodando no navegador. Repositório próprio | [Jules_Verne ↗](https://mjrovai.github.io/Jules_Verne/) |
| **Motor Fault Bench** | Oito canais sintéticos de uma bancada de motor de 2,2 kW em 22 condições de falha, com MLP 54→128→64→22 diagnosticando em tempo real, espectros com marcadores de ordem e orçamento de memória no microcontrolador. Repositório próprio | [motor-fault-bench ↗](https://mjrovai.github.io/motor-fault-bench/demo/) |
| **14-Bis · Simulador de voo** | O primeiro voo homologado da Europa (1906) em modelo 3D fiel: anatomia da máquina, pilotagem com física real e replay dos recordes de 23/10 e 12/11 em Bagatelle. Em inglês | [`apps/14bis/`](apps/14bis/) |
| **Santos-Dumont · In Color** | A vida do Pai da Aviação em fotos colorizadas por IA (2019): linha do tempo, família de aeronaves, a ciência aberta da Demoiselle (páginas da *Popular Mechanics*, 1909), vídeo-tributo e o método de colorização com CNN. Companheira do 14-Bis, bilíngue PT/EN | [`apps/santos-dumont-in-color/`](apps/santos-dumont-in-color/) |
| **Nautilus · Vinte Mil Léguas** | O submarino do Capitão Nemo (1870) em 3D: casco pelo texto de Verne ou pelas ilustrações, pilotagem, raio-X, física de peso, empuxo e lastro (capítulo XIII) e as gravuras de Neuville e Riou. Parte do site do livro, bilíngue PT/EN. Repositório próprio | [Vinte-Mil-Leguas ↗](https://mjrovai.github.io/Vinte-Mil-Leguas/simulador/) |
| **A Columbiad · Da Terra à Lua** | O canhão de Júlio Verne (1865) em 3D com as medidas do texto: fundição, projétil em raio-X pelo texto ou pelas gravuras de Montaut, carregamento e o tiro até a órbita da Lua, com um laboratório do tiro e a comparação com a Apollo 11. Gerado pelo Claude Opus 5.5 sob a direção de Marcelo Rovai. Parte do site do livro, bilíngue PT/EN, com vídeo narrado. Repositório próprio | [Da-Terra-a-Lua ↗](https://mjrovai.github.io/Da-Terra-a-Lua/simulador/) |
| **Apollo 11 · a viagem de verdade** | Os oito dias da Apollo 11 em catorze atos, do lançamento ao resgate no Pacífico, com a mecânica orbital calculada a cada quadro, fotos de época da NASA, marcos clicáveis e narração na voz de Marcelo Rovai, em português e em inglês. Gerado localmente pelo Qwen4-35B-A3B e revisado e aprimorado pelo Claude Opus 5.5, sob a direção de Marcelo Rovai. Parte do site do livro, bilíngue PT/EN. Repositório próprio | [Da-Terra-a-Lua ↗](https://mjrovai.github.io/Da-Terra-a-Lua/apollo11/) |
| **Submerged · a física do submarino** | Cinco cenas animadas: empuxo e lastro, pressão, propulsão e arrasto, sonar e trim. Gerado em uma hora pelo agente Hermes com o Qwen3.8 27B local (Splash + DFlash2, num Mac M5 Max), sob a direção de Marcelo Rovai. Em inglês | [`apps/submarine-physics/`](apps/submarine-physics/) |

## Palestra "IA para Professores"

A pasta [`ia-para-professores/`](ia-para-professores/) reúne o material da palestra *Da cópia à curiosidade*: quatro protótipos (Ensine a Máquina, Próxima Palavra, Epidemia e Vacinação e Funções Trigonométricas) e os pedidos para copiar (tutor que pergunta, simulador da sua disciplina e um exemplo de ajuste). Os protótipos foram gerados pelo Claude Opus 5.5 sob a direção de Marcelo Rovai. Endereço: <https://mjrovai.github.io/simuladores-interativos/ia-para-professores/>

The English version of this material, for teachers anywhere, is in [`ai-for-teachers/`](ai-for-teachers/): Teach the Machine, Next Word, Epidemic and Vaccination, and Trigonometric Functions, with narrated videos. Generated by Claude Opus 5.5 under the direction of Marcelo Rovai. Address: <https://mjrovai.github.io/simuladores-interativos/ai-for-teachers/>

A página inicial é uma galeria com busca e filtros por tema. Cada card abre o simulador **em nova aba**, então a galeria continua disponível para escolher outro.

> `apps/color-palette/` é a única exceção ao "sem build": é um app **Next.js 15** publicado como **export estático**. O código-fonte vive fora deste repositório; aqui está o resultado de `next build` com `output: "export"` e `basePath: "/simuladores-interativos/apps/color-palette"`.

## Rodar localmente

A maioria dos apps é um único arquivo HTML e abre com duplo clique. **Cinco deles usam módulos ES e precisam de um servidor HTTP** (o navegador bloqueia `import` em `file://`):

```bash
cd apps/fog-mpm-3d && python3 -m http.server 8765   # ou: ./start.command
cd apps/v2-a4      && python3 -m http.server 8787   # ou: ./start.command
cd apps/14bis      && python3 -m http.server 8766   # ou: ./start.command
```

O mesmo vale para a galeria: `python3 -m http.server 8000` na raiz e acesse <http://127.0.0.1:8000/>.

## De onde vêm as versões

Vários simuladores existem em mais de uma versão, feitas por modelos diferentes (Fable, Qwen, Opus, GLM) e comparadas lado a lado antes de publicar. O repositório guarda sempre a versão escolhida; as alternativas ficam na pasta local `Simulators-HTML`, fora do repositório.

## Stack

- **HTML + CSS + JavaScript sem framework.** Nenhum passo de build.
- **Three.js r169** vendorizado (MIT) nos três apps 3D, com OrbitControls, RoomEnvironment e GLTFExporter.
- Fontes incluídas localmente nos apps 3D (Barlow Condensed, Inter, IBM Plex Mono); o 14-Bis usa fontes de sistema e texturas procedurais.
- Gráficos 2D em `<canvas>`: simulador de deep learning, labs de CPU, jogos.
- Tudo estático — funciona em GitHub Pages, em pendrive ou offline.

## Estrutura

```
index.html            galeria com busca e filtros (cards em nova aba)
assets/thumbs/        miniaturas dos cards
apps/<slug>/          um simulador por pasta (index.html quando é arquivo único)
src/color-palette/    código-fonte do app Next.js + build.sh que gera apps/color-palette/
```

Abrir a galeria por `file://` (duplo clique) funciona para os apps de arquivo único; ela mesma
detecta o protocolo, aponta os links para os `index.html` e avisa quais apps precisam de servidor.

### Adicionar um simulador novo

1. Crie `apps/meu-simulador/` e coloque o app (de preferência `index.html` + assets locais).
2. Copie um bloco `<a class="card">` em `index.html` e ajuste título, descrição, tags e caminho.
3. Commit e push: o GitHub Pages publica em cerca de um minuto.

## Escopo e honestidade intelectual

- Os dois apps 3D são **reconstruções ilustrativas** baseadas em fontes públicas e material promocional. Não são modelos de engenharia nem documento oficial.
- Massas, empuxos, alcances e dimensões seguem referências públicas com arredondamentos; onde as fontes divergem, os painéis sinalizam.
- Números de telemetria, trajetórias e distâncias nas cenas são esquemáticos e comprimidos para leitura.
- O material sobre a V-2 é estudo técnico e histórico; o projeto não celebra o regime nazista nem o emprego do artefato como arma.
- Os laboratórios de assembly (Z80, 6502) são emuladores didáticos: ensinam o conjunto de instruções, não reproduzem o hardware ciclo a ciclo.
- As fotos e o clipe de voo em **Santos-Dumont · In Color** e no **14-Bis** foram colorizados por IA em 2019 (CNN de Zhang–Isola–Efros, via OpenCV): as cores são uma interpretação do modelo, não um registro histórico. O vídeo-tributo completo está no [YouTube](https://youtu.be/CneKRDwZDK0) e o método no [tutorial do Hackster](https://www.hackster.io/mjrobot/colorizing-old-b-w-photos-and-videos-with-the-help-of-ai-761a85).
- A seção **Ciência aberta** da companheira reproduz páginas da *Popular Mechanics* (dez/1909, p. 842 — “Santos-Dumont Gives Aeroplane Patents to World”), documentando a doação das patentes da Demoiselle ao público — um gesto de ciência aberta que impulsionou a aviação. Fonte: [Internet Archive](https://archive.org/details/PopularMechanics1909).

## Licença e créditos

Código e textos deste repositório foram escritos para estudo e uso em aula. Three.js © three.js authors (MIT). As referências históricas e técnicas de cada app estão listadas no README da respectiva pasta.
