# 🎓 Sistema CRUD con Herencia y Polimorfismo - C++ & Web

¡Bienvenido al sistema de administración de usuarios! Este proyecto implementa un **CRUD completo** con un frontend en **HTML, CSS y JavaScript**, y un backend en **C++** utilizando **Programación Orientada a Objetos (POO)**, **SQLite** y patrones avanzados de diseño.

Este repositorio corresponde a la **Actividad 36: Herencia y polimorfismo**, donde el modelo de datos se ha expandido para especializar los tipos de usuarios (`Alumno`, `Maestro`, `Administrador`), demostrando el poder del polimorfismo en tiempo de ejecución.

---

## 🏗️ Arquitectura y Jerarquía de Clases

El diseño del backend implementa una jerarquía de herencia limpia y utiliza polimorfismo para manejar distintos tipos de usuarios de forma genérica.

### 1. Jerarquía de Herencia
*   **`Usuario` (Clase Abstracta):** Contiene los atributos comunes (`nombre`, `usuario`, `contrasena`, `rol`). Define el método virtual puro `obtenerMenu()`, obligando a las clases derivadas a implementarlo.
*   **`Alumno`:** Hereda de `Usuario`. Su menú incluye opciones como ver calificaciones y materias.
*   **`Maestro`:** Hereda de `Usuario`. Su menú incluye opciones como registrar calificaciones.
*   **`Administrador`:** Hereda de `Usuario`. Su menú incluye opciones de gestión del sistema.

### 2. Polimorfismo en Acción
La base de datos (`BaseDatosSQL`) devuelve una lista de punteros inteligentes a la clase base: `std::vector<std::unique_ptr<Usuario>>`. 

Cuando el servidor recorre esta lista y llama al método `usuario->obtenerMenu()`, **no necesita saber** si el usuario es un alumno, un maestro o un administrador. El compilador resuelve dinámicamente en tiempo de ejecución qué versión del método debe ejecutarse, gracias a la palabra clave `virtual` y el uso de `override` en las clases derivadas.

---

## 🚀 Características Principales

*   **Polimorfismo Dinámico:** Uso de funciones virtuales puras y `unique_ptr` para gestionar distintos tipos de usuarios en una sola colección.
*   **Gestión de Memoria Segura:** Uso de `std::unique_ptr` para evitar fugas de memoria al manejar objetos polimórficos.
*   **Base de Datos SQL:** Integración de SQLite con consultas preparadas.
*   **Frontend Dinámico:** Interfaz web interactiva para registrar y visualizar usuarios.

---

## 📂 Estructura del Proyecto

```text
Mi-Proyecto/
│
├── servidor.cpp       # Código fuente POO con Herencia y Polimorfismo
├── servidor           # Ejecutable compilado
├── data/
│   └── sistema.db     # Base de datos SQLite
│
├── index.html         # Interfaz gráfica del usuario
├── styless.css        # Estilos y diseño
├── app.js             # Lógica del cliente (Fetch API)
│
├── mi.png             # Logo del sistema
└── fondo.gif          # Imagen de fondo
