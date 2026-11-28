```psc
Algoritmo SumadeunVector
	Definir notas, suma, promedio, i Como Real
	Dimensionar notas(6)
	
	suma <- 0
	Para i <- 1 Hasta 6 Con Paso 1 Hacer
		Escribir "Digite la nota ", i, ":"
		Leer notas(i)
		suma  <- suma + notas(i)
	FinPara
	promedio <- suma / 6
	Escribir "La suma de las notas es: ", suma
	Escribir "El promedio es: ", promedio
FinAlgoritmo
```
