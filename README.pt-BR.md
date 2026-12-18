<h1 align="center">🧠 Jogo da Memória com PIC18F4520 </h1>

<p align="center">
  Um projeto interativo de jogo da memória desenvolvido com o microcontrolador <strong>PIC18F4520</strong>, usando <strong>MPLAB X IDE + XC8</strong> e simulado na <strong>placa McLab2 do PicSimLab</strong>.
</p>

<p align="center">
  <a href="README.md">🇺🇸 Read in English</a>
</p>

---

## Objetivo

Criar um jogo da memória eletrônico com:

- **LEDs coloridos**
- **Botões de entrada**
- **Display de 7 segmentos**
- **Músicas com buzzer**
- **Sensor LDR para iniciar o jogo**

---

## Plataforma e Ferramentas

- **Microcontrolador:** PIC18F4520
- **IDE:** MPLAB X IDE
- **Compilador:** XC8
- **Simulador:** PicSimLab – Placa McLab2

---

## Funcionamento do Jogo

### 1. Início
- O sistema fica em **modo de espera**.
- O jogo inicia **automaticamente** quando o **sensor LDR detectar pouca luz** (ex: cobrindo o sensor).

### 2. Rodada do Jogo
- O microcontrolador gera uma **sequência aleatória** de LEDs, aumentando a dificuldade a cada nível.
- O jogador deve **memorizar e repetir** a sequência com os **botões RB0 a RB3**:
  - 🟢 **RB0:** Verde
  - 🔴 **RB1:** Vermelho
  - 🔵 **RB2:** Azul
  - 🟡 **RB3:** Amarelo
- O sistema **valida a entrada** após cada botão pressionado.

### 3. Validação
- **Acertou:**
  - Nível aumenta
  - Display de 7 segmentos atualiza
  - Nova sequência mais longa
- **Errou:**
  - Toca som de erro no buzzer
  - Reinicia o jogo para o **nível 0**

### 4. Final do Jogo
- O jogo termina quando o jogador completa o **Nível 9** com sucesso.
- O jogo reinicia automaticamente para uma nova rodada.

---

## Componentes Utilizados

| Componente | Descrição |
| :--- | :--- |
| 🧠 **PIC18F4520** | Microcontrolador principal |
| 🟢🔴🔵🟡 **LEDs** | Saída visual (RD0 a RD3) |
| 🎮 **Botões (RB0–RB3)** | Entrada do jogador |
| 🔢 **Display 7 segmentos** | Mostra o nível/pontuação (0 a 9) |
| 🔊 **Buzzer** | Música de erro e vitória |
| 🎚️ **Potenciômetro** | Controle de volume do buzzer |
| 🌑 **Sensor LDR** | Gatilho de início com baixa luminosidade |

---

## Imagens e GIFs do Projeto

### Simulação no PicSimLab

*Elementos utilizados*  
![Início do jogo com LDR](JogoPIC18F4520/PicSimLab-1.png)

*Início do jogo ao cobrir o sensor LDR*  
![Sequência de LEDs - Nível 1](JogoPIC18F4520/PicSimLab-2.png)

*Sequência gerada até o nível 4*  
![Sequência de LEDs - Nível 2](JogoPIC18F4520/PicSimLab-3.png)

---

### Configurações do Projeto

*Conexão e uso do display para mostrar a pontuação*  
![Configuração do Display de 7 segmentos](JogoPIC18F4520/ConfiguraçõesDisplay7.png)

*LEDs conectados aos pinos RD0–RD3*  
![Configuração dos LEDs](JogoPIC18F4520/ConfiguraçõesLeds.png)

*Botões conectados aos pinos RB0–RB3*  
![Configuração dos Botões](JogoPIC18F4520/ConfiguraçõesBotões.png)

*Buzzer para som de erro e vitória*  
![Configuração do Buzzer](JogoPIC18F4520/ConfiguraçõesBuzzer.png)

*Volume do buzzer ajustado por potenciômetro*  
![Controle de volume com Potenciômetro](JogoPIC18F4520/ConfiguraçõesPotenciômetro.png)

*LDR utilizado para iniciar o jogo*  
![Sensor LDR como gatilho](JogoPIC18F4520/ConfiguraçõesLDR.png)

---

### Animações (GIFs)

*Visualização da placa*  
![Sequência de LEDs animada](JogoPIC18F4520/PicSimLab-4.gif)

*Display de 7 segmentos aumentando a pontuação após resposta correta*  
![Display atualizando pontuação](JogoPIC18F4520/PicSimLab-5.gif)

---

## Como executar

### Pré-requisitos
- [MPLAB X IDE](https://www.microchip.com/en-us/tools-resources/develop/mplab-x-ide) instalada
- [Compilador MPLAB XC8](https://www.microchip.com/en-us/tools-resources/develop/mplab-xc-compilers) instalado
- Simulador [PicSimLab](https://github.com/lcgamboa/picsimlab) instalado

### Passos
1. Clone esse repositório:
   ```bash
   git clone [https://github.com/CarolineGrizante/MemoryGame-PIC18F4520.git](https://github.com/CarolineGrizante/MemoryGame-PIC18F4520.git)
   ```
2. Entre na pasta do projeto:
   ```bash
   cd MemoryGame-PIC18F4520
   ```
3. Abra o projeto na **MPLAB X IDE** e compile usando o compilador **XC8** para gerar o arquivo `.hex`.
4. Abra o **PicSimLab**, selecione a placa **McLab2** com o microcontrolador **PIC18F4520**.
5. Carregue o arquivo `.hex` gerado (`File` → `Load Hex`) e cubra o sensor LDR para iniciar o jogo!

---

## 📄 Licença

Este projeto é de código aberto e está disponível sob a [Licença MIT](LICENSE).
