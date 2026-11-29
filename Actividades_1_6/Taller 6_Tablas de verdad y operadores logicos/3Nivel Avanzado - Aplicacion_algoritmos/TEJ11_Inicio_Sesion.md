```psc
Algoritmo Inicio_Sesion
		Definir usuario_correcto Como Logico
		Definir password_correcta Como Logico
		Definir cuenta_bloqueada Como Logico
		Definir correo_verificado Como Logico
		Definir telefono_verificado Como Logico
		
		Escribir "¿El usuario es correcto? (Verdadero/Falso):"
		Leer usuario_correcto
		Escribir "¿La contraseña es correcta? (Verdadero/Falso):"
		Leer password_correcta
		Escribir "¿La cuenta esta bloqueada? (Verdadero/Falso):"
		Leer cuenta_bloqueada
		Escribir "¿Verifico el correo? (Verdadero/Falso):"
		Leer correo_verificado
		Escribir "¿Verifico el telefono? (Verdadero/Falso):"
		Leer telefono_verificado
		
		Si usuario_correcto Y password_correcta Y NO(cuenta_bloqueada) Y (correo_verificado O telefono_verificado) Entonces
			Escribir "Inicio de sesión exitoso."
		SiNo
			Escribir "No se puede iniciar sesión."
		FinSi
FinAlgoritmo
```
