# BitDogLab — WiFi + OLED (C / Pico SDK)

Projeto em C para a placa **BitDogLab** (Raspberry Pi Pico W) que conecta a uma rede WiFi e exibe o status e o IP no display OLED SSD1306.

## O que aparece no display

| Etapa | OLED |
|---|---|
| Boot | `BitDogLab` / `Iniciando...` |
| Inicializando chip | `Init WiFi...` |
| Conectando | `Conectando...` / `Rede: <SSID>` / `JOINING 3s` |
| Sucesso | `WiFi OK!` / `<SSID>` / `192.168.x.x` |
| Falha de senha | `ERRO WiFi!` / `Erro: BADAUTH` |
| Sem rede | `ERRO WiFi!` / `Erro: NO NET` |
| Timeout | `Timeout!` / `Sem resposta` |

Quando conectado, o **LED verde da Pico W acende** e permanece aceso.

## Pinagem (BitDogLab)

| Função | GPIO |
|---|---|
| OLED SDA | GP14 |
| OLED SCL | GP15 |
| WiFi (CYW43) | interno |

O display usa o barramento **I2C1**, endereço `0x3C`.

## Estrutura do projeto

```
bitdoglab_wifi/
├── CMakeLists.txt          # build principal
├── main.c                  # lógica WiFi + OLED
├── lwipopts.h              # configuração do stack lwIP (obrigatório)
└── lib/
    └── ssd1306/
        ├── CMakeLists.txt  # lib estática
        ├── ssd1306.h
        └── ssd1306.c       # driver SSD1306 com fonte 5x8 embutida
```

## Pré-requisitos

- [pico-sdk 2.x](https://github.com/raspberrypi/pico-sdk) com submódulos inicializados
- `cmake`, `make` e `arm-none-eabi-gcc` no PATH
- Variável de ambiente `PICO_SDK_PATH` apontando para o SDK

### Instalar o pico-sdk com submódulos

```bash
git clone https://github.com/raspberrypi/pico-sdk.git ~/pico/pico-sdk
cd ~/pico/pico-sdk
git submodule update --init --recursive
export PICO_SDK_PATH=~/pico/pico-sdk
```

## Compilar

```bash
git clone https://github.com/<seu-usuario>/bitdoglab_wifi.git
cd bitdoglab_wifi

mkdir build && cd build
cmake ..
make -j4
```

O arquivo `bitdoglab_wifi.uf2` será gerado em `build/`.

## Gravar na placa

1. Segure o botão **BOOTSEL** da Pico W e conecte o USB
2. Ela aparece como drive `RPI-RP2`
3. Copie o `.uf2`:

```bash
cp build/bitdoglab_wifi.uf2 /media/$USER/RPI-RP2/
```

## Alterar rede WiFi

Edite as linhas no topo de `main.c`:

```c
#define WIFI_SSID      "NomeDaRede"
#define WIFI_PASSWORD  "SenhaDaRede"
```

## Notas técnicas

- Usa `pico_cyw43_arch_lwip_poll` — modo polling sem RTOS
- O `lwipopts.h` é **obrigatório** na raiz do projeto; sem ele o lwIP não compila
- O `PICO_BOARD pico_w` deve ser definido **antes** do `include(pico_sdk_import.cmake)` no CMakeLists
- Testado com pico-sdk **2.2.0** e BitDogLab v5.x

## Licença

MIT
