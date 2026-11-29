```psc
Algoritmo LlenarYmostrarMatriz
	Definir i, j, Mat Como Entero
	Dimensionar Mat[3,3]
	
	Para i <- 1 Hasta 3 Hacer
		Para j <- 1 Hasta 3 Hacer
			Escribir "Por favor, ingrese un número para la fila ", i, " Columna ", j
			Leer Mat[i,j]
		FinPara
	FinPara
	Para i <- 1 Hasta 3 Hacer
		Para j <- 1 Hasta 3 Hacer
			Escribir Sin Saltar Mat[i,j], " "
		FinPara
		Escribir ""
	FinPara
FinAlgoritmo
```
