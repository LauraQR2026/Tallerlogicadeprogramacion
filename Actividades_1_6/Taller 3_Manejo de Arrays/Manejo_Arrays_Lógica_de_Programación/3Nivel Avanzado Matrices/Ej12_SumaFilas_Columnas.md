```psc
Algoritmo SumaFilas_Columnas
	Definir i, j, suma, Mat Como Entero
	Definir Col1, Col2, Col3, Col4 Como Entero
	Definir Fila1, Fila2, Fila3, Fila4 Como Entero
	Dimensionar Mat[4,4]
	
	Col1 <- 0
	Col2 <- 0
	Col3 <- 0
	Col4 <- 0
	Fila1 <- 0
	Fila2 <- 0
	Fila3 <- 0
	Fila4 <- 0
	
	Para i <- 1 Hasta 4 Hacer
		Para j <- 1 Hasta 4 Hacer
			Escribir "Por favor, ingrese un número para la fila ", i, " Columna ", j
			Leer Mat[i,j]
			//Filas
			Si i = 1 Entonces
				Fila1 <- Fila1 + Mat[i,j]
			FinSi
			Si i = 2 Entonces
				Fila2 <- Fila2 + Mat[i,j]
			FinSi
			Si i = 3 Entonces
				Fila3 <- Fila3 + Mat[i,j]
			FinSi
			Si i = 4 Entonces
				Fila4 <- Fila4 + Mat[i,j]
			FinSi
			//Colunma
			Si j = 1 Entonces
				Col1 <- Col1 + Mat[i,j]
			FinSi
			Si j = 2 Entonces
				Col2 <- Col2 + Mat[i,j]
			FinSi
			Si j = 3 Entonces
				Col3 <- Col3 + Mat[i,j]
			FinSi
			Si j = 4 Entonces
				Col4 <- Col4 + Mat[i,j]
			FinSi
		FinPara
	FinPara
	Escribir "Suma de la Fila 1: ", Fila1
	Escribir "Suma de la Fila 2: ", Fila2
	Escribir "Suma de la Fila 3: ", Fila3
	Escribir "Suma de la Fila 4: ", Fila4
	Escribir "Suma de la Columna 1: ", Col1
	Escribir "Suma de la Columna 2: ", Col2
	Escribir "Suma de la Columna 3: ", Col3
	Escribir "Suma de la Columna 4: ", Col4
FinAlgoritmo
```
