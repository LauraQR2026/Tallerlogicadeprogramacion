```psc
Algoritmo ContarNenMatriz
	Definir i, j, c, contador, Num, matriz Como Entero
	Definir Esprimo Como Logico
	Dimensionar matriz[4,4]
	
	contador <- 0
	
	Escribir "Por favor, escriba 16 números:"
	Para i <- 1 Hasta 4 Hacer
		Para j <- 1 Hasta 4 Hacer
			Escribir "Posición [", i, ",", j, "]:"
			Leer matriz[i,j]
		FinPara
	FinPara
	
	Para i <- 1 Hasta 4 Hacer
		Para j <- 1 Hasta 4 Hacer
			Num <- matriz[i,j]
			Esprimo <- Verdadero
			Si Num <= 1 Entonces
				Esprimo <- Falso
			SiNo
				Si Num = 2 Entonces
					Esprimo <- Verdadero
				SiNo
				Para c <- 2 Hasta Num -1 Hacer
					Si Num MOD c = 0 Entonces
						Esprimo <- Falso
					FinSi
				FinPara
			FinSi
		FinSi
				Si Esprimo = Verdadero Entonces
					contador <- contador + 1
				FinSi
		FinPara
	FinPara
	
	Escribir ""
	Escribir "Matriz ingresada:"
	Para i <- 1 Hasta 4 Hacer
		Para j <- 1 Hasta 4 Hacer
			Escribir Sin Saltar Matriz[i,j], " "
		FinPara
		Escribir ""
	FinPara
	Escribir ""
	Escribir "El total de numeros primos: ", contador
FinAlgoritmo
```
