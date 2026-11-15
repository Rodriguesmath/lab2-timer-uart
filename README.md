# Inversor Senoidal via PWM Filtrado com Ajuste Dinâmico por UART em STM32

![Arquitetura](https://img.shields.io/badge/MCU-STM32F411%20%7C%20STM32F767%20%7C%20STM32H723-blue)
![Perifericos](https://img.shields.io/badge/PWM%2050%20kHz%20%2B%20UART-115200%20bps-orange)
![LUT](https://img.shields.io/badge/Senoide-128%20Pontos%20LUT-green)
![Padrao](https://img.shields.io/badge/Code%20Style-ASSERT%20%2F%20IFPB-informational)

**Formação em Sistemas Embarcados Virtus-CC — Curso 2: Introdução aos Microcontroladores de 32 bits (Bare-Metal)**  
**Prof. D.Sc. Rafael Bezerra Correia Lima**

> [!NOTE]
> **Padrão de Engenharia de Firmware:** A arquitetura modular em camadas, a nomenclatura tipada de identificadores (`AssertTypes.h`), o isolamento via *Board Support Package* (`Bsp`), o encapsulamento de estado e a documentação Doxygen seguem as diretrizes do **Laboratório ASSERT (IFPB)**.

---

## Sumário

1. [Visão Geral do Projeto](#1-visão-geral-do-projeto)
2. [Branches e Suporte Multi-Placa (F411, F767, H723)](#2-branches-e-suporte-multi-placa-f411-f767-h723)
3. [Arquitetura de Software e Diagramas do Sistema](#3-arquitetura-de-software-e-diagramas-do-sistema)
4. [Fundamentação Técnica: Síntese PWM, Filtro RC e THD](#4-fundamentação-técnica-síntese-pwm-filtro-rc-e-thd)
5. [Protocolo de Comandos UART (115200 bps, 8N1)](#5-protocolo-de-comandos-uart-115200-bps-8n1)
6. [Hardware e Pinagem de Conexão](#6-hardware-e-pinagem-de-conexão)
7. [Estrutura do Repositório](#7-estrutura-do-repositório)
8. [Como Rodar: Configuração, Compilação e Gravação](#8-como-rodar-configuração-compilação-e-gravação)
9. [Roteiro de Validação Física no Osciloscópio (FFT e THD)](#9-roteiro-de-validação-física-no-osciloscópio-fft-e-thd)

---

## 1. Visão Geral do Projeto

Este projeto implementa um **inversor de frequência senoidal** em tempo real capaz de sintetizar uma senoide pura a partir de um sinal **PWM de alta frequência (`50 kHz`)** gerado pelo `TIM1`, modulado por uma **Look-Up Table (LUT) de 128 pontos** acionada pelo timer de amostragem `TIM2` e reconstruído por um **filtro passa-baixas RC passivo**. A frequência da senoide de saída é ajustável dinamicamente (`1 Hz` a `300 Hz`) via comandos de texto recebidos por **UART com interrupção**.

### Principais Diferenciais Técnicos
- **Minimização Máxima de THD (Requisito Avançado):**
  - **Portadora PWM a `50 kHz`:** Desloca a componente da portadora para mais de $30\times$ acima da frequência de corte do filtro RC ($f_c \approx 1591\text{ Hz}$), garantindo atenuação superior a $30\text{ dB}$ já no estágio de 1ª ordem.
  - **LUT Senoidal de 128 Pontos (`dSINE_GENERATOR_TABLE_POINTS`):** Amostragem analítica de alta resolução espectral que reduz harmônicos de quantização.
  - **Topologia RC de 2ª Ordem Opcional:** Cascateamento de dois estágios $RC$ ($R_1 = 1\text{ k}\Omega, C_1 = 100\text{ nF}$ + $R_2 = 1\text{ k}\Omega, C_2 = 100\text{ nF}$), elevando a taxa de atenuação para **$40\text{ dB/década}$** e reduzindo o THD residual para **$< 0{,}5\%$** na análise FFT.
- **Interface Serial Não Bloqueante:** Recepção de comandos na `USART1` via interrupção (`HAL_UART_RxCpltCallback`), mantendo o *superloop* livre para o *heartbeat* e a síntese determinística em hardware.
- **Portabilidade Multi-Arquitetura (Cortex-M4 e Cortex-M7):** Código-fonte unificado compatível com **STM32F411CEU6**, **NUCLEO-F767ZI** e **STM32H723VGT6** via camada `Bsp`.

---

## 2. Branches e Suporte Multi-Placa (F411, F767, H723)

O repositório mantém **3 branches dedicadas por placa** (além da `main`), compartilhando a mesma base de código e selecionando as definições de hardware via diretivas de pré-processador em `Core/Inc/Bsp.h` e `Core/Inc/main.h` (`STM32F411xE`, `STM32F767xx`, `STM32H723xx`):

| Branch Git | Placa / Alvo | MCU / Arquitetura | Símbolo de Compilação | LED Heartbeat |
| :--- | :--- | :--- | :---: | :---: |
| `board/stm32f411ceu6` | **Black Pill V2.0** | `STM32F411CEU6` (Cortex-M4F) | `STM32F411xE` | `PC13` |
| `board/nucleo-f767zi` | **NUCLEO-F767ZI** | `STM32F767ZIT6` (Cortex-M7F) | `STM32F767xx` | `PB0` |
| `board/stm32h723vgt6` | **DevEBox / H723** | `STM32H723VGT6` (Cortex-M7F) | `STM32H723xx` | `PC13` |
| `main` | **Branch Principal** | Multi-Target (Default `F411`) | Configurável no IDE | Configurável |

### Alternando entre as Branches de Placa

```sh
# Para trabalhar/gravar na Black Pill (STM32F411CEU6)
git checkout board/stm32f411ceu6

# Para trabalhar/gravar na NUCLEO-F767ZI
git checkout board/nucleo-f767zi

# Para trabalhar/gravar na STM32H723VGT6
git checkout board/stm32h723vgt6
```

---

## 3. Arquitetura de Software e Diagramas do Sistema

### 3.1. Arquitetura em Camadas (Hardware Abstraction)

```mermaid
flowchart TD
    subgraph Camada_Aplicacao
        MAIN["main.c - Parser UART, Callbacks TIM2/USART1 e Heartbeat"]
    end

    subgraph Camada_Dominio
        SINE["SineGenerator.c / .h - LUT 128 Pontos e Controle de Frequencia"]
    end

    subgraph Camada_BSP
        BSP["Bsp.c / .h - TIM1 PWM 50 kHz, TIM2 Amostragem e USART1"]
    end

    subgraph Camada_HAL_CMSIS
        F4["STM32F4xx HAL - STM32F411xE"]
        F7["STM32F7xx HAL - STM32F767xx"]
        H7["STM32H7xx HAL - STM32H723xx"]
    end

    MAIN --> SINE
    MAIN --> BSP
    SINE --> BSP
    BSP --> F4
    BSP --> F7
    BSP --> H7
```

### 3.2. Pipeline de Síntese Senoidal e Reconstrução Analógica

```mermaid
flowchart LR
    TIM2["TIM2 Update IRQ (128 x f_out)"] --> STEP["SineGenerator_Step()"]
    STEP --> LUT["Look-Up Table (128 pontos)"]
    LUT --> CCR["Bsp_PwmSetCompare() -> TIM1_CH1 (PA8 @ 50 kHz)"]
    CCR --> RC1["Estagio RC 1 (1 kOhm + 100 nF)"]
    RC1 --> RC2["Estagio RC 2 Opcional (1 kOhm + 100 nF)"]
    RC2 --> VOUT["Senoide Pura V_out (THD < 0,5%)"]
```

### 3.3. Fluxo de Controle Assíncrono (UART + Timers)

```mermaid
flowchart TD
    BOOT["Bsp_Init() + SineGenerator_Init()"] --> BANNER["Envia Banner UART + Inicia Rx IT"]
    BANNER --> LOOP["Superloop: Bsp_LedToggle() + HAL_Delay(500 ms)"]
    LOOP --> LOOP

    IRQ_UART["HAL_UART_RxCpltCallback (USART1)"] --> EOL{"Recebeu CR/LF?"}
    EOL -- "Nao" --> BUF["Armazena em cmdBuffer"]
    EOL -- "Sim" --> PARSE["Process_UartCommand(): FREQ / STATUS / HELP"]
    PARSE --> SETF["SineGenerator_SetFrequency() -> Ajusta ARR do TIM2"]
```

---

## 4. Fundamentação Técnica: Síntese PWM, Filtro RC e THD

- **Frequência de Amostragem do `TIM2`:** Para gerar uma senoide de frequência $f_{\text{out}}$ com $N = 128$ amostras por ciclo, a taxa de atualização do `TIM2` é:

$$
f_{\text{sample}} = 128 \times f_{\text{out}}
$$

- **Frequência de Corte do Filtro Passa-Baixas RC ($R = 1\text{ k}\Omega, C = 100\text{ nF}$):**

$$
f_c = \frac{1}{2\pi R C} = \frac{1}{2\pi \times 1000 \times 100 \times 10^{-9}} \approx 1591{,}5\text{ Hz}
$$

- **Faixa Operacional:** O firmware valida comandos entre `1 Hz` (`dSINE_GENERATOR_MIN_FREQ_HZ`) e `300 Hz` (`dSINE_GENERATOR_MAX_FREQ_HZ`), mantendo a fundamental bem abaixo de $f_c$ enquanto rejeita a portadora de `50 kHz`.
- **Distorção Harmônica Total (THD):**

$$
\text{THD} = \frac{\sqrt{V_2^2 + V_3^2 + \dots + V_n^2}}{V_1} \times 100\%
$$

---

## 5. Protocolo de Comandos UART (`115200 bps`, 8N1)

Abra um terminal serial (PuTTY, Minicom, CuteCom ou Serial Monitor do STM32CubeIDE) em **`115200 bps`, 8-N-1**:

| Comando | Descrição | Exemplo |
| :--- | :--- | :--- |
| `FREQ <hertz>` | Ajusta a frequência da senoide (`1` a `300 Hz`) | `FREQ 60` / `FREQ 120` |
| `STATUS` | Retorna a frequência configurada e $f_c$ do filtro RC | `STATUS` |
| `HELP` | Exibe a lista de comandos disponíveis | `HELP` |

---

## 6. Hardware e Pinagem de Conexão

| Sinal / Função | Black Pill (`F411`) | `STM32H723` | `NUCLEO-F767ZI` | Conexão Externa |
| :--- | :---: | :---: | :---: | :--- |
| **PWM (`TIM1_CH1` / 50 kHz)** | `PA8` | `PA8` | `PA8` | Entrada do resistor $R_1 = 1{,}0\text{ k}\Omega$ |
| **UART TX (`115200 bps`)** | `PA9` | `PA9` | `PD8` / `PA9` (ST-Link VCP) | RX do conversor USB-Serial |
| **UART RX (`115200 bps`)** | `PA10` | `PA10` | `PD9` / `PA10` (ST-Link VCP) | TX do conversor USB-Serial |
| **LED Heartbeat** | `PC13` | `PC13` | `PB0` | Indicador de ciclo de execução (`500 ms`) |
| **GND** | `GND` | `GND` | `GND` | Terra comum do conversor e osciloscópio |
| **Saída do Filtro ($V_{\text{out}}$)** | — | — | — | Ponta de prova do osciloscópio após o capacitor |

### Diagrama Esquemático do Circuito
![Esquemático do Filtro RC](Docs/esquematico_circuito.png)

> Versão vetorial para impressão/inspeção: [Docs/Esquematico_Placa2_Filtro_RC_PWM.pdf](Docs/Esquematico_Placa2_Filtro_RC_PWM.pdf)

---

## 7. Estrutura do Repositório

```text
lab2-timer-uart/
├── Core/
│   ├── Inc/
│   │   ├── AssertTypes.h             # Tipos padronizados de largura fixa (u8, u16, u32, bool)
│   │   ├── Bsp.h                     # Interface BSP (TIM1 PWM, TIM2 sample, USART1 e LED)
│   │   ├── SineGenerator.h           # API do sintetizador senoidal e faixa de frequencia
│   │   ├── main.h                    # Definicoes de pinos e prototipo Error_Handler
│   │   ├── stm32f4xx_hal_conf.h      # Configuracao HAL para STM32F4
│   │   └── stm32h7xx_hal_conf.h      # Configuracao HAL para STM32H7
│   └── Src/
│       ├── Bsp.c                     # Configuracao de Clock, TIM1, TIM2, USART1 e GPIOs
│       ├── SineGenerator.c           # Tabela senoidal de 128 pontos e atualizacao de duty
│       └── main.c                    # Parser de comandos UART e callbacks de interrupcao
├── Docs/
│   ├── esquematico_circuito.png      # Esquematico do filtro passa-baixas RC
│   └── Esquematico_Placa2_Filtro_RC_PWM.pdf
├── lab2-timer-uart.ioc               # Projeto STM32CubeMX
└── README.md
```

---

## 8. Como Rodar: Configuração, Compilação e Gravação

### 8.1. Pré-requisitos
- **STM32CubeIDE** (ou toolchain `arm-none-eabi-gcc` + drivers CMSIS/HAL da família alvo).
- Gravador **ST-Link** e conversor USB-Serial (ou ST-Link VCP na NUCLEO-F767ZI).
- Filtro RC montado em protoboard ($R = 1\text{ k}\Omega$, $C = 100\text{ nF}$ por estágio).

### 8.2. Compilação e Gravação
1. Importe o projeto no **STM32CubeIDE** (ou utilize `lab2-timer-uart.ioc` para gerar a base HAL da placa selecionada).
2. Compile o projeto para o alvo correspondente (`STM32F411xE`, `STM32F767xx` ou `STM32H723xx`).
3. Grave o firmware via ST-Link e conecte o terminal serial em `115200 bps`.

---

## 9. Roteiro de Validação Física no Osciloscópio (FFT e THD)

1. **Conexão:** Conecte a ponta de prova do osciloscópio na saída do capacitor do filtro RC e a garra de terra no `GND`.
2. **Frequência Inicial (`60 Hz`):** No terminal serial, envie `FREQ 60` e confirme a resposta `[OK] Frequencia ajustada para 60 Hz.`
3. **Inspeção Temporal:** Ajuste a base de tempo para `5 ms/div` e verifique a forma de onda senoidal limpa em `60 Hz`.
4. **Análise Espectral (FFT):** Ative a função **FFT** do osciloscópio com janela *Hanning* ou *Flattop* para observar a fundamental em `60 Hz` e a atenuação da portadora em `50 kHz`.
5. **Cálculo de THD:** Calcule a Distorção Harmônica Total a partir das amplitudes dos harmônicos medidos.
6. **Teste Dinâmico:** Envie `FREQ 120` e `FREQ 200` (ou `STATUS` para conferir o estado) e repita a verificação no osciloscópio.
