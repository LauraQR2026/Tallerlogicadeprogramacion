```psc
Algoritmo Elegibilidad_Beca
		Definir promedio Como Real
		Definir materias_reprobadas Como Entero
		Definir publicaciones Como Entero
		Definir promedio_ge_8_5 Como Logico
		Definir sin_reprobadas Como Logico
		Definir promedio_ge_9_0 Como Logico
		Definir tiene_publicaciones Como Logico
		
		Escribir "Ingrese su promedio:"
		Leer promedio
		Escribir "Ingrese cantidad de materias reprobadas:"
		Leer materias_reprobadas
		Escribir "Ingrese cantidad de publicaciones:"
		Leer publicaciones
		
		promedio_ge_8_5 = promedio >= 8.5
		sin_reprobadas = materias_reprobadas = 0
		promedio_ge_9_0 = promedio >= 9.0
		tiene_publicaciones = publicaciones >= 2
		
		Si (promedio_ge_8_5 Y sin_reprobadas) O (promedio_ge_9_0 Y tiene_publicaciones) Entonces
			Escribir "Es elegible para la beca."
		SiNo
			Escribir "No es elegible para la beca."
		FinSi
FinAlgoritmo
```
