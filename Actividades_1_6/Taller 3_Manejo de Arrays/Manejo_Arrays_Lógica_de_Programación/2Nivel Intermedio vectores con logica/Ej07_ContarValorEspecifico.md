```psc
Algoritmo ContarValorEspecifico
	Definir Num, i, Aux, Buscar Como Entero
	Dimensionar Num[10]
	
	Aux <- 0 
	
	Para i <- 1 Hasta 10 Hacer
		Escribir "Por favor, ingrese un número ", i, ":"
		Leer Num[i]
	FinPara
	Escribir "¿Qué número desea buscar?"
	Leer Buscar
	Para i <- 1  Hasta 10 Hacer
		Si Num[i] = Buscar Entonces
			Aux <- Aux + 1
		FinSi
	FinPara
	Escribir "El número ", Buscar, " aparece ", Aux, " veces."
FinAlgoritmo
```
