# Monitoramento Térmico em Topologia Estrela para Câmaras Frigoríficas

Sistema embarcado de monitoramento ambiental distribuído em tempo real voltado à eficiência energética e segurança sanitária de câmaras frias, desenvolvido na disciplina **EA801 – Laboratório de Projetos de Sistemas Embarcados** na **FEEC – UNICAMP**.

* **Autor:** Guilherme Lopes Ribeiro

* **Instituição:** Faculdade de Engenharia Elétrica e de Computação, FEEC – UNICAMP

## Visão Geral

Câmaras frigoríficas representam aproximadamente 70% do consumo de energia elétrica em plantas frigoríficas. Aberturas prolongadas de porta, obstruções na circulação de ar e desvios de temperatura ou umidade provocam formação de gelo no evaporador, quebra de peso por desidratação das carcaças, risco de condensação e sanções sanitárias.

Este projeto implementa uma **Rede de Sensores Sem Fio, RSSF, em topologia estrela** baseada em placas **BitDogLab V7**, com microcontrolador Raspberry Pi Pico RP2040, sensores **BME280** montados em Placa de Circuito Impresso, PCI, dedicada e transceptores **nRF24L01** em 2,4 GHz. Um nó central, denominado **Base**, coleta as leituras via *polling* Mestre-Escravo, mede a saúde do enlace RF em camada física e envia os dados via USB Serial para um **dashboard supervisório em Python**, construído com Streamlit e Plotly.

## Arquitetura do Sistema

```
                [ NODE1 - Porta ]
                       │  (RF 2,4 GHz / nRF24L01)
                       ▼
[ NODE2 - Centro ] ──► [ BASE (MASTR) ] ──► USB Serial (115200 bps) ──► [ Dashboard Streamlit ]
                       ▲
                       │  (RF 2,4 GHz / nRF24L01)
               [ NODE3 - Evaporador ]

```

<img src="docs/imagens/Topologia_estrela.jpeg" width="600">

O projeto segue a metodologia **TpM**, do inglês *Three Phase Methodology*, integrando desde a camada física, L1, até a camada de visualização e tomada de decisão, L6:

* **L1 – Sensores:** Módulos GY-BME280 soldados em PCI de face única projetada no KiCad, com conector polarizado de 4 vias e leitura via I²C0 a 100 kHz.

* **L2 – Conectividade:** Enlace *half-duplex* em 2,4 GHz com módulos nRF24L01 sob protocolo Mestre-Escravo por *polling* e *Enhanced ShockBurst*, com Auto-ACK e Auto-Retransmit.

* **L3 – Borda / Gateway:** BitDogLab Base, `MASTR`, realizando varredura sequencial com até 3 tentativas por nó, medição de latência, RTT, e leitura do contador de retransmissões, `OBSERVE_TX`.

* **L4 – Armazenamento:** Históricos em memória com Pandas, persistência de calibração relativa no arquivo `calibracao.json` e exportação sob demanda em CSV.

* **L5 – Abstração:** Calibração relativa pela média dos nós ativos, cálculo de gradiente térmico $\Delta T$, identificação de ponto quente, ponto de orvalho via equação de Magnus-Tetens, taxa de conformidade em % e PRR em %.

* **L6 – Interface:** Dashboard interativo em tema escuro com perfis operacionais fixos, alertas em tempo real e aba dedicada de saúde do link RF.

## Estrutura do Repositório

```
monitoramento-camara-fria/
├── dashboard/
│   ├── dashboard.py          # Interface supervisória em Streamlit + Plotly
│   └── requirements.txt      # Dependências Python do computador hospedeiro
├── firmware/
│   ├── base/
│   │   ├── main.py           # Firmware do nó Base (Mestre / Polling + Serial)
│   │   └── nrf24l01.py       # Driver nRF24L01 com leitura de OBSERVE_TX
│   └── node/
│       ├── main.py           # Firmware dos nós sensores (Escravos + BME280)
│       ├── nrf24l01.py       # Driver nRF24L01
│       └── bme280.py         # Driver MicroPython para BME280
├── hardware/
│   └── kicad/                # Esquemático e layout da PCI do BME280
├── docs/
│   ├── relatorio.pdf         # Relatório técnico completo da disciplina
│   └── imagens/              # Fotos da PCI, montagem e prints do dashboard
├── .gitignore
└── README.md

```

## Hardware e Pinagem – BitDogLab V7

### Sensor BME280 – PCI dedicada e Barramento I²C0

A PCI do sensor foi projetada no KiCad em **face única**, camada `B.Cu`, com roteamento sem cruzamento de trilhas, plano de terra contínuo e conector polarizado de 4 vias.

| Pino do Conector | Sinal | Pino na BitDogLab / Pico | Função | 
| ----- | ----- | ----- | ----- | 
| Pino 1 | VDD | 3V3, Pino 36 | Alimentação 3,3 V | 
| Pino 2 | GND | GND | Referência de terra | 
| Pino 3 | SDA | GP0 | Linha de dados I²C0 | 
| Pino 4 | SCL | GP1 | Linha de clock I²C0 | 

<img src="docs/imagens/PCI.jpeg" width="300">

<img src="docs/imagens/PCI_frente.jpeg" width="300">

### Módulo Rádio nRF24L01 – Barramento SPI0

O barramento SPI opera a `1 MHz`, com `polarity=0` e `phase=0`. Na BitDogLab V7, o sinal `CE` é mapeado no `GP20`, evitando conflito com o `GP14` de versões anteriores.

Vale destacar a importância do capacitor de desacoplamento, pois ele atua como fonte de energia auxiliar nos picos de corrente do rádio.

| Sinal | Pino na BitDogLab / Pico | Descrição | 
| ----- | ----- | ----- | 
| SCK | GP18 | Clock Serial SPI0 | 
| MOSI | GP19 | Master Out Slave In | 
| MISO | GP16 | Master In Slave Out | 
| CSN | GP17 | Chip Select Not | 
| CE | GP20 | Chip Enable | 

<img src="docs/imagens/nrf_frente.jpeg" width="300">

<img src="docs/imagens/nrf_costas.jpeg" width="400">

Com isso, o nó sensor montado é apresentado abaixo:

<img src="docs/imagens/No_sensor.jpeg" width="400">

## Protocolo RF e Comunicação Serial

### Parâmetros do Link RF – nRF24L01

| Parâmetro | Configuração | Justificativa | 
| ----- | ----- | ----- | 
| Canal RF | `124`, em 2524 MHz | Fora da faixa principal de Wi-Fi e Bluetooth | 
| Taxa de Dados, `RF_SETUP` | `1 Mbps`, `0 dBm`, valor `0x06` | Menor tempo no ar e maior estabilidade em módulos compatíveis | 
| Retransmissão, `SETUP_RETR` | 15 tentativas, `500 µs`, valor `0x1F` | Recuperação rápida de pacotes sem elevar a latência | 
| Endereçamento | Pipe 1 com 5 bytes: `NODE1`, `NODE2`, `NODE3`, `MASTR` | Pipe 0 reservado para Auto-ACK; Pipes 0 e 1 suportam 5 bytes | 
| Payload | 12 bytes fixos, `<Bff` Little-Endian | Identifica ID do nó, temperatura e umidade em formato compacto | 
| Controle de Duplicidade | `b'LEIA'` + byte `seq`, de 0 a 255 | Altera o CRC a cada consulta, evitando descarte pelo filtro `PID+CRC` | 
| Aquisição nos Nós | Leitura do BME280 em segundo plano a cada 500 ms | Elimina atraso bloqueante de 16,2 ms durante a resposta RF | 

### Formato Serial – Base para PC

A Base transmite uma linha CSV por nó a `115200 bps`:

```
NODE1,21.40,69.10,1,12
NODE2,ERR,ERR,45,0

```

Campos: `NODE_ID,Temperatura,Umidade,Retransmissoes,Latencia_ms`. O formato modular garante que a falha ou ausência de um nó não interrompa o monitoramento dos demais e alimente corretamente as estatísticas de enlace.

## Funcionalidades do Dashboard

* **Perfis Operacionais Fixos:** seleção na barra lateral entre *Demonstração em Sala: 20–27 °C*, *Resfriados: 0–4 °C* e *Congelados: -18 a -12 °C*, com linhas de limite nos gráficos e banners de alerta operacional.

* **KPIs de Câmara Frigorífica:** Temperatura Média, Gradiente Térmico $\Delta T$ com destaque do Ponto Quente, Umidade Média e $\Delta U$, Ponto de Orvalho calculado pela equação de Magnus-Tetens e Taxa de Conformidade em %.

* **Calibração Relativa em Software:** alinha os sensores pela média das leituras brutas quando posicionados lado a lado e salva os *offsets* em `calibracao.json` sem necessidade de regravar as placas.

* **Saúde do Link RF e *Site Survey*:** monitora **PRR em %**, retransmissões em hardware via `ARC_CNT` e latência **RTT em ms** por nó, com botão de reinício das medições para avaliação de posicionamento físico.

* **Exportação:** download do histórico completo em formato `.csv`.

<img src="docs/imagens/Curvas.png" width="600">
<img src="docs/imagens/Saude_link.png" width="600">

## Como Executar

### 1. Gravação do Firmware em MicroPython via Thonny

1. Nos **nós sensores**, copie os arquivos de `firmware/node/`, sendo `bme280.py`, `nrf24l01.py` e `main.py`, para cada BitDogLab e ajuste `ID_NO` para `1`, `2` ou `3` em `main.py`.

2. Na **Base**, copie os arquivos de `firmware/base/`, sendo `nrf24l01.py` e `main.py`, para a BitDogLab conectada ao computador.

3. Feche o Thonny após gravar para liberar a porta serial `COM`.

### 2. Execução do Dashboard no Computador

```
cd dashboard
pip install -r requirements.txt
streamlit run dashboard.py

```

Na barra lateral do navegador, informe a porta serial correspondente à BitDogLab Base, como `COM7`, e escolha o perfil operacional desejado.

## Validação Experimental e Desafios

* **Emulação de Câmara Fria:** utilizando uma bolsa térmica com dois blocos de gelo reutilizável rígido, *gelox*, e sensores em diferentes alturas, o sistema validou a calibração relativa inicial, registrou estratificação vertical de $\Delta T \approx 4\,^\circ\text{C}$, com nó inferior a \~16,6 °C e superior a \~20,6 °C, e capturou o transiente de abertura intencional da bolsa, evidenciado pelo pico térmico e pelo salto de umidade acima de 75% devido à microcondensação no encapsulamento frio do BME280.

<img src="docs/imagens/Teste_termico.jpeg" width="300">

<img src="docs/imagens/temp_teste_term.jpeg" width="600">

<img src="docs/imagens/umid_teste_term.jpeg" width="600">

* **Otimização de Latência e Rádio:** a leitura do registrador `OBSERVE_TX` permitiu diagnosticar que o modo `250 kbps` elevava as retransmissões médias para 13,2, com RTT acima de 50 ms e picos de 155 ms. A migração para `1 Mbps`, atraso de `500 µs`, canal `124` e cache da leitura do BME280 em segundo plano reduziu drasticamente a latência e estabilizou a entrega em 100% de PRR.

* **Módulo PA+LNA:** testes comparativos mostraram maior sensibilidade à queda de tensão nos picos de corrente, entre 115 e 150 mA, saturação em curta distância e compatibilidade de conectores SMA e RP-SMA, justificando a permanência do módulo convencional integrado à BitDogLab V7.

## Referências

1. ARAUJO JÚNIOR, José Hélio de. *Desenvolvimento e validação de um sistema IoT para monitoramento de câmaras-frias*. Trabalho de Conclusão de Curso em Engenharia Elétrica – UFCG, Campina Grande, 2025.

2. BOSCH SENSORTEC. *BME280 Combined humidity and pressure sensor – Datasheet*.

3. NORDIC SEMICONDUCTOR. *nRF24L01+ Single Chip 2.4GHz Transceiver – Product Specification*.

4. UNICAMP / FEEC. *Documentação da Plataforma BitDogLab – RP2040*.
4. UNICAMP / FEEC. *Documentação da Plataforma BitDogLab (RP2040)*.

