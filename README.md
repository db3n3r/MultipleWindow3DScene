<p align="center">
  <a href="https://github.com/db3n3r/MultipleWindow3DScene">
    <img src="https://readme-typing-svg.herokuapp.com/?color=5a457d&size=35&center=true&vCenter=true&width=1000&lines=MultiplasJanelas3D" alt="MultiplasJanelas3D">
  </a>
</p>

<p align="center">
  <img alt="Three.js" src="https://img.shields.io/badge/threejs-black?style=for-the-badge&logo=three.js&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E">
  <img alt="HTML5" src="https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white">
  <img alt="WebGL 2" src="https://img.shields.io/badge/webgl_2-%23990000.svg?style=for-the-badge&logo=webgl&logoColor=white">
</p>

<p align="center">
  <img width="100%" src="https://github.com/user-attachments/assets/5b0aad52-9628-4cdd-9321-2db44ad43cce" alt="Duas janelas do navegador, cada uma com um orbe, ligadas por um tentáculo de partículas">
</p>

Cada janela do navegador ganha um orbe de partículas. Abra duas e eles se ligam: os filamentos de um atravessam a tela e formam o núcleo do outro.



## ✨ Características

- **Janelas sincronizadas:** a imagem continua de uma janela para a outra, como se todas mostrassem o mesmo mundo.
- **Física em tempo real:** ao arrastar rápido, a casca do orbe estica e volta balançando.
- **Encaixe:** com uma janela sobre a outra, um orbe entra no outro.
- **Névoa:** ao fechar uma das janelas, a ponte se desfaz e volta para o orbe que ficou.
- **Quatro cores:** a terceira e a quarta janela trazem os orbes azul e âmbar, e a ligação vira uma corrente.
- **Qualidade automática:** se a placa de vídeo não acompanha, o número de partículas diminui sozinho.

## 🚀 Como executar

É um arquivo só, sem instalação e sem servidor.

1. Clone o repositório, ou baixe apenas o [`index.html`](index.html):

   ```bash
   git clone https://github.com/db3n3r/MultipleWindow3DScene.git
   ```

2. Abra o `index.html` em duas **janelas** do navegador, não em duas abas.
3. Arraste uma janela em volta da outra.

## 🧠 Como funciona

- **Sem servidor.** Cada janela grava no `localStorage` a posição, o tamanho e a cor do próprio orbe, e lê os dados das outras. Um registro que para de ser atualizado perde a validade, então uma janela que travou some da cena.
- **Um mundo só.** Todas as janelas desenham a mesma cena, medida em pixels da tela. Cada uma mostra o recorte que corresponde ao lugar onde está.
- **Um milhão de partículas por orbe.** A física roda na placa de vídeo. A cada quadro, um shader decide onde cada partícula deveria estar (casca, ponte ou núcleo) e uma mola a puxa até lá. O balanço ao arrastar e a névoa ao fechar nascem dessa mola.
- **O mesmo desenho em todo lugar.** As janelas dividem o mesmo relógio e as mesmas partículas iniciais, então chegam aos mesmos filamentos sem precisar trocar a posição de cada ponto.

## 🎛️ Personalizar

Os ajustes ficam no bloco `AJUSTES`, no começo do script:

| Ajuste | Valor | O que muda |
|---|---|---|
| `ORBES` | 4 cores | cor, tamanho e filamentos do orbe de cada janela |
| `BRILHO` | `0.50` | luz geral dos orbes |
| `LUZ_CENTRO` | `1.5` | luz do núcleo |
| `GLOW` | `0.10` | halo em volta das partes claras |
| `NITIDEZ` | `2.5` | definição dos filamentos |
| `VELOCIDADE` | `3.5` | ritmo dos filamentos da casca |
| `TENTACULO` | `1.0` | segundos até os filamentos alcançarem o outro orbe |
| `FORMACAO` | `3.0` | segundos para o núcleo se formar |
| `NUCLEO_INICIAL` | `0.40` | tamanho com que o núcleo surge (1 = tamanho final) |
| `RAIO_TELA` | `0.121` | raio do orbe em relação à largura do monitor |
| `PARTICULAS_ALT` | `1024` | linhas de 1024 partículas por orbe; diminua para deixar mais leve |

## 🛠 Tecnologias

- **Linguagens:** HTML5, JavaScript e GLSL
- **Biblioteca gráfica:** [Three.js](https://threejs.org) (v0.160.0)
- **Cena:** `OrthographicCamera`, `Points`, `RawShaderMaterial` e `WebGLMultipleRenderTargets`
- **Pós-processamento:** `EffectComposer`, `RenderPass`, `UnrealBloomPass` e um `ShaderPass` próprio

## 📋 Requisitos

- Navegador com WebGL 2 e aceleração de hardware ativada. Testado no Chrome, no Windows.
- Conexão com a internet, porque o Three.js é carregado do unpkg.
- Todas as janelas no mesmo navegador e no mesmo perfil.

Em uma RTX 4060, duas janelas rodam com folga acima de 60 quadros por segundo.

**Limitação conhecida:** com o DevTools encaixado embaixo da página, a posição vertical daquela janela fica errada. Abra o DevTools em janela separada.

## ⭐ Apoie o projeto

Se este experimento inspirou você ou ajudou nos seus estudos de WebGL, considere deixar uma **estrela** no repositório. Isso dá visibilidade ao projeto e incentiva novos experimentos em 3D.

[![Gráfico de estrelas do repositório](https://api.star-history.com/chart?repos=db3n3r/multiplewindow3dscene&type=date&legend=bottom-right)](https://www.star-history.com/?repos=db3n3r%2Fmultiplewindow3dscene&type=date&legend=bottom-right)

## 📝 Licença

Distribuído sob a licença [MIT](LICENSE). Sinta-se à vontade para usar o código em estudos e portfólios ou fazer um *fork*.

## 🙌 Créditos

Inspirado na demo de janelas entrelaçadas de [Bjørn Staal](https://github.com/bgstaal/multipleWindow3dScene). O código deste projeto foi escrito do zero, e a referência visual foi [este vídeo](https://www.youtube.com/watch?v=4LwHH3r2qNY).

Feito por [David Bener](https://davidbener.com).
