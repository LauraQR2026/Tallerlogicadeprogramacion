```psc
Algoritmo ContarNumerosPares
	//Leer 10 números enteros en un vector y contar cuántos son pares y 
	//cuántos son impares. Mostrar ambos resultados.
	Definir cant, num, numeros_pares, numeros_impares, i Como Entero
	numeros_pares = 0
	numeros_impares = 0
	Dimensionar numero(10)
	
	para i = 1 Hasta 10 Con Paso 1 Hacer
		Escribir "Ingrese un número ", i
		Leer numero(i)
	FinPara
	Para i <- 1 Hasta 10 Con Paso 1 Hacer
		si numero(i) % 2 = 0 Entonces
			numeros_pares <- numeros_pares + 1
		SiNo
			numeros_impares <- numeros_impares + 1
		FinSi
	FinPara
	Escribir "Los números pares son:  ", numeros_pares
	Escribir "Los números impares son: ", numeros_impares
FinAlgoritmo
```
