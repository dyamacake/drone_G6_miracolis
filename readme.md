# 🚁 Drone Defense: G6 X-Input Edition

Um jogo de defesa aérea 2D completo, desenvolvido em um **único arquivo HTML** utilizando HTML5 Canvas, JavaScript puro (Vanilla JS) e Web Audio API. Sem dependências externas, sem imagens ou arquivos de áudio externos. Tudo é gerado proceduralmente em tempo real.
![alt text](image.png)

## 🎮 Sobre o Jogo
Você controla um drone de defesa em um mundo com escala dinâmica. Seu objetivo é proteger o espaço aéreo destruindo ou capturando drones inimigos que cruzam a tela. Gerencie sua munição, utilize a Base de Reabastecimento, configure sistemas automatizados e conte com a ajuda de um Robô Atirador (HunterBot) com IA inteligente.

## ✨ Principais Funcionalidades

### 🌍 Mundo e Física
- **Escala Dinâmica:** Ajuste o tamanho do mundo de 100m a 10.000m em tempo real.
- **Física Realista:** Aceleração, inércia, atrito e velocidade máxima de 140 km/h.
- **Movimentação 360°:** O drone acelera na direção para a qual está apontado.

### 🤖 Sistemas Automatizados e IA
- **HunterBot (Robô Atirador):** Um drone aliado com IA de 3 estados (Patrulha, Caça e Retorno) que caça inimigos dentro de uma área configurável.
- **Tiro Automático:** Dispara quando inimigos entram em um cone de 30° à frente do drone.
- **Rede Automática:** Dispara redes de captura em alvos próximos.
- **Desvio Automático:** Desvia suavemente de inimigos que se aproximam.
- **Auto-Retorno:** Leva o drone automaticamente para a Base (Botão B) ou para o Centro (Botão Y).

### ⚔️ Combate e Mecânicas
- **Tiro Convencional:** Munição infinita, projéteis rápidos.
- **Rede de Captura:** Munição limitada. Captura inimigos intactos (pontuação dupla) com animação de rede caindo do céu.
- **Base de Reabastecimento:** Localizada à direita. Colida com ela para recarregar as redes instantaneamente.
- **Game Over:** Colisão com inimigo resulta em explosão e tela de reinício.

### 🎛️ Controles e Customização
- **Suporte Nativo a Gamepad:** Otimizado para controle **G6 (X-input)** via USB ou Wireless 2.4G.
- **Fallback de Teclado:** Totalmente jogável com WASD/Setas + Teclas de ação.
- **Remapeamento Completo:** Menu de configurações para reatribuir qualquer botão do controle ou tecla do teclado.
- **Persistência:** Todas as configurações (mapeamento, volume, escalas, toggles) são salvas no `localStorage`.

### 🔊 Áudio Procedural (Web Audio API)
- Sons gerados matematicamente em tempo real (sem arquivos `.mp3` ou `.wav`).
- Inclui: Tiro metálico, whoosh de rede, explosões, captura alegre, bip de recarga, apito de desconexão e som de reconexão.

## 🕹️ Controles Padrão

| Ação | Gamepad (X-Input) | Teclado (Fallback) |
| :--- | :--- | :--- |
| **Subir / Descer** | Stick Direito (Eixo Y) | W / S ou ↑ / ↓ |
| **Girar Esq / Dir** | Stick Direito (Eixo X) | A / D ou ← / → |
| **Acelerar Frente / Trás**| Stick Esquerdo (Eixo Y) | Q / E |
| **Atirar** | Gatilho RT ou Botão A | Espaço |
| **Disparar Rede** | Gatilho LT ou Botão X | Shift |
| **Ir para a Base** | Botão B | B |
| **Ir para o Centro** | Botão Y | C |

## 🚀 Como Jogar
1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` em qualquer navegador moderno (Chrome, Firefox, Edge).
3. Conecte seu controle G6 (ou use o teclado).
4. Clique na tela uma vez para inicializar o contexto de áudio.
5. Divirta-se!

## 🛠️ Tecnologias Utilizadas
- **HTML5 Canvas API** (Renderização 2D, gradientes, partículas)
- **Web Audio API** (Osciladores, nós de ganho, buffers de ruído)
- **Gamepad API** (Polling em tempo real, deadzone, detecção de desconexão)
- **Vanilla JavaScript (ES6+)** (Classes, `requestAnimationFrame`, `localStorage`)

## 📝 Licença
Este projeto é open-source e está disponível sob a licença MIT. Sinta-se livre para modificar, estudar e distribuir.

---
*Desenvolvido com ❤️ e JavaScript puro.*