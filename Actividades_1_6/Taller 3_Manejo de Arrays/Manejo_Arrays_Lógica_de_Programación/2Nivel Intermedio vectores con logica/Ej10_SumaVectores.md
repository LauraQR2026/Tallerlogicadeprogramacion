```psc
Algoritmo SumaVectores
	Definir Vec1, Vec2, Vec3, i Como Entero
	Dimensionar Vec1[5]
	Dimensionar Vec2[5]
	Dimensionar Vec3[5]
	
	Escribir "Primer vector."
	Para i <- 1 Hasta 5 Hacer
		Escribir "Por favor ingrese un número ", i, ":"
		Leer Vec1[i]
	FinPara
	Escribir "Segundo vector."
	Para i <- 1 Hasta 5 Hacer
		Escribir "Por favor ingrese un número ", i, ":"
		Leer Vec2[i]
	FinPara
	Para i <- 1 Hasta 5 Hacer
		Vec3[i] <- Vec1[i] + Vec2[i]
	FinPara
	Escribir "La suma es: "
	Para i <- 1 Hasta 5 Hacer
		Escribir Sin Saltar Vec3[i], " "
	FinPara
FinAlgoritmo
```
