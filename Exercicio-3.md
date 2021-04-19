# Threads e Semáforos

Este exercício demonstra o funcionamento de semáforos e threads no Arduino, utilizando a biblioteca [NilRTOS](https://github.com/greiman/NilRTOS-Arduino).

***
> São necessários:
> 1. Arduino
> 2. 2x LED (Vermelho e Azul)
> 3. 2x Resistor de 220 ohms
> 4. Jumpers
> 5. Protoboard
***
## Circúito

O LED vermelho deve ser ligado ao pino 13, junto a um resistor de 220 ohms.

O LED azul deve ser ligado ao pino 9, junto a um resistor de 220 ohms.

[Esquema Circuito](https://drive.google.com/file/d/17X3HTiYvyShTlcbfGWjG_tQrtanhv8KF/view?usp=sharing)

## Código
O código a ser executado está na pasta "exercicio3".

Primeiramente inclui-se a biblioteca "NilRTOS"

Definem-se os numeros dos pinos a serem usados a duas variáveis, A13 e A9

O semáforo tem de ser declarado com um valor de contator igual a zero.

Após isso definem-se as duas threads:

### Thread 1

A thread 1 é executada no primeiro momento e para, esperando o sinal da thread 2.

Quando recebe o sinal da thread 2 passa a executar seu codigo, de onde havia parado. Ligando o LED vermelho, e desligando o LED azul.

### Thread 2

A thread 2 comanda a execução do programa, determinando quando a thread 1 será executada. Antes de passar o sinal à thread 1, ela liga o LED vermelho, espera 1 segundo. Após passar o sinal à thread 1, ela espera 1 segundo e desliga o LED azul.

### Setup

Para que o programa funcione, é necessario declarar as threads previamente e inicializar o sistema.

Tambem é necessário especificar que o pino 9 será usado para output.

[Execução do Programa](https://drive.google.com/file/d/1lGCAUDl07tRyxUfndGoxjQmxSNpgVO-Y/view?usp=sharing)