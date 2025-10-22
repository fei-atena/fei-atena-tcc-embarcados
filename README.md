# Projeto Robô Humanoide Teleoperado Atena (TCC)

## Visão Geral
Este projeto detalha o desenvolvimento e validação do Atena, um robô humanoide teleoperado construído sobre a plataforma open-source InMoov. O objetivo central é replicar, em tempo real, os movimentos dos membros superiores (braços, antebraços e mãos) de um operador humano.

O sistema utiliza visão computacional (MediaPipe e câmera ZED) para capturar e interpretar marcos de referência corporais e gestos do operador. Os dados são processados e transmitidos via MQTT para o sistema de controle do robô, gerenciado pelo ROS2 (Robot Operating System 2).

### Principais Características
- Sistema de teleoperação gestual de baixo custo
- Arquitetura modular e acessível
- Pipeline completo de tradução de movimentos humanos para comandos robóticos

## Arquitetura do Sistema

O sistema é distribuído em duas máquinas:

### Windows (Visão Computacional)
1. **Sistema de Visão** ([Repositório](https://github.com/fei-atena/fei-atena-tcc-visao-computacional))
   - Captura movimentos via câmera ZED e MediaPipe
   - Rastreia 34 pontos corporais
   - Monitora estado das mãos
   - Exporta dados para JSON

2. **Comunicação Publisher** ([Repositório](https://github.com/fei-atena/fei-atena-tcc-comunicacao-windows))
   - Lê dados da visão
   - Publica em tópico MQTT

### Linux (ROS2)
1. **Comunicação Subscriber** ([Repositório](https://github.com/fei-atena/fei-atena-tcc-comunicacao-linux))
   - Recebe dados MQTT
   - Salva em JSON local

2. **Sistema de Controle ROS2** ([Repositório](https://github.com/fei-atena/fei-atena-tcc))
   - Processa dados recebidos
   - Controla atuadores do robô

## Fluxo de Dados

1. **Captura (Windows)**
   - `json_export.py`: Rastreia operador e gera `bodies.json`
   - `mqtt_publisher.py`: Envia dados para broker MQTT

2. **Processamento (Linux)**
   - Broker MQTT recebe dados
   - `mqtt_subscriber.py`: Salva em `recebido.json`
   - Nós ROS2 processam e controlam robô

## Componentes Detalhados

### 1. Visão Computacional
- **Tecnologias**: ZED SDK, MediaPipe, Python
- **Funcionalidades**:
  - Rastreamento de 34 pontos corporais
  - Detecção de estado das mãos
  - Cálculo de orientação das articulações
- **Saída**: Arquivo `bodies.json`/`data.json`

### 2. Sistema ROS2
- **Pacotes**: `communication_pkg`, `controller_pkg`
- **Nós Principais**:
  - `processamento_node`: Processa dados do JSON
  - `hand_controller`: Controla mão esquerda (Dynamixel)
  - `pca_hand_controller`: Controla mão direita (PCA9685)

### 3. Tópicos ROS2
- Estados das Mãos:
  - `/right/hand_joint` (Bool)
  - `/left/hand_joint` (Bool)
- Ângulos das Juntas:
  - `/left/shoulder_pitch` (Int32)
  - `/left/shoulder_roll` (Int32)
  - `/left/shoulder_yaw` (Int32)
  - `/left/elbow_pitch` (Int32)
  - (Equivalentes para lado direito)

## Requisitos do Sistema
- Windows: Python, ZED SDK, MediaPipe, paho-mqtt
- Linux: ROS2 Humble, Python, paho-mqtt
- Hardware: Câmera ZED, Motores Dynamixel, PCA9685

## Instalação e Configuração

Consulte os READMEs específicos em cada repositório para instruções detalhadas de instalação e configuração:
1. [Visão Computacional](https://github.com/fei-atena/fei-atena-tcc-visao-computacional)
2. [Comunicação Windows](https://github.com/fei-atena/fei-atena-tcc-comunicacao-windows)
3. [Comunicação Linux](https://github.com/fei-atena/fei-atena-tcc-comunicacao-linux)
4. [Sistema ROS2](https://github.com/fei-atena/fei-atena-tcc)
