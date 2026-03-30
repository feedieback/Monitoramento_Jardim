# 🌱 Sistema Inteligente de Monitoramento Agrícola

Projeto de IoT voltado para automação e monitoramento de pequenas plantações, hortas urbanas e estufas, utilizando sensores de baixo custo e um microcontrolador ESP32.

---

## 🚀 Sobre o Projeto

Este sistema foi desenvolvido para monitorar variáveis ambientais em tempo real e automatizar ações como irrigação, ventilação e iluminação, garantindo melhores condições para o crescimento das plantas.

### 🎯 Objetivos
- Manter condições ideais de temperatura, umidade e luminosidade
- Automatizar processos agrícolas
- Reduzir desperdício de água
- Disponibilizar dados em tempo real via dashboard web
- Criar uma solução acessível e escalável

---

## ⚙️ Funcionalidades

- 🌡️ Monitoramento de temperatura e umidade do ar
- 🌱 Detecção de umidade do solo
- ☀️ Monitoramento de luminosidade
- 💧 Irrigação automática
- 🌬️ Controle de ventilação
- 💡 Iluminação automática
- 📊 Dashboard web com gráficos em tempo real
- 🌐 Integração com nuvem via MQTT (Adafruit IO)

---

## 🧠 Arquitetura IoT

### 📡 Camadas do sistema

**1. Percepção (Sensores)**
- DHT11 → Temperatura e umidade
- Sensor de solo → Umidade do solo
- LDR → Luminosidade

**2. Rede**
- Conexão WiFi (ESP32)
- Protocolo MQTT
- Broker: Adafruit IO

**3. Aplicação**
- Dashboard web (PHP + Chart.js)
- Visualização de dados em tempo real

---

## 🔌 Hardware Utilizado

- ESP32 DOIT DevKit v1
- DHT11
- Sensor de umidade do solo (resistivo)
- LDR + resistor
- Relé 5V
- Bomba de água (12V)
- Ventilador (5V/12V)
- LEDs
- Fonte de alimentação
- Protoboard e jumpers

---

## 💻 Software Utilizado

- C/C++ (Arduino IDE)
- Biblioteca DHT
- Biblioteca Adafruit MQTT
- PHP 8
- Chart.js
- XAMPP
- Adafruit IO (Cloud)

---

## 🔄 Funcionamento

O sistema coleta dados ambientais e toma decisões automaticamente:

- Solo seco → ativa irrigação 💧  
- Temperatura alta → ativa ventilação 🌬️  
- Baixa luminosidade → ativa iluminação 💡  

Todos os dados são enviados para a nuvem e exibidos em um dashboard web em tempo real.

---

## ⚡ Consumo e Custo

### 🔋 Consumo estimado
- Pico: ~800 mA  
- Requer fontes separadas (5V e 12V)

### 💰 Custo aproximado
- Total: **R$150 – R$180**

---

## 📊 Resultados Esperados

- 🌱 Crescimento mais saudável das plantas
- 💧 Economia de água
- 📉 Redução de custos operacionais
- 📡 Monitoramento remoto
- 📈 Histórico de dados para análise

---

## ⚠️ Desafios

- Configuração de rede e MQTT
- Baixa precisão do DHT11
- Estabilidade de alimentação elétrica

---

## 🔧 Possíveis Melhorias

- Substituir DHT11 por sensores mais precisos (DHT22)
- Implementar app mobile
- Adicionar IA para previsão de irrigação
- Uso de sensores capacitivos (menos corrosão)
- Integração com banco de dados próprio

---

## 📚 Referências

- DHT11 Datasheet  
- Adafruit IO Documentation  
- MQTT Protocol  
- LDR Datasheet  
- Soil Moisture Sensor Guide  

---

## 👨‍💻 Autor

**Victor Augusto de Oliveira**  
📧 contatovictor.dev855@gmail.com

---

## 📌 Licença

Este projeto é de uso acadêmico e educacional.
