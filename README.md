# STM32 com a Nucleo-F446RE

Exemplos comentados de firmware para a placa **Nucleo-F446RE** (ARM Cortex-M4), em C com a biblioteca HAL e o STM32CubeIDE. Cada projeto tem um README com ligações e explicação do código.

## Conteúdo

| Pasta | Projeto | Assunto |
| --- | --- | --- |
| [NUCLEO_F446RE_Projeto1](NUCLEO_F446RE_Projeto1) | Contador | Uso do depurador do STM32CubeIDE |
| [GPIOS](GPIOS) | Blink | LED com `HAL_Delay()` |
| | PushButton | Leitura de botão |
| | PushButton_Debounce | Debounce com `HAL_GetTick()` |
| | GPIOInterrupt | Interrupção externa (EXTI) |
| [ADC](ADC) | ADCSimples | Leitura analógica e conversão para volts |
| [UART](UART) | UART_Basico | Envio de dados para o computador |
| | UART_Interrupt | Recepção por interrupção |
| | STM32_Arduino | Ponte serial entre STM32 e Arduino, com FreeRTOS |
| [I2C](I2C) | I2C_Mestre e I2C_Escravo | Comunicação entre STM32 e Arduino |
| [SD CARD](SD%20CARD) | SDCardWrite e SDCardRead | Arquivos em cartão SD com FatFs e SPI |

## Como usar

1. Instale o [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html).
2. Clone o repositório e importe a pasta do projeto em *File > Import > Existing Projects into Workspace*.
3. Conecte a placa pela USB, compile e grave. O ST-LINK já vem integrado.

## Créditos e licença

Projetos feitos com base no curso de Sistemas Embarcados com STM32 do Professor Gabriel Vigiano.

O repositório usa a licença do arquivo [LICENSE](LICENSE). Os arquivos gerados pela STMicroelectronics, como a HAL e a CMSIS, mantêm os próprios avisos de licença.
