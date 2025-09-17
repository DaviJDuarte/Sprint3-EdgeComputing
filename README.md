- Jéssica Flauzino - RM562973
- Davi Duarte – RM 566316
- Kauã Carvalho – RM 566371
- Leonardo Lopes – RM 561349
- Matheus Brasil – RM 561456

# Projeto: Monitoramento IoT com ESP32 e ThingSpeak

## Descrição do Projeto

Este projeto implementa um sistema de monitoramento IoT utilizando um microcontrolador ESP32. O sistema lê dados de um sensor MPU6050 (acelerômetro de 3 eixos, giroscópio e temperatura) e de um potenciômetro. Esses dados são então transmitidos via Wi-Fi para a plataforma ThingSpeak para registro e visualização de dados em tempo real. O potenciômetro é usado para simular uma entrada variável, como uma frequência cardíaca ou controle de velocidade.

## Arquitetura Proposta

O sistema é composto por sensores, um microcontrolador para processamento e conectividade, e uma plataforma em nuvem para armazenamento e visualização de dados.

### Explicação

1.  **Sensores**:
    *   Um módulo **MPU6050** mede a aceleração nos eixos X, Y e Z, bem como a temperatura ambiente. Ele se comunica com o ESP32 através do protocolo I2C.
    *   Um **potenciômetro** fornece uma tensão analógica variável, que é lida pelo Conversor Analógico-Digital (ADC) do ESP32. Este valor é então mapeado para uma faixa desejada (por exemplo, 0-180).

2.  **Microcontrolador (ESP32)**:
    *   O ESP32 é o núcleo do projeto. Ele lê os dados tanto do MPU6050 quanto do potenciômetro.
    *   Ele utiliza seu módulo Wi-Fi integrado para se conectar a uma rede sem fio.
    *   Ele formata os dados coletados em uma requisição HTTP GET e os envia para a API do ThingSpeak.

3.  **Plataforma em Nuvem (ThingSpeak)**:
    *   O ThingSpeak recebe os dados enviados pelo ESP32.
    *   Os dados são armazenados em um canal, onde cada dado (por exemplo, aceleração X, temperatura) é atribuído a um campo específico.
    *   A plataforma fornece ferramentas para visualizar os dados em tempo real através de gráficos e painéis.

## Recursos Necessários

### Hardware
*   Placa de desenvolvimento ESP32 (ex: ESP32 DevKitC V4)
*   Módulo acelerômetro e giroscópio MPU6050
*   Potenciômetro (ex: 10kΩ)
*   Protoboard e fios jumper

### Software e Serviços
*   Arduino IDE ou PlatformIO com suporte para a placa ESP32.
*   Uma conta no ThingSpeak.
*   Uma rede Wi-Fi com acesso à internet.
*   Bibliotecas Arduino necessárias:
    *   `Adafruit_MPU6050`
    *   `Adafruit_Sensor`

## Instruções de Uso

1.  **Montagem do Hardware**: Conecte os componentes da seguinte forma:
    *   **Potenciômetro**:
        *   VCC -> 3.3V no ESP32
        *   GND -> GND no ESP32
        *   SIG -> GPIO 34 no ESP32
    *   **MPU6050**:
        *   VCC -> 3.3V no ESP32
        *   GND -> GND no ESP32
        *   SCL -> GPIO 22 no ESP32
        *   SDA -> GPIO 21 no ESP32

2.  **Configuração do ThingSpeak**:
    *   Faça login na sua conta ThingSpeak.
    *   Crie um novo canal.
    *   Habilite cinco campos nas configurações do canal para armazenar:
        *   Campo 1: Aceleração X
        *   Campo 2: Aceleração Y
        *   Campo 3: Aceleração Z
        *   Campo 4: Temperatura
        *   Campo 5: Velocidade/Valor do Potenciômetro
    *   Vá para a aba `API Keys` e copie sua `Write API Key`.

3.  **Configuração do Código**:
    *   Abra o arquivo `main.ino` na Arduino IDE.
    *   Atualize as seguintes linhas com suas credenciais de rede e a chave da API do ThingSpeak:
        ```cpp
        const char* ssid = "SEU_SSID_WIFI";       // Nome da sua rede Wi-Fi
        const char* password = "SUA_SENHA_WIFI"; // Senha da sua rede Wi-Fi
        const char* apiKey = "SUA_API_KEY_THINGSPEAK"; // Sua Write API Key do ThingSpeak
        ```

4.  **Carregar e Executar**:
    *   Selecione sua placa ESP32 e a porta COM correta na Arduino IDE.
    *   Carregue o código para o ESP32.
    *   Abra o Monitor Serial com uma taxa de `115200` para ver o status da conexão e as leituras dos sensores.
    *   Uma vez conectado, o dispositivo começará a enviar dados para o seu canal ThingSpeak a cada 2.5 segundos. Você pode visualizar os dados na aba `Private View` do seu canal.