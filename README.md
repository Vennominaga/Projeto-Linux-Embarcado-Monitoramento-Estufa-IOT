# Projeto-Linux-Embarcado-Monitoramento-Estufa-IOT

## **Descrição do Projeto**

Este projeto consiste no desenvolvimento de uma **Estufa IoT com controle ambiental automatizado**, utilizando uma **Raspberry Pi 5** executando **Linux embarcado (Raspberry Pi OS)**.
O sistema monitora **temperatura**, **umidade** e **luminosidade** através dos sensores **DHT22** e **BH1750FVI**, acionando automaticamente um **cooler** e uma **lâmpada Grow** com base em uma lógica de controle **ON/OFF**.

Além disso, o projeto disponibiliza uma **interface web**, acessível via navegador, que permite ao usuário visualizar as medições em tempo real e ajustar os **setpoints** de operação.
Toda a comunicação e interface gráfica são feitas via **HTTP**, através de um servidor local implementado em **Flask**, executando na **porta 5000**.

---

## **Arquitetura do Sistema**

### **1. Sensores**

* **DHT22** – temperatura e umidade
* **BH1750FVI** – luminosidade (via I²C)

### **2. Atuadores**

* **Cooler** – controle térmico (ON/OFF via relé)
* **Lâmpada Grow** – controle automático de luminosidade (ON/OFF)

### **3. Controlador**

* **Raspberry Pi 5** rodando Raspberry Pi OS
* Servidor web em Flask
* Controle implementado em Python
* Interface web acessada via HTTP

### **4. Comunicação**

* Servidor local rodando em **http://<ip-da-raspberry>:5000**
* Interface web para monitoramento e ajuste de setpoints
* Leitura periódica dos sensores e acionamento dos atuadores localmente

---

## **Recursos Implementados**

* Monitoramento em tempo real (temperatura, umidade e luminosidade)
* Controle ON/OFF do cooler baseado em setpoint de temperatura
* Controle ON/OFF da lâmpada baseado no nível mínimo de luminosidade
* Interface web leve e responsiva
* API HTTP local para:

  * Ler sensores
  * Consultar status
  * Ajustar setpoints

---

## **Requisitos**

* Raspberry Pi 5
* Python 3.11+
* Dependências:

  * `Flask`
  * `Adafruit_DHT`
  * `smbus2`
  * `RPi.GPIO` ou `gpiozero`

Instale todas as dependências com:

```bash
pip install -r requirements.txt
```

---

## **Como executar**

1. Clone o repositório:

```bash
git clone https://github.com/Vennominaga/Projeto-Linux-Embarcado-Monitoramento-Estufa-IOT.git
```

2. Inicie o servidor:

```bash
python3 logo_script.py
python3 Servidor.py
python3 Fase02.py
```

3. Acesse a interface web no navegador:

```
http://<ip-da-raspberry>:5000
```

> **O servidor Flask é executado na porta 5000.**


