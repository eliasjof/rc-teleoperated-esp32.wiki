# Bem-vindos ao projeto rc-teleoperated-esp32!

## Módulos

### Módulo 1: Driver para acionamento dos motores (substituto da placa do joystick)

Módulo acoplado no joystick do robô RC, de maneira que possa ser selecionado o modo teleoperação via computador externo ou via joystick.

### Módulo 2: Sensor de Cor

Módulo utilizado para identificar um marcador de cor pré-definida no solo, por exemplo, para indicar o alvo a ser alcançado, enviando essa informação para o computador remoto.

### Módulo 3: ESP32-CAM + servo motor

Módulo utilizado para enviar as imagens coletadas pela câmera (ESP32-CAM) e acionar um servo motor de maneira remota, permitindo mudar o ângulo de visão da câmera.

### Módulo 4: Ultrassom

Módulo composto por 4 ultrassons, posicionados à frente do robô, de maneira a enviar informações de distância dos obstáculos para o computador remoto.

### Módulo 6: LCD + LEDs

Módulo composto por um LCD e alguns LEDs, que podem ser acionados via computador remoto. Este módulo permite a visualização de informações no próprio robô.

### Módulo 7: Eletrônica + Bateria

Módulo composto pelos reguladores de tensão e conectores para alimentação de todos os outros módulos. Além disso, é responsável por fornecer o nível de bateria para o computador remoto e para o LCD.

## Estruturas mecânicas

Para mais detalhes dos projetos das peças mecânicas desenvolvidas, clique aqui.