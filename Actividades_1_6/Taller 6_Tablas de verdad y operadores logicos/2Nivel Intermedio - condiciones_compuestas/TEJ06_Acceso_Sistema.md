```psc
Algoritmo AccesoASistema
		Definir password_correcta Como Logico
		Definir cuenta_bloqueada Como Logico
		
		Escribir "¿La contraseña es correcta? (Verdadero/Falso):"
		Leer password_correcta
		Escribir "¿La cuenta esta bloqueada? (Verdadero/Falso):"
		Leer cuenta_bloqueada
		
		Si (password_correcta) Y NO (cuenta_bloqueada) Entonces
			Escribir "Acceso permitido."
		SiNo
			Escribir "Acceso denegado."
		FinSi
FinAlgoritmo
```
