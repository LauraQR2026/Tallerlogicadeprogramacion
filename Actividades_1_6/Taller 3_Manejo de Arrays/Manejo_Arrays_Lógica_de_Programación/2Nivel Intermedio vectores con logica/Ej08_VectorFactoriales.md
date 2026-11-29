```psc
Algoritmo VectorFactoriales
	Definir Fact, Num, i, Aux, j Como Entero
	Dimensionar Num[5]
	Dimensionar Fact[5]
	
	Para i <- 1 Hasta 5 Hacer
		Escribir "Por favor, ingrese un número: ", i
		Leer Num[i]
	FinPara
	Para i <- 1 Hasta 5 Hacer
		Aux <- 1
		Para j <- 1 Hasta Num[i] Hacer
			Aux <- Aux * j
		FinPara
		Fact[i] <- Aux
	FinPara
	Para i <- 1 Hasta 5 Hacer
		Escribir "El factorial de ", Num[i] " es ", Fact[i]
	FinPara
FinAlgoritmo
```
