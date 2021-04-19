# Threads e Semáforos

Este exercício demonstra o funcionamento de semáforos e threads no Arduino, utilizando a biblioteca [NilRTOS](https://github.com/greiman/NilRTOS-Arduino).

***
> São necessários:
> 1. Arduino
> 2. Botão ou chave (switch)
> 3. Resistor de 10k ohms
> 4. Jumpers
> 5. Protoboard
***
## Circúito

Com o botão na protoboard, liga-se sua entrada à entrada de 5V do Arduino

Uma das saidas deve ser ligada ao pino 2 do Arduino. A outra deve ser ligada ao GND, com o resistor entre o botao e o pino.

## Código
O código a ser executado está na pasta "exercicio2".

A função "setup( )", tem de ser executada antes, para determinar previamente as variaveis necessárias para a execução do programa.
Neste caso, ela inicia o modo do pino 2 para "INPUT", ou seja, apto a receber um sinal.

Após isso o programa entra em Loop até que o Arduino seja desligao

O programa lê o sinal do botão e mostra no monitor o resultado.

Caso o botão não esteja sendo presionado, mostra-se "0".
Com o botão apertado, o monitor mostra "1".

