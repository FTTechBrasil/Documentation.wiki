## Visão Geral

O **FT Edge Compute** é um dispositivo de computação de borda robusto e versátil, projetado especificamente para aplicações da Indústria 4.0 e Internet das Coisas Industrial (IIoT). Ele integra processamento local de dados, conectividade nativa e alta capacidade de expansão modular em um gabinete industrial IP65 de alumínio, garantindo operação confiável em ambientes desafiadores. Com suporte a sistemas operacionais Linux e um vasto ecossistema de comunicação, o FT Edge Compute é a solução ideal para gateways IIoT, telemetria remota, monitoramento e automação industrial.

## Vídeo de Apresentação

Assista ao vídeo para ver o FT Edge Compute em ação e entender suas principais funcionalidades e casos de uso.

[![FTTech — Edge Compute](https://img.youtube.com/vi/AUFiYagPdAU/0.jpg)](https://www.youtube.com/watch?v=AUFiYagPdAU)

## Principais Destaques

*  **Computação de Borda Avançada:** Processamento e análise de dados *on-device* para minimizar latência e volume de dados na rede, com armazenamento local robusto para persistência.
*  **Conectividade Nativa Abrangente:** Múltiplas interfaces padrão: Ethernet, Wi-Fi e Bluetooth Low Energy (BLE), facilitando a integração em diversas infraestruturas de rede.
*  **Ethernet Gigabit:** Suporte a 10/100/1000 Mb/s (IEEE 802.3u/ab) para alta taxa de transferência e compatibilidade com redes Gigabit.
*  **Extensibilidade Modular:** Até dois *slots* MikroBUS e dois *slots* mPCIe permitem personalização com uma vasta gama de módulos para requisitos específicos.
*  **Ecossistema de Comunicação Industrial:** Suporte a RS485/RS232 (Modbus RTU), 4-20 mA, LTE, LTE-M, NB-IoT, GSM, XBee, Zigbee e LoRaWAN via módulos de expansão.
*  **Gerenciamento de Energia Flexível:** Alimentado por 12 VDC (fonte vendida separadamente), oferece opções de Smart Power para operação via AC (110/220 VAC), PoE, energia solar e baterias, garantindo operação contínua e eficiente.
*  **Design Industrial Robusto:** Gabinete de alumínio IP65 com dissipação térmica passiva, ideal para ambientes industriais severos, sem necessidade de ventiladores.
*  **Ambiente de Software Aberto:** Execução de Linux permite o uso de múltiplos *frameworks* e *stacks* de IIoT, oferecendo liberdade para desenvolvimento e implantação de aplicações personalizadas.

## Especificações Técnicas Detalhadas

### Processamento e Sistema
*   **CPU/SoC:** Baseado em um módulo de computação embarcado com processador Broadcom BCM2711, quad-core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz. Adequado para workloads de gateway, telemetria e análise de dados.
*   **Sistema Operacional:** Linux headless, com suporte robusto a serviços e tecnologias de contêineres.
*   **Desempenho:** Varia conforme a variante específica do módulo de computação embarcado.

### Memória e Armazenamento
*   **RAM:** Opções de 1GB, 2GB, 4GB ou 8GB LPDDR4-3200 SDRAM com ECC (Error-Correcting Code), conforme a variante.
*   **Armazenamento Interno:** eMMC de 8 GB, 16 GB ou 32 GB, ou sem eMMC, dependendo da variante.
*   **Expansão de Armazenamento:** Slot dedicado para cartão microSD, facilitando o aumento de capacidade e/ou recuperação do sistema.

### Rede e Comunicações (Nativas)
*   **Ethernet:** 10/100/1000 Mb/s (Gigabit Ethernet), compatível com padrões IEEE 802.3u/ab.
*   **Wi-Fi:** Suporte a bandas de 2,4 GHz e 5,0 GHz, em conformidade com IEEE 802.11 b/g/n/ac.
*   **Bluetooth:** Versão 5.0 com Bluetooth Low Energy (BLE).

### Expansões e Conectividade Avançada
*   **Slots MikroBUS:** Até 2 slots por unidade.
    *   **Interfaces Industriais:** RS485/RS232 (com suporte a Modbus RTU), 4-20 mA e CAN.
    *   **I/O:** Entradas/saídas analógicas e digitais, condicionamento de sinal, sensores diversos.
    *   **Outros:** Ethernet adicional, periféricos especializados.
*   **Slots mPCIe:** Até 2 slots por unidade.
    *   **Modems:** LTE, LTE-M, NB-IoT, GSM, XBee, Zigbee, LoRaWAN para conectividade celular e LPWAN.
    *   **Armazenamento:** Opções para armazenamento adicional de alta velocidade.
    *   **Aceleradores:** Módulos para aceleração de hardware (ex: inferência de IA) ou processamento dedicado.

### Recursos de Dados e Tempo
*   **Datalogger:** Capacidade de armazenamento local de dados para registro contínuo.
*   **RTC (Real-Time Clock):** Relógio de tempo real integrado para timestamps precisos e confiáveis, mesmo em caso de perda de energia.

### Alimentação e Energia
*   **Tensão de Entrada:** 12 VDC.
*   **Fonte de Alimentação:** Vendida separadamente.
*   **Consumo Mínimo Típico:** Aproximadamente 3W em descanso e 8W em operação, variando conforme a variante e os periféricos conectados.
*   **Opções de Smart Power:**
    *   Módulos para entrada 110/220 VAC.
    *   Suporte a PoE (Power over Ethernet) com módulo externo.
    *   Operação eficiente com painéis solares e baterias (chumbo-ácido ou Li-ion).
    *   Funcionalidades de hibernação e corte de alimentação para maximizar a autonomia.

### Mecânicas e Ambientais
*   **Gabinete:** Alumínio robusto com dissipador de calor integrado.
*   **Grau de Proteção:** IP65 (proteção total contra poeira e jatos de água).
*   **Dimensões (L x A x C):** 120 mm x 71,3 mm x 140 mm.
*   **Temperatura de Operação:** –20ºC a 75ºC.

## Software e Aplicações

O FT Edge Compute, rodando Linux, é uma plataforma versátil para:
*   **Gateways IIoT:** Coleta, filtragem, agregação e buffering de dados antes do envio para a nuvem.
*   **Telemetria Remota:** Monitoramento de ativos em locais de difícil acesso com conectividade celular ou LPWAN.
*   **Monitoramento e Automação Industrial:** Integração com sensores e atuadores para controle de processos.
*   **Controle e Supervisão:** Acionamento de motores e bombas via atuadores externos, com suporte a relés Click Boards.
*   **Edge Analytics:** Processamento local de dados para insights imediatos e otimização de operações.
*   **Desenvolvimento Flexível:** Suporte a diversas linguagens de programação (Python, Go, C/C++) e ambientes como Node-RED para prototipagem rápida.

## Conteúdo e Itens Inclusos

*   Unidade FT EDGE COMPUTE.
*   **Nota:** A fonte 12 VDC é vendida separadamente. Demais acessórios podem variar conforme a configuração escolhida.

## Notas Importantes

*   As especificações de CPU, RAM e eMMC são dependentes da variante do módulo de computação utilizado.
*   A disponibilidade de I/Os expostos e as faixas ambientais podem ser influenciadas pelos módulos adicionais instalados.
*   O consumo energético varia com a configuração de hardware e periféricos conectados.

## Referências e Mais Informações

*   **Página do Produto:** [https://www.fttech.com.br/edge-compute/](https://www.fttech.com.br/edge-compute/)  

---