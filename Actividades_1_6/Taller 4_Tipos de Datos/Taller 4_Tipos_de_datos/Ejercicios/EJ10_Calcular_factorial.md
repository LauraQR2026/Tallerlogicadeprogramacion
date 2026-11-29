```psc
Algoritmo Calcular_factorial
	Definir Num, i Como Entero
	Definir Factorial Como Real
	
	Escribir "Ingrese un número para calcular su factorial: "
	leer Num
	
	SI Num < 0 Entonces
		Escribir "ERROR. El número debe ser positivo"
	SiNo
		Factorial <- 1
		Si Num > 0 Entonces
		Para i <- 1 Hasta Num Hacer
			Factorial <- Factorial * i
		FinPara
	FinSi
		Escribir "El factorial de ", Num, " es de ", Factorial
	FinSi
FinAlgoritmo
```
