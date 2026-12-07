# Painel Serial — P1 / P2 / Vazão — pacote r19

## Revisões
| Pacote | Painel (`index.html`) | ESP32 | G491 (U12) | G431 (U13) |
|---|---|---|---|---|
| r19 | r16 | r1 | r2 | r2 |
| r18 | r16 | r1 | r2 | r2 |
| r17 | r15* | r1 | r2 | r2 |
| r16 | r15 | r1 | r2 | r2 |
| r15 | r15 | r1 | r1 | r1 |

r19: projetos STM32 também em CMake (formato do STM32CubeMX), para abrir e depurar no STM32CubeIDE 2.x. O código do firmware não mudou.

r18: painel r16 (tratamento de "sem leitura", que já estava no r16/r17 sem a revisão ter sido incrementada — corrigido aqui; o * na tabela marca isso).

r17: projetos completos dos dois STM32 (HAL da ST, startup, linker script, Makefile), já compilados: os `.hex` estão em `firmware/stm32/binarios`, prontos para o STM32CubeProgrammer. Sem MX.

r16: firmware dos dois STM32 com todos os pinos configurados conforme o esquemático Insuflador_rev0, clock pelo cristal de 40 MHz (150 MHz) e SP160 em 80 inH2O com filtro de 50 Hz.

Painel com 3 manômetros (Pressão P1, Pressão P2, Vazão) que lê os dados do insuflador pela USB do PC.

```
Placa do insuflador (STM32) --UART 115200--> ESP32 NodeMCU (GPIO16/RX2)
ESP32 NodeMCU (USB / UART0)  --115200-------> PC (Chrome ou Edge, Web Serial)
```

## Arquivos
- `index.html` — painel (manômetros em Canvas, Web Serial, alarme)
- `manifest.json`, `sw.js`, `icon.svg` — permitem instalar como app no Chrome/Edge
- `firmware/esp32_ponte_serial/esp32_ponte_serial.ino` — ponte UART2 → USB (Arduino IDE ou PlatformIO)
- `firmware/stm32/` — projetos completos e `.hex` prontos dos dois STM32

## Arquitetura (placa Insuflador rev0, só os 2 SP160 montados)

```
SP160 A4 --I2C1--> G491 (U12) <--USART2 (PB4)-- G431 (U13) <--I2C1-- SP160 A5
                       |                         (P2: 0x5A | int16 LE 0,1 mmHg | XOR)
                       +--UART4 PC10 -> J19 pino 3 --> ESP32 GPIO16 --USB--> PC
P1 = SP160 A4 (G491)   P2 = SP160 A5 (G431)   Vazão = 0 (sem sensor por enquanto)
```

## Protocolo do painel (8 bytes, igual nos dois trechos)

| Byte | Conteúdo | Formato |
|---|---|---|
| 0 | `0xA5` | sincronismo |
| 1–2 | P1 | int16 little-endian, 0,1 mmHg (253 = 25,3 mmHg) |
| 3–4 | P2 | int16 little-endian, 0,1 mmHg |
| 5–6 | Vazão | uint16 little-endian, 0,1 L/min |
| 7 | checksum | XOR dos bytes 1 a 6 |

P1 ou P2 = `0x7FFF` significa **sem leitura** (sensor sem resposta, link do G431 parado ou zeragem em andamento). O manômetro mostra "SEM LEITURA" e o visor "--.-".

Exemplo: P1 = 25,3, P2 = 12,0, Vazão = 30,5 → `A5 FD 00 78 00 31 01 B5`

O G491 manda a 50 Hz; os SP160 são lidos a 100 Hz.

## Ligações (placa Insuflador rev0, conector J19 "ESP32 / MOTHERBOARD")

| J19 | Sinal na placa | Liga no NodeMCU |
|---|---|---|
| 1 | +3V3 | **não ligar** (o ESP32 é alimentado pela USB) |
| 2 | GND (via ferrite E8) | GND |
| 3 | TX4 — PC10 do U12 (G491), TTL 3,3 V, via R118 1k | GPIO16 (RX2) |
| 4 | RX4 — PC11 do U12, via R119 1k | GPIO17 (TX2) — opcional |
| 5 | RS-232 TX (MAX3232, ±5 V) | **nunca ligar** |
| 6 | RS-232 RX | **nunca ligar** |

- Deixar **JP4 e JP5 abertos** (com eles fechados a UART4 também vai para o MAX3232).
- USB do NodeMCU → PC.
- **Não usar a USART2 (PB3/PB4)**: é o link entre o G491 (U12) e o G431 (U13).

## Painel
- Abrir o `index.html` no **Chrome ou Edge do computador** (funciona direto do arquivo, `file://`, ou pelo GitHub Pages). Firefox e Safari não têm Web Serial.
- Clicar em **Conectar** e escolher a porta COM do ESP32 (CP210x ou CH340).
- Ao abrir, os ponteiros fazem o autoteste de 3 s.
- Status: *Ao vivo · N Hz* (quadros válidos por segundo), *Conectado · sem dados* (nenhum quadro em 1 s) ou *Desconectado*.
- **Alarme:** P1 ou P2 acima de 100 mmHg → faixa vermelha piscando no topo, o manômetro afetado pisca e o PC bipa. O botão **Silenciar** corta só o som. O alarme desliga quando a pressão volta para 99 mmHg ou menos. O ponteiro para no fundo de escala, mas o visor digital mostra o valor real (por exemplo, 112,4).

## Teste sem o insuflador
No `esp32_ponte_serial.ino`, mude `#define MODO_SIMULADO 0` para `1` e grave. O ESP32 passa a gerar dados de teste a 50 Hz, e P1 sobe até 110 mmHg para disparar o alarme.

## STM32 — projetos completos (`firmware/stm32/`)

```
firmware/stm32/
  binarios/insuflador_g491.hex / .bin   -> U12 (STM32G491RET6), grava pelo J8
  binarios/insuflador_g431.hex / .bin   -> U13 (STM32G431K8T6), grava pelo J12
  insuflador_g491/   projeto completo (Makefile, Core/, Drivers/, linker .ld)
  insuflador_g431/   projeto completo
```

Cada projeto traz o `main.c` r2, o HAL e o CMSIS oficiais da ST, o startup, o linker script e o `stm32g4xx_hal_conf.h` com `HSE_VALUE = 40 MHz` (cristal ECS-400). Não usa o MX. Compilados com arm-none-eabi-gcc 15.2, sem nenhum aviso:

| | Flash | RAM |
|---|---|---|
| G491 | 10,7 kB de 512 kB | 3,0 kB de 96 kB |
| G431 | 9,5 kB de 64 kB | 2,8 kB de 22 kB |

### Gravar (STM32CubeProgrammer)
Conector J8 (G491) e J12 (G431): pino 1 = NRST, 2 = SWDIO, 3 e 4 = GND, 6 = SWCLK, 7 e 8 = 3V3 (via JP1/JP2).

Pela interface: ST-LINK, Mode = **Under reset**, Connect, Open file (`.hex`), Download.

Pela linha de comando (Windows, pasta padrão de instalação):
```
cd "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin"
STM32_Programmer_CLI.exe -c port=SWD mode=UR -w "C:\caminho\firmware\stm32\binarios\insuflador_g491.hex" -v -rst
STM32_Programmer_CLI.exe -c port=SWD mode=UR -w "C:\caminho\firmware\stm32\binarios\insuflador_g431.hex" -v -rst
```
(troque `C:\caminho` pela pasta onde você descompactou o zip; um comando por vez, com o ST-LINK no conector certo)

### Abrir no STM32CubeIDE 2.2 (editar e depurar)
Cada projeto traz `CMakeLists.txt`, `CMakePresets.json` (Debug/Release) e `cmake/gcc-arm-none-eabi.cmake`, no mesmo formato que o STM32CubeMX gera para CMake. Não precisa do MX.
1. *File > Import...*, procurar por **CMake** e escolher a importação de projeto CMake existente (o nome exato do item muda entre versões da 2.x).
2. Apontar para a pasta `firmware/stm32/insuflador_g491` (depois repetir para `insuflador_g431`).
3. *Build* no preset Debug. A saída fica em `build/Debug/` (`.elf`, `.hex`, `.bin`).
4. Para depurar: *Debug As > STM32 C/C++ Application*, com ST-LINK (GDB server), no J8 (G491) ou J12 (G431).

Testado aqui com CMake 3.28 + Ninja + arm-none-eabi-gcc 15.2: Debug e Release compilam sem avisos.

### Recompilar pela linha de comando (alternativa ao CubeIDE)
Com CMake (precisa do cmake, do ninja e do arm-none-eabi-gcc no PATH):
```
cd firmware/stm32/insuflador_g491
cmake --preset Release
cmake --build --preset Release
```
Saída em `build/Release/insuflador_g491.hex`.

Ou com Makefile (precisa do make e do arm-none-eabi-gcc no PATH):
```
cd firmware/stm32/insuflador_g491
make clean
make
```
Saída em `build/insuflador_g491.hex`.

### Comportamento
Clock: cristal de 40 MHz → PLL 150 MHz. Se o cristal não partir em 20 ms, o firmware segue em HSI 16 MHz. O LED mostra qual: **LD1/LD2 piscando a 1 Hz = cristal, 4 Hz = HSI**. Os dois piscando confirma que os dois processadores estão rodando.

Estado dos atuadores (só teste de sensores):
- G491: válvulas (PB0/PB1/PB2), PVQ33_ENABLE (PC13), aquecedor (PB5) e exaustor (PA12) em 0. CS do MAX22216 (PA4) em 1 (inativo).
- G431: **EMERGÊNCIA (PB5) em 1**, o mesmo nível que o pull-up R60 dá sem firmware. Com ela ativa, as válvulas de entrada e saída ficam bloqueadas (U1/U3) e a de escape é comandada (U2). PVQ33_ENABLE (PB6) em 0.
- G491: o WDI (PC1) do MAX6369 é alternado desde antes do clock. Pelo SET2=1, SET1=0, SET0=0, o timeout mínimo é 100 ms.

SP160:
- Na partida, cada MCU espera 50 ms, escreve Mode = 0x89 (80 inH2O, filtro 50 Hz) e Rate = 0x00 (automático, 100 Hz), espera 70 ms e mede o zero durante 1 s. **O tubo precisa estar aberto para a atmosfera ao ligar.**
- **A escrita I2C (2 bytes: Mode, Rate) não está descrita no datasheet que consultei.** Segue a mesma ordem do SPI. Se a escrita for recusada (NACK), o firmware usa a faixa padrão de 160 inH2O. Mesmo com ACK, confira na bancada com uma pressão conhecida: se a leitura sair com a metade do valor esperado, a faixa não mudou. Nesse caso, use `#define SP160_CONFIGURAR 0` no `main.c` e recompile.

## Observações do esquemático (Insuflador_rev0)
- **Exaustor sem MCU:** o driver do exaustor (U21, MCP1416) está na rede `PWM_EXAUSTOR_474`, que só vai ao TP11 e ao R83. O PA12 do G491 está na `PWM_EXAUSTOR_491`, que não tem mais nada ligado. Do jeito que está, nenhum processador comanda o exaustor.
- **PA3/PA4 do G431 soltos:** estão nas redes `ADC_V5500_474` e `ADC_RATIO_474`, que só têm o próprio pino. Os sinais reais estão em `ADC_V5500_491`/`ADC_RATIO_491` (só no G491).
- **TP11** tem o texto "PWM_AQUECEDOR", mas está na rede do exaustor (o do aquecedor é o TP15).
- Os três pontos parecem sobras do rótulo `_474` de quando o principal era G474.
