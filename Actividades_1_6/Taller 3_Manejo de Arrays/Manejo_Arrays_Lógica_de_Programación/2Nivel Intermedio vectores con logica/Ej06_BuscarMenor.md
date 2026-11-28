```psc
Algoritmo BuscarMenor
	Definir i, Num, Menorr, posicion Como Entero
	Dimensionar Num[8]
	
	Escribir "Por favor, ingrese 8 números: "
	Para i <- 1 Hasta 8 Con Paso 1 Hacer
		Escribir "Por favor, digite el número ", i, ":"
		Leer Num[i]
	FinPara
	Menorr <- Num[1]
	posicion <- 1
	Para i <- 1 Hasta 8 Hacer
		si Num[i] < Menorr Entonces
			Menorr <- Num[i] 
			posicion <- i
		FinSi
	FinPara
	Escribir "El número menor es: ", Menorr
	Escribir "La posición del número es: ", posicion
FinAlgoritmo
```
