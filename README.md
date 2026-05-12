# [🎥 Explicación funciones Javascript](https://youtu.be/kG-qUAPTPUQ)

# ANDURIL INDUSTRIES — MACHINE SHOP INVENTORY SYSTEM

Sistema de gestión de inventario desarrollado en JavaScript para controlar partes y componentes de una machine shop industrial enfocada en sistemas autónomos.

---

# 📋 Descripción

Este proyecto simula un sistema de inventario para una bodega industrial de Anduril Industries.

La aplicación permite:

* Visualizar partes disponibles
* Registrar entradas y salidas de inventario
* Calcular el valor total del inventario
* Verificar alertas de stock mínimo
* Controlar capacidad máxima de almacenamiento
* Mostrar porcentajes de ocupación
* Llevar historial de movimientos

La interfaz gráfica y el DOM ya están implementados.
El objetivo principal del ejercicio es implementar y comprender las funciones principales de lógica en JavaScript.

---

# 🧠 Conceptos aplicados

Este proyecto utiliza conceptos fundamentales de JavaScript:

* Variables
* Funciones
* Objetos
* Arreglos
* Ciclos `for`
* Condicionales
* Operadores aritméticos
* Operadores de comparación
* Métodos de arreglos (`find`, `filter`, `forEach`)
* Manipulación del DOM
* Booleanos (`true` / `false`)

---

# 📦 Estructura de datos

El sistema utiliza un arreglo global llamado `partes`.

Cada objeto representa una parte física del inventario:

```javascript
{
    id: "AND-MECH-001",
    nombre: "Actuador Lineal 24V DC",
    categoria: "mecanica",
    cantidad: 45,
    cantidad_minima: 10,
    capacidad_maxima: 100,
    precio_unitario: 320.50
}
```

---

# ⚙️ Funciones implementadas

---

## 1. calcularValorParte(parte)

Calcula el valor monetario total de una parte.

### Fórmula

```javascript
cantidad * precio_unitario
```

### Ejemplo

```javascript
calcularValorParte(parte)
```

Retorna:

```javascript
14422.5
```

---

## 2. calcularTotalInventario(listado)

Recorre todas las partes del inventario y suma su valor total.

### Conceptos utilizados

* Ciclo `for`
* Acumuladores
* Reutilización de funciones

### Resultado

Devuelve el valor completo del inventario.

---

## 3. registrarEntrada(idParte, cantidad)

Registra nuevas unidades en el inventario.

### Características

* Busca la parte por ID
* Suma unidades
* Evita superar la capacidad máxima usando `Math.min()`

### Retorno

```javascript
true  // operación exitosa
false // error
```

---

## 4. registrarSalida(idParte, cantidad)

Retira unidades del inventario.

### Validaciones

* Verifica que exista la parte
* Verifica stock suficiente
* Evita cantidades negativas

### Resultado

Actualiza el stock disponible.

---

## 5. calcularPorcentajeOcupacion(parte)

Calcula el porcentaje de ocupación del almacenamiento.

### Fórmula

```javascript
(parte.cantidad / parte.capacidad_maxima) * 100
```

### Ejemplo

```javascript
50%
```

---

## 6. verificarStockMinimo(parte)

Verifica si una parte alcanzó el límite mínimo de stock.

### Comparación

```javascript
parte.cantidad <= parte.cantidad_minima
```

### Resultado

```javascript
true  // bajo stock
false // stock normal
```

---

# 🖥️ Funcionalidades del sistema

El sistema incluye:

* Panel de inventario
* Filtros por categoría
* Indicadores visuales de alerta
* Historial de movimientos
* Cálculo automático del valor total
* Barras de ocupación
* Actualización dinámica de interfaz

---

# 🚀 Inicialización del sistema

El sistema ejecuta automáticamente:

```javascript
actualizarReloj();
poblarSelectParte();
renderizarListaPartes(partes);
renderizarLog();
```

Esto:

* Actualiza el reloj UTC
* Carga el selector de partes
* Renderiza inventario
* Muestra historial

---

# 📁 Tecnologías utilizadas

* JavaScript Vanilla
* HTML
* CSS
* Manipulación del DOM

---

# 🎯 Objetivo educativo

Este proyecto fue diseñado para practicar:

* Lógica de programación
* Gestión de inventarios
* Manipulación de arreglos y objetos
* Programación modular
* Interacción con interfaces web

---

# 📌 Autor

Proyecto académico orientado al aprendizaje de JavaScript y estructuras de datos.
