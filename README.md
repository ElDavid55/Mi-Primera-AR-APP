# Calculadora Chida en Python

 Una practica de programación en Python que implementa una calculadora básica en la terminal. Permite realizar operaciones de suma, resta, multiplicación y división usando funciones y un menu interactivo.

---

## Descripcion

Este programa solicita dos números al usuario al inicio y luego muestra un menú de operaciones en un bucle continuo. El usuario elige la operación que desea realizar y el programa muestra el resultado. El ciclo se repite hasta que el usuario elige la opción de salir.

---

## ¿Como funciona?

1. El programa pide al usuario que ingrese dos numeros.
2. Se muestra el menú con las operaciones disponibles.
3. El usuario escribe el número de la opción deseada.
4. Se muestra el resultado de la operación.
5. El menú vuelve a aparecer hasta que el usuario elija.

---

## Requisitos

| Requisito  | Detalle                        |
|------------|--------------------------------|
| Lenguaje   | Python 3.x                     |
| Librerías  | Ninguna (solo Python estándar) |
| Sistema    | Windows / Mac / Linux          |
---



##  Codigo completo

```python
numero1 = int(input("Ingrese el primer numero: "))
numero2 = int(input("Ingrese el segundo numero: "))

def sumar(numero1, numero2):
    return numero1 + numero2

def restar(numero1, numero2):
    return numero1 - numero2

def multiplicar(numero1, numero2):
    return numero1 * numero2

def dividir(numero1, numero2):
    return numero1 / numero2

while True:
    print("Calculadora chida")
    print("1. Sumar")
    print("2. Restar")
    print("3. Multiplicar")
    print("4. Dividir")
    print("5. Salir")
    opcion = input("Ingrese la opcion a elegir: ")

    if opcion == "1":
        resultado = sumar(numero1, numero2)
        print(f"El resultado de la Suma es {resultado}")
    elif opcion == "2":
        resultado = restar(numero1, numero2)
        print(f"El resultado de la Resta es {resultado}")
    elif opcion == "3":
        resultado = multiplicar(numero1, numero2)
        print(f"El resultado de la Multiplicacion es {resultado}")
    elif opcion == "4":
        resultado = dividir(numero1, numero2)
        print(f"El resultado de la Division es {resultado}")
    elif opcion == "5":
        print("Adios.....")
        break
    else:
        print("Esa opcion no existe :C")
```

---


## Imagen

![imagen](imangensita.png)

---


##  Ejemplo de ejecucion

```
Ingrese el primer numero: 10
Ingrese el segundo numero: 5

Calculadora chida
1. Sumar
2. Restar
3. Multiplicar
4. Dividir
5. Salir
Ingrese la opcion a elegir: 1
El resultado de la Suma es 15

Calculadora chida
1. Sumar
2. Restar
3. Multiplicar
4. Dividir
5. Salir
Ingrese la opcion a elegir: 4
El resultado de la Division es 2.0

Calculadora chida
...
Ingrese la opcion a elegir: 5
Adios.....
```



## Conceptos de programación aplicados

| Concepto               | Uso en el proyecto                                        |
|------------------------|-----------------------------------------------------------|
| Variables              | Guardar los numeros ingresados y el resultado             |
| `input()` / `int()`    | Leer y convertir los datos del usuario                    |
| Funciones (`def`)      | Separar cada operacion en su propia función               |
| Ciclo `while True`     | Mantener el menu activo hasta que el usuario salga        |
| Condicionales `if/elif`| Detectar que opción eligió el usuario                     |
| `break`                | Salir del ciclo cuando se elige la opcion 5               |
| f-strings              | Mostrar el resultado de forma legible en pantalla         |

---



##  Posibles mejoras futuras

- [ ] Permitir ingresar nuevos números en cada operación
- [ ] Agregar validación para evitar división entre cero
- [ ] Agregar operación de potencia y raíz cuadrada
- [ ] Crear historial de operaciones realizadas

---

