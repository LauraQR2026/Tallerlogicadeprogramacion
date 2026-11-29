```psc
Algoritmo Combinacion_Y_NO
		Definir tengo_dinero Como Logico
		Definir esta_cerrado Como Logico
		
		Escribir "¿Tiene dinero? (Verdadero/Falso):"
		Leer tengo_dinero
		Escribir "¿La tienda esta cerrada? (Verdadero/Falso):"
		Leer esta_cerrado
		
		Si (tengo_dinero) Y NO (esta_cerrado) Entonces
			Escribir "Puede comprar en la tienda."
		SiNo
			Escribir "No puede comprar."
		FinSi
FinAlgoritmo
```
