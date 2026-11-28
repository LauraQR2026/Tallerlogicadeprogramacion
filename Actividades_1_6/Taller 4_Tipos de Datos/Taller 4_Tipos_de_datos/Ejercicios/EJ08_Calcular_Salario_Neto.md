```psc
Algoritmo Calcular_Salario_Neto
	Definir Salario_bruto, porcentaje_descuento, Salario_final Como Real
	
	Escribir "Señor empleado, por favor ingrese su salario:"
	Leer Salario_bruto 
	Escribir "Por favor, digite el porcentaje de descuento:"
	Leer Porcentaje_descuento

	Si Porcentaje_descuento > 1 Entonces
		Porcentaje_descuento <- Porcentaje_descuento / 100
	FinSi
	Salario_final <- Salario_bruto - (Salario_bruto * Porcentaje_descuento)
	Escribir "Su salario neto es de: ", Salario_final
FinAlgoritmo
```
