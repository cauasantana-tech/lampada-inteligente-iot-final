# Sistema de Lâmpada Inteligente IoT

## Visão Geral do Projeto
[cite_start]Este projeto consiste no desenvolvimento de um sistema de lâmpada inteligente utilizando o microcontrolador ESP32[cite: 18, 22]. [cite_start]A lâmpada é capaz de variar a sua cor, além de responder automaticamente a condições ambientais de temperatura e luminosidade[cite: 22]. [cite_start]O sistema pode ser controlado localmente e monitorado remotamente através de uma integração em nuvem[cite: 18].

[cite_start]Este repositório atende à Etapa 03 da avaliação de Práticas Integradas: Camada de Aplicação do SENAI CIMATEC[cite: 2, 4, 136].

## Materiais Utilizados
* [cite_start]1x Placa ESP32 [cite: 13]
* [cite_start]1x Sensor de Temperatura [cite: 13]
* [cite_start]1x Fotorresistor (Sensor de luz) [cite: 13]
* [cite_start]1x Potenciômetro [cite: 13]
* [cite_start]1x Botão [cite: 13]
* [cite_start]1x Buzzer [cite: 13]
* [cite_start]1x LED RGB [cite: 13]

## 1. Como montar o projeto
[cite_start]A montagem física do circuito em laboratório exige a conexão dos componentes aos pinos do ESP32 conforme o esquemático abaixo[cite: 41, 53, 144]:

* Sensor de Temperatura (Sinal Analógico): Pino 34
* Fotorresistor / LDR (Sinal Analógico com divisor de tensão): Pino 35
* Potenciômetro (Sinal Analógico): Pino 32
* Botão de Controle (Sinal Digital com Pull-Up): Pino 14
* Buzzer (Sinal Digital): Pino 12
* LED RGB - Terminal Vermelho (PWM): Pino 25
* LED RGB - Terminal Verde (PWM): Pino 26
* LED RGB - Terminal Azul (PWM): Pino 27

[cite_start]Observação: O botão foi configurado via interrupção externa (hardware) para ligar e desligar o sistema instantaneamente[cite: 90].

## 2. Descrição do Banco de Dados e Dashboards
[cite_start]O backend foi configurado para receber as leituras dos sensores via API e registrá-las em um banco de dados[cite: 112, 113]. 

* [cite_start]**Banco de Dados:** Os dados de temperatura, luminosidade e estado do botão são enviados pelo ESP32 e armazenados com um timestamp para garantir o registro temporal das leituras[cite: 122]. 
* [cite_start]**Painel de Controle:** Utilizando o Arduino IoT Cloud, foram construídos dashboards que exibem gráficos em tempo real de temperatura, luminosidade, indicadores de cores do LED e o estado atual do botão[cite: 125, 127, 129, 131, 133]. [cite_start]O painel permite o envio de comandos diretos para o hardware[cite: 26].

## 3. Como rodar o backend
[cite_start]Para inicializar a API que conecta o ESP32 ao banco de dados, execute as instruções no terminal[cite: 111, 145]:

1. Abra o terminal e navegue até a pasta do backend.
2. Instale as dependências do projeto com o comando: `npm install`
3. Inicie o servidor local executando: `node index.js`
4. O console exibirá a porta onde a API está ativa aguardando as requisições do ESP32.

## 4. Como consultar dados salvos
[cite_start]Os dados persistidos pelo sistema podem ser acessados das seguintes formas[cite: 135, 146]:

* **Visualização no Dashboard:** Acesse o painel do Arduino IoT Cloud para visualizar os indicadores e os gráficos de retenção histórica das variáveis ambientais.
* **Consulta via API:** Envie uma requisição GET para a rota `/api/leituras` do backend para receber um formato JSON contendo o histórico bruto salvo no banco de dados.
