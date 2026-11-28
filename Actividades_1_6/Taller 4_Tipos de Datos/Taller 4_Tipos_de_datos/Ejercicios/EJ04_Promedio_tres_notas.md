```psc
Algoritmo Promedio_tres_notas
	Definir Nota1, Nota2, Nota3, promedio Como Real
	
	Escribir "Por favor, ingrese la Nota 1:"
	Leer Nota1
	Escribir "Por favor, ingrese la Nota 2:"
	Leer Nota2
	Escribir "Por favor, ingrese la Nota 3:"
	Leer Nota3
	
	promedio <- (Nota1 + Nota2 + Nota3) / 3
	Escribir "Su promedio es: ", promedio 
	Si promedio >= 3.0 Entonces
		Escribir "Aprobado."
	SiNo
		Escribir "Reprobado."
	FinSi
FinAlgoritmo
```
