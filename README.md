# Refactoring Lab – Antipatrones de Diseño

## Descripción del Proyecto

Este proyecto tiene como objetivo identificar y refactorizar un antipatrón de diseño conocido como God Object, aplicando el Principio de Responsabilidad Única (SRP) para mejorar la organización, mantenibilidad y escalabilidad del sistema.

El sistema simula la gestión básica de una biblioteca, incluyendo libros, socios, préstamos y reportes.

---

## Antipatrón Identificado: God Object

El antipatrón God Object se presenta cuando una sola clase concentra múltiples responsabilidades del sistema.
En este caso, la clase `GestorBiblioteca`:

* Maneja libros
* Maneja socios
* Maneja préstamos
* Genera reportes

### Problemas del God Object:

* Alto acoplamiento
* Difícil mantenimiento
* Baja reutilización
* Complicado de probar

---

## Análisis de Responsabilidades

La clase `GestorBiblioteca` tiene 4 razones distintas para cambiar:

1. Gestión de libros

    * Agregar libros
    * Buscar libros
    * Listar disponibles

2. Gestión de socios

    * Registrar socios
    * Validar información

3. Gestión de préstamos

    * Prestar libros
    * Devolver libros

4. Generación de reportes

    * Mostrar estado del sistema

---

## Solución Aplicada: Principio de Responsabilidad Única (SRP)

Se aplicó el SRP, que establece que:

> “Una clase debe tener una única razón para cambiar.”

---

## Arquitectura del Sistema (Después de la Refactorización)

El sistema fue dividido en clases especializadas:

### Clases de Dominio

* `Libro`
* `Socio`

### Clases de Lógica

* `CatalogoLibros` → Manejo de libros
* `RegistroSocios` → Manejo de socios
* `ServicioPrestamos` → Manejo de préstamos
* `GeneradorReportes` → Generación de reportes

### Relaciones

* `ServicioPrestamos` depende de:

    * `CatalogoLibros`
    * `RegistroSocios`

* `GeneradorReportes` depende de:

    * `CatalogoLibros`
    * `RegistroSocios`
    * `ServicioPrestamos`

✔ Se utilizó inyección de dependencias por constructor, lo que mejora:

* Testeo
* Desacoplamiento
* Flexibilidad

---
## Cómo ejecutar el Proyecto

### 📌 Requisitos

* Java JDK 17+
* Maven 3.8+

### Comandos

```bash
mvn compile
mvn exec:java
```

---

## Evidencia de Ejecución

### Antes (God Object)

![img_2.png](Godobject.png)

Ejemplo esperado:

```
Libro agregado: Clean Code
Libro agregado: Design Patterns
Socio registrado: Ana Torres
Prestamo realizado: libro L01 a socio S01
=== REPORTE BIBLIOTECA ===
Libros registrados: 2
Libros disponibles: 1
Socios registrados: 1
Prestamos activos: 1
==========================
Libro devuelto: Clean Code
=== REPORTE BIBLIOTECA ===
Libros registrados: 2
Libros disponibles: 2
Socios registrados: 1
Prestamos activos: 1
==========================
```

---

### Después (Refactorización con SRP)

![img_1.png](Refactor.png)

Muestra la misma salida que antes, evidenciando que la refactorización no cambió la funcionalidad.

---

## Verificación del Proyecto

* Compila correctamente con Maven
* Mantiene la funcionalidad original
* Aplica correctamente SRP 
* Usa inyección por constructor 
* Se eliminó el uso de `String[]` en favor de clases de dominio

---

## Commits Realizados

1. `feat: implementar GestorBiblioteca como God Object (version inicial)`
2. `feat: agregar clases de dominio Libro y Socio`
3. `refactor: dividir GestorBiblioteca en CatalogoLibros, RegistroSocios, ServicioPrestamos y GeneradorReportes`

---

## Conclusión

La refactorización permitió transformar un diseño monolítico en una arquitectura modular basada en principios SOLID, específicamente el SRP.

Esto mejora significativamente:

* La mantenibilidad
* La escalabilidad
* La claridad del código
