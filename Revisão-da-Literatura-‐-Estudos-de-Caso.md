Referência de análise super aplicada ao projeto: https://iea-pvps.org/wp-content/uploads/2026/01/IEA-PVPS-T17-8-2026-REPORT-PV-Charging-Stations.pdf
***
### Comparativo das Dimensões dos Estudos

| Dimensão | [9] | [14] | [16] | [18] | [12] | [22] | [23] | [24] | [25] | [26] | Este Trabalho |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Estágio de Desenvolvimento** | EV | EV | EPV | EPV | EV | EV | EPV | EPV | EPV | EPV | EPV |
| **Configuração Espacial** | Residencial | Microrede Residencial | Residencial | CS | CS | CS | CS | CS | Escritório | Residencial | CS |
| **Tamanho da Frota** | 3 VEs | Centenas de VEs | 1 VE | 1 VE | Dezenas a centenas de VEs | Dezenas a centenas de VEs | Vários VEs | Vários VEs | 1 VE | 1 VE | Dezenas a centenas de VEs |
| **Tamanho do PV** | Até 50 kWp | Centenas de kWp | Vários kWp | Vários kWp | Dezenas a centenas de kWp | Dezenas a centenas de kWp | Centenas de kWp | Vários kWp | 4.5 - 9 kWp | Vários kWp | Dezenas a centenas de kWp |
| **Dados de Mobilidade do VE** | Determinístico | Determinístico | Probabilístico | Determinístico | Determinístico | Probabilístico | Probabilístico | Definido pelo usuário | Determinístico | Probabilístico | Empírico |
| **Componentes** | PV, BES, Carregador | PV, WT, BES | PV, WT, BES | PV, BES | PV, EV | PV, EV | PV, BES, Transformador | PV, BES, EV | Edifício, PV, HVAC, EV | PV, EV | PV, EV |
| **Algoritmo de Controle** | Otimização Não Linear | MILP | Baseado em regras | Baseado em regras | LP | DP | MILP | Baseado em regras | Baseado em regras | Baseado em regras | Baseado em regras |
| **Algoritmo de Dimensionamento** | Otimização Não Linear | MILP | Otimização PSO | Análise Paramétrica | Análise Paramétrica | Análise Paramétrica | MILP | Análise Paramétrica | Análise Paramétrica | Análise Paramétrica | Análise Paramétrica |
| **Variáveis Dimensionadas** | PV, BES, Potência do Carregador | PV, WT, tamanhos do BES | PV, WT, Potência do BES | Potência do BES | Potência do PV, #VEs | Potência do PV | PV, BES, Potência do Transformador | PV, BES, Potência do Carregador | PV, EV, Potência do Carregador | Potência do PV | Potência do PV, #VEs |
| **Ferramenta** | GAMS | CPLEX | - | - | - | Matlab, SAM | - | Ferramenta customizada | TRNSYS | PVSOL | Matlab |

---

### Legenda de Abreviações

* **EV:** Estudo de Viabilidade
* **EPV:** Estudo de Pré-viabilidade
* **CS:** Estação de Recarga (*Charging Station*)
* **PV:** Fotovoltaico (*Photovoltaic*)
* **VE / EV:** Veículo Elétrico
* **BES:** Armazenamento de Energia por Bateria (*Battery Energy Storage*)
* **WT:** Turbina Eólica (*Wind Turbine*)
* **HVAC:** Aquecimento, Ventilação e Ar Condicionado
* **MILP:** Programação Linear Inteira Mista
* **LP / DP:** Programação Linear / Programação Dinâmica
* **PSO:** Otimização por Nuvem de Partículas (*Particle Swarm Optimization*)
***

## Tabela original:
<img width="1439" height="770" alt="image" src="https://github.com/user-attachments/assets/427d9149-f492-4daf-b10f-802e51e3997c" />

***
