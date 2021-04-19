# Threads e Semáforos - Extra

Como extra, este exercicio adiciona mais uma thread, a fim de demonstrar de mais uma forma como as threads e semáforos funcionam.

Este exercício demonstra o funcionamento de semáforos e threads no Arduino, utilizando a biblioteca 
[NilRTOS](https://github.com/greiman/NilRTOS-Arduino).

***
> São necessários:
> 1. Arduino
> 2. 3x LED (Vermelho , Azul e Verde)
> 3. 3x Resistor de 220 ohms
> 4. Jumpers
> 5. Protoboard
***
## Circúito

O LED vermelho deve ser ligado ao pino 13, junto a um resistor de 220 ohms.

O LED azul deve ser ligado ao pino 9, junto a um resistor de 220 ohms.

O LED verde deve ser ligado ao pino 10, junto a um resistor de 220 ohms.

[Esquema Circuito](https://drive.google.com/file/d/1qYRt4sxWsEp9EPs85ZH-M9AHLSOhrEHV/view?usp=sharing)

## Código
O código a ser executado está na pasta "exercicio4".

Primeiramente inclui-se a biblioteca "NilRTOS"

Definem-se os numeros dos pinos a serem usados a duas variáveis, A13, A9 e A10

Defini-se uma variável "contador" para determinar quando será executada a thread 3.

São declarados dois semáforos com valor de contador igual a zero

Após isso definem-se as três threads:

### Thread 1

A thread 1 é executada no primeiro momento e para, esperando o sinal da thread 2.

Quando recebe o sinal da thread 2 passa a executar seu codigo, de onde havia parado. Ligando o LED vermelho, e desligando o LED azul.

### Thread 2

A thread 2 comanda a execução do programa, determinando quando a thread 1 será executada. Antes de passar o sinal à thread 1, ela liga o LED vermelho, espera 1 segundo. Após passar o sinal à thread 1, ela espera 1 segundo e desliga o LED azul.

Então ela aumenta o contador em uma unidade. Caso este seja igual a 3, passa um sinal à thread 3 para que execute, zera o contador e espera 1 segundo.

### Thread 3

Este thread é iniciada e espera o sinal da thread 2. Assim que o sinal é recebido, acende o LED verde, espera 0,5 segundos e o apaga.

### Setup

Para que o programa funcione, é necessario declarar as threads previamente e inicializar o sistema.

Tambem é necessário especificar que o pino 9 será usado para output.

[Execução do Programa](https://drive.google.com/file/d/1m8KgvlY9ah1EVhKncwxrMYf6l14kW25S/view?usp=sharing)