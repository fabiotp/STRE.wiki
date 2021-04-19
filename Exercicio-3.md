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

>/*
>  Aqui eh a Thread 1.
>  Quando a thread 2 envia o sinal, ela desliga o LED Vermelho
>  e liga o LED Azul
>*/
>// Declara um stack de 128 bytes de forma global.
>NIL_WORKING_AREA(waThread1, 128);
>// Funcao da thread 1
>NIL_THREAD(Thread1, arg) {
>  while (TRUE) {
>    /* Executa a funcao e espera pelo sinal da Thread2
>      Quando recebido,
>      digitalWrite(), determina qual led deve apagar (LOW), e qual acender (HIGH).
>    */
>    nilSemWait(&sem);
>    digitalWrite(LED_PIN, LOW);
>    digitalWrite(LED_PIN_BLUE, HIGH);
>    
>  }
>}
>
