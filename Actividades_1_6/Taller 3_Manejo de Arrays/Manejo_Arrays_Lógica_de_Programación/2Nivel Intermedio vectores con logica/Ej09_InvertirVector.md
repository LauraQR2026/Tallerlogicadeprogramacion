```psc
Algoritmo InvertirVector
	Definir Num, Inverso, i Como Entero
	Dimensionar Num[6]
	Dimensionar Inverso[6]
	
	Para i <- 1 Hasta 6 Hacer
		Escribir "Por favor, ingrese un número ", i, ":"
		Leer Num[i]
	FinPara
	Para i <- 1 Hasta 6 Hacer
		Inverso[i] <- Num[7-i]
	FinPara
	
	Escribir "Los números invertidos son: "
	Para i <- 1 Hasta 6 Hacer
	Escribir Sin Saltar Inverso[i], " "
	FinPara
FinAlgoritmo
```
