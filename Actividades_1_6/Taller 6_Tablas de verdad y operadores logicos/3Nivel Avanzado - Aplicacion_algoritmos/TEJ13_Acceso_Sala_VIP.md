```psc
Algoritmo Acceso_Sala_VIP
		Definir tiene_invitacion Como Logico
		Definir es_mayor Como Logico
		Definir es_socio Como Logico
		Definir acompanado_menores Como Logico
		
		Escribir "¿Tiene invitacion? (Verdadero/Falso):"
		Leer tiene_invitacion
		Escribir "¿Es mayor de edad? (Verdadero/Falso):"
		Leer es_mayor
		Escribir "¿Es socio del club? (Verdadero/Falso):"
		Leer es_socio
		Escribir "¿Esta acompañado de menores? (Verdadero/Falso):"
		Leer acompanado_menores
		
		Si (tiene_invitacion Y es_mayor) O (es_socio Y NO(acompanado_menores)) Entonces
			Escribir "Puede entrar a la sala VIP"
		SiNo
			Escribir "No puede entrar a la sala VIP"
		FinSi
FinAlgoritmo
```
