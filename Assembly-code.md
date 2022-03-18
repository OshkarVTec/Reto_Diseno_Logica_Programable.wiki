The processor used is the picoblaze soft processor. The main code is written in picoblaze assembly language.
The main loop reads data from the designated ports and stores it on the registers. It first read data from the UART port. The data read from the UART is read in ASCII, so it has to be transformed to binary to be sent to the display. Then, the picoblaze reads data from the SPI port. A bit mask is used to leave only the most important bits for the comparisons. The data from the SPI is compared to the previously established positions. If a coincidence occurs, a letter is sent to the UART port. 
```
loop:
        ;revisar rx
        ;leer datos rx
        INPUT		EstadoRX, PuertoDatoListoRX
		COMPARE		EstadoRX, 01
		CALL		Z, rx_uart    
        ;imprimir datos en display
        COMPARE DatoSerial, 30
		CALL 		Z, cero
		COMPARE DatoSerial, 31
		CALL 		Z, uno
		COMPARE DatoSerial, 32
		CALL 		Z, dos
		COMPARE DatoSerial, 33
		CALL 		Z, tres
		COMPARE DatoSerial, 34
		CALL 		Z, cuatro
		COMPARE DatoSerial, 35
		CALL 		Z, cinco
		COMPARE DatoSerial, 36
		CALL 		Z, seis
		COMPARE DatoSerial, 37
		CALL 		Z, siete
		COMPARE DatoSerial, 38
		CALL 		Z, ocho
		COMPARE DatoSerial, 39
		CALL 		Z, nueve
		COMPARE DatoSerial, 61
		CALL 		Z, diez
		COMPARE DatoSerial, 62
		CALL 		Z, once
		COMPARE DatoSerial, 63
		CALL 		Z, doce
		COMPARE DatoSerial, 64
		CALL 		Z, trece
		COMPARE DatoSerial, 65
		CALL 		Z, catorce
		COMPARE DatoSerial, 66
		CALL 		Z, quince
        ;leer datos de SPI
        INPUT		RegXMSB, PuertoEntradaXM
		INPUT		RegXLSB, PuertoEntradaXL
		INPUT		RegYMSB, PuertoEntradaYM
		INPUT		RegYLSB, PuertoEntradaYL
		INPUT		RegZMSB, PuertoEntradaZM
		INPUT		RegZLSB, PuertoEntradaZL
        ;mascara de bits
        AND			RegXMSB, 10000000'b
        AND			RegYMSB, 10000000'b
        AND			RegZMSB, 10000000'b
		AND			RegXLSB, 11100000'b
		AND			RegYLSB, 11000000'b
		AND			RegZLSB, 10000000'b
		;revisar transformacion
        COMPARE		RegYMSB, 00000000'b
        JUMP        Z, transformar
        ;mover
mover:
        COMPARE     RegXMSB, 00000000'b
        JUMP        Z, x_positivo
        JUMP        x_negativo
```