# Blinker

O primeiro exercício demonstra como fazer um LED piscar intermitentemente.

O pino 13 possui um LED atrelado a ele. Neste exercício coloca-se mais LED à porta 13, a fim de verificar como funcionam os pinos em modo OUTPUT.


***
> São necessários:
> 1. Arduino
> 2. LED
> 3. Resistor de 220 ohms
> 4. Jumpers
> 5. Protoboard
***
## Circúito

Em uma protoboard, deve-se ligar o resistor de 220 ohms à entrada do pino 13.

O LED deve ter ligação com o resistor e o pino GND.

[Esquema Circuito](https://drive.google.com/file/d/1FEQ5Wd2v6snHKPY7JlSc8WZ4pXPGzr3J/view?usp=sharing)

## Código
O código a ser executado está na pasta "exercicio1".

A função "setup( )", tem de ser executada antes, para determinar previamente as variaveis necessárias para a execução do programa.

Após isso o programa entra em Loop até que o Arduino seja Desligao

O programa alterna o pino 13 em dois estados, HIGH e LOW, ou ligado e desligado.

Após cada estado, há um delay de 1 segundo para que se possa ver facilmente sua alternância.

Desta forma o LED pisca intermitentemente.

[Circuito em Funcionamento](https://drive.google.com/file/d/1GuA7T7-vHP5s6y1USG7Sq4VCPcoTXRSn/view?usp=sharing)
