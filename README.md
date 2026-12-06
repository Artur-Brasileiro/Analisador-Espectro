# Analisador de Espectro de Áudio

Um analisador de áudio de bolso: um ESP32-S3 escuta o som por um microfone digital, separa
as frequências e desenha o espectro numa telinha OLED, em tempo real. É como ver a "forma"
do som: uma voz grave sobe as barras da esquerda, um apito agudo sobe as da direita.

<p align="center">
  <img src="docs/foto.webp" width="560" alt="ESP32-S3 numa protoboard ligado a um microfone INMP441 e a uma tela OLED de 0,96 polegada que mostra o espectro do som, com marcas de 0, 1k e 2k na parte de baixo">
</p>

**Vídeo funcionando:** [youtu.be/9tUq1hGooeE](https://youtu.be/9tUq1hGooeE) ·
**Mais projetos:** [arturbrasileiro.com.br/hardware](https://arturbrasileiro.com.br/hardware)

| | |
|---|---|
| **Placa** | ESP32-S3 DevKit |
| **Microfone** | INMP441 (digital, I2S) |
| **Tela** | OLED 0,96" 128 × 64, controlador SSD1306 (I2C) |
| **Processamento** | FFT de 512 amostras, janela de Hamming, 8000 amostras por segundo |

## Como funciona

1. **Ouvir:** o microfone INMP441 já entrega o som em números (I2S), sem precisar de
   amplificador. O ESP32 junta 512 amostras de cada vez.
2. **Separar as frequências:** a FFT (Transformada Rápida de Fourier) faz com o som o que
   um prisma faz com a luz: separa a mistura nas "cores" que a formam, do grave ao agudo.
3. **Desenhar:** cada faixa de frequência vira uma barra na tela, com a escala em dB. O
   LED no GPIO 17 acende enquanto o som está sendo lido.

O ciclo inteiro (ler, calcular e desenhar) leva cerca de 80 ms, então a tela se atualiza
umas 12 vezes por segundo.

## Ligações

| INMP441 | ESP32-S3 |
|---|---|
| WS | GPIO 10 |
| SD | GPIO 11 |
| SCK | GPIO 12 |
| L/R | GND (canal esquerdo) |
| VDD | 3,3 V |
| GND | GND |

| OLED SSD1306 | ESP32-S3 |
|---|---|
| SDA / SCL | pinos I2C padrão da placa |
| VCC | 3,3 V |
| GND | GND |

LED opcional: GPIO 17 (com resistor) até o GND.

## Como gravar na placa

1. Instale a [Arduino IDE](https://www.arduino.cc/en/software) e o pacote de placas
   **esp32** (Espressif) pelo Gerenciador de Placas.
2. Instale as bibliotecas **U8g2** e **arduinoFFT** pelo Gerenciador de Bibliotecas.
3. Abra `ESP32_AudioFFT_S3.ino`. A IDE abre junto os outros três arquivos `.ino`, que
   são abas do mesmo programa.
4. Escolha a placa **ESP32S3 Dev Module**, a porta, e clique em **Carregar**.
5. Para calibrar, toque um tom conhecido perto do microfone (por exemplo em
   [onlinetonegenerator.com](https://onlinetonegenerator.com/)) e veja a barra subir no
   lugar certo.

## Estrutura

```
Analisador-Espectro/
├── ESP32_AudioFFT_S3.ino   # programa principal: setup() e loop()
├── MicrophoneIn.ino        # configuração do I2S e leitura do microfone
├── FFT.ino                 # janela de Hamming e FFT
├── SpectrumDisplay.ino     # desenho do espectro na tela OLED
└── docs/foto.webp          # foto do circuito
```

## Créditos

O código parte do analisador de espectro publicado pelo blog
[Radio Pliers](http://radiopench.blog96.fc2.com/blog-entry-1184.html) (2022), adaptado
para o ESP32 e para áudio mono por Sergei Grichine. A configuração do microfone segue os
exemplos do [ThatProject](https://github.com/0015/ThatProject). Aqui ele foi ajustado
para o ESP32-S3 e para os pinos acima.
