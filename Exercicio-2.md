# Digital Read Serial

Este exercicio demonstra como o Arduino recebe input via um de seus pinos.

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

[Esquema Circuito](https://drive.google.com/file/d/1X-Ymaxd0QXdvO0aPLCeuvaYJkQfZssBN/view?usp=sharing)

## Código
O código a ser executado está na pasta "exercicio2".

A função "setup( )", tem de ser executada antes, para determinar previamente as variaveis necessárias para a execução do programa.
Neste caso, ela inicia o modo do pino 2 para "INPUT", ou seja, apto a receber um sinal.

Após isso o programa entra em Loop até que o Arduino seja desligado.

O programa lê o sinal do botão e mostra no monitor o resultado.

Caso o botão não esteja sendo presionado, mostra-se "0".
Com o botão apertado, o monitor mostra "1".

[Circuito em Funcionamento](https://drive.google.com/file/d/1zCV_WwlsCm5KE2hgPOBmbLkPjK_L8DSb/view?usp=sharing)