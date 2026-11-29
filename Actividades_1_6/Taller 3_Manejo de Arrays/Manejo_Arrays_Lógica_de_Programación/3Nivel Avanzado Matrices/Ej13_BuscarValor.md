```psc
Algoritmo BuscarValor
	Definir i, j, Buscar, Num Como Entero
	Definir Encontrado Como Logico
	Dimensionar Num[3,3]
	
	Para i <- 1 Hasta 3 Hacer
		Para j <- 1 Hasta 3 Hacer
			Escribir "Por favor, ingrese un número para la fila ", i, " Columna ", j
			Leer Num[i,j]
		FinPara
	FinPara
	Escribir "¿Qué número desea buscar?"
	Leer Buscar
	Encontrado <- Falso
	
	Para i <- 1 Hasta 3 Hacer
		Para j <- 1 Hasta 3 Hacer
			Si Num[i,j] = Buscar Entonces
				Encontrado <- Verdadero
				Escribir "El número fue encontrado en la Fila ", i, " Columna ", j
			FinSi
		FinPara
	FinPara
	Si Encontrado = Falso Entonces
		Escribir "Lo sentimos ese número no se encuentra"
	FinSi
FinAlgoritmo
```
