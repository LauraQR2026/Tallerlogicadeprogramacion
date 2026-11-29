```psc
Algoritmo PromedioVector
	Definir i, Notas, Suma, Promedio Como Entero
	Dimensionar Notas[5]
	
	Suma <- 0 
	
	Para i <- 1 Hasta 5 Con Paso 1 Hacer
		Escribir "Por favor, digite la nota ", i, ":"
		Leer Notas(i)
		Suma <- Suma + Notas(i)
	FinPara
	Promedio <- Suma / 5
	Escribir "La suma de las notas es: ", Suma
	Escribir "El promedio de las notas es: ", Promedio
FinAlgoritmo
```
