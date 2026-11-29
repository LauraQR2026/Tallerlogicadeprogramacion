```psc
Algoritmo Aprobacion_Credito
		Definir ingresos_mayores_1000 Como Logico
		Definir sin_deudas Como Logico
		Definir tiene_fiador Como Logico
		
		Escribir "¿Tiene ingresos mayores a 1000? (Verdadero/Falso):"
		Leer ingresos_mayores_1000
		Escribir "¿Esta sin deudas? (Verdadero/Falso):"
		Leer sin_deudas
		Escribir "¿Tiene fiador? (Verdadero/Falso):"
		Leer tiene_fiador
		
		Si (ingresos_mayores_1000 Y sin_deudas) O (tiene_fiador) Entonces
			Escribir "Credito aprobado."
		SiNo
			Escribir "Credito NO aprobado."
		FinSi
FinAlgoritmo
```
