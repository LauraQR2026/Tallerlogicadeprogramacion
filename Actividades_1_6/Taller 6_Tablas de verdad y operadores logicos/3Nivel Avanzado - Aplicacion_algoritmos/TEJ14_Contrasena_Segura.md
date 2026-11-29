```psc
Algoritmo Contrasena_Segura
		Definir longitud_ok Como Logico
		Definir tiene_mayuscula Como Logico
		Definir tiene_numero Como Logico
		Definir tiene_especial Como Logico
		
		Escribir "¿Tiene al menos 8 caracteres? (Verdadero/Falso):"
		Leer longitud_ok
		Escribir "¿Tiene al menos una mayuscula? (Verdadero/Falso):"
		Leer tiene_mayuscula
		Escribir "¿Tiene al menos un número? (Verdadero/Falso):"
		Leer tiene_numero
		Escribir "¿Tiene al menos un caracter especial? (Verdadero/Falso):"
		Leer tiene_especial
		
		Si longitud_ok Y tiene_mayuscula Y tiene_numero Y tiene_especial Entonces
			Escribir "La contraseña es segura."
		SiNo
			Escribir "La contraseña NO es segura..."
		FinSi
FinAlgoritmo
```
