```psc
Algoritmo Contar_pares_impares
	Definir i, pares, impares, v Como Entero
	Dimensionar v[5]
	
	Para i <- 1 Hasta 5 Hacer
		Escribir "Digite el número ", i, ":"
		Leer v[i]
	FinPara
	pares = 0
	impares = 0
	Para i <- 1 Hasta 5 Hacer
		si v[i] mod 2 = 0 Entonces
			pares <- pares + 1
		SiNo
			impares <- impares + 1
		FinSi
	FinPara
	Escribir "Cantidad de pares: ", pares
	Escribir "Cantidad de impares: ", impares
FinAlgoritmo
```
