```psc
Algoritmo Login
	Definir password Como Caracter
	Definir intentos Como Entero
	Definir acceso Como Logico
	intentos <- 0
	acceso <- Falso
	Mientras intentos < 3 Y NO acceso Hacer
		Escribir "Digite la contraseña:"
		Leer password
		Si password = "12345" Entonces
            acceso = Verdadero
		Sino
            intentos <- intentos + 1
			Escribir "Contraseña incorrecta. Intento ", intentos, " de 3"
		FinSi
	FinMientras
	Si acceso Entonces
		Escribir "Bienvenido"
	Sino
		Escribir "Cuenta bloqueada"
		FinSi
FinAlgoritmo
```
