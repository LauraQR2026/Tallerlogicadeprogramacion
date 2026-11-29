```psc
Algoritmo OrdenInverso
	Definir i, Num Como Entero
	Dimensionar Num[7]
	
	Escribir "Por favor, digite 7 números: "
	Para i <- 1 Hasta 7 Con Paso 1 Hacer
		Escribir "Por favor, digite el número ", i, ":"
		Leer Num[i]
	FinPara
	
	Escribir ""
	Escribir "Los números en orden inverso son los siguientes:"
	Para i <- 7 Hasta 1 Con Paso -1 Hacer
		Escribir Num[i]
	FinPara
FinAlgoritmo
```
