```psc
Algoritmo TransponerMatriz
	Definir i, j, Matriz, transpuesta Como Entero
	Dimensionar Matriz[3,3]
	Dimensionar transpuesta[3,3]
	
	//M original
	Escribir "Por favor, escriba 9 números: "
	Para i <- 1 Hasta 3 Hacer
		Para j <- 1 Hasta 3 Hacer
			Escribir "Posición [", i, ",", j, "]: "
			Leer Matriz[i,j]
		FinPara
	FinPara
	//Transpuesta
	Para i <- 1 Hasta 3 Hacer
		Para j <- 1 Hasta 3 Hacer
			transpuesta[i,j] <- Matriz[j,i] 
		FinPara
	FinPara
	//Mostrar Original
	Escribir ""
	Escribir "Matriz original: "
	Para i <- 1 Hasta 3 Hacer
		Para j <- 1 Hasta 3 Hacer
			Escribir Sin Saltar Matriz[i,j], " "
		FinPara
		Escribir ""
	FinPara
	//Mostrar Transpuesta
	Escribir ""
	Escribir "Matriz transpuesta: "
	Para i <- 1 Hasta 3 Hacer
		Para j <- 1 Hasta 3 Hacer
			Escribir Sin Saltar transpuesta[i,j], " "
		FinPara
		Escribir ""
	FinPara
FinAlgoritmo
```
