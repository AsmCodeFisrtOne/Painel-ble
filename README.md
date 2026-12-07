# Painel Serial — P1 / P2 / Vazão (r15)

Painel com 3 manômetros (Pressão P1, Pressão P2, Vazão) que lê os dados do insuflador pela USB do PC.

```
Placa do insuflador (STM32) --UART 115200--> ESP32 NodeMCU (GPIO16/RX2)
ESP32 NodeMCU (USB / UART0)  --115200-------> PC (Chrome ou Edge, Web Serial)
```

## Arquivos
- `index.html` — painel (manômetros em Canvas, Web Serial, alarme)
- `manifest.json`, `sw.js`, `icon.svg` — permitem instalar como app no Chrome/Edge
- `firmware/esp32_ponte_serial/esp32_ponte_serial.ino` — ponte UART2 → USB (Arduino IDE ou PlatformIO)
- `firmware/stm32_envio/painel_serial.c/.h` — rotina de envio no STM32 (HAL)

## Protocolo (8 bytes, igual nos dois trechos)

| Byte | Conteúdo | Formato |
|---|---|---|
| 0 | `0xA5` | sincronismo |
| 1–2 | P1 | int16 little-endian, 0,1 mmHg (253 = 25,3 mmHg) |
| 3–4 | P2 | int16 little-endian, 0,1 mmHg |
| 5–6 | Vazão | uint16 little-endian, 0,1 L/min |
| 7 | checksum | XOR dos bytes 1 a 6 |

Exemplo: P1 = 25,3, P2 = 12,0, Vazão = 30,5 → `A5 FD 00 78 00 31 01 B5`

Taxa sugerida: 50 Hz (400 bytes/s, folga enorme em 115200).

## Ligações
- STM32 TX → GPIO16 (RX2) do ESP32
- GND do insuflador → GND do ESP32 (obrigatório)
- Os dois são 3,3 V: ligação direta, sem conversor de nível
- USB do NodeMCU → PC

## Painel
- Abrir o `index.html` no **Chrome ou Edge do computador** (funciona direto do arquivo, `file://`, ou pelo GitHub Pages). Firefox e Safari não têm Web Serial.
- Clicar em **Conectar** e escolher a porta COM do ESP32 (CP210x ou CH340).
- Ao abrir, os ponteiros fazem o autoteste de 3 s.
- Status: *Ao vivo · N Hz* (quadros válidos por segundo), *Conectado · sem dados* (nenhum quadro em 1 s) ou *Desconectado*.
- **Alarme:** P1 ou P2 acima de 100 mmHg → faixa vermelha piscando no topo, o manômetro afetado pisca e o PC bipa. O botão **Silenciar** corta só o som. O alarme desliga quando a pressão volta para 99 mmHg ou menos. O ponteiro para no fundo de escala, mas o visor digital mostra o valor real (por exemplo, 112,4).

## Teste sem o insuflador
No `esp32_ponte_serial.ino`, mude `#define MODO_SIMULADO 0` para `1` e grave. O ESP32 passa a gerar dados de teste a 50 Hz, e P1 sobe até 110 mmHg para disparar o alarme.

## STM32
1. No CubeMX, habilite a UART escolhida em 115200 8N1 **com interrupção global (NVIC)**.
2. Copie `painel_serial.c` e `painel_serial.h` para `Core/Src` e `Core/Inc`.
3. No `main.c`:
```c
#include "painel_serial.h"
...
PainelSerial_Init(&huart2);             /* depois do MX_USART2_UART_Init() */
...
PainelSerial_Enviar(p1, p2, vazao);     /* a cada 20 ms */
```
