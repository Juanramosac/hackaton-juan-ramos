# Agenda de Contactos

Aplicación de escritorio en Java (Swing) para gestionar una agenda de hasta 10 contactos.

**Autor:** Juan Ramos

## Funcionalidades

- Añadir contacto (nombre, apellido y teléfono).
- Buscar un contacto por nombre y apellido.
- Modificar el teléfono de un contacto.
- Eliminar un contacto (con confirmación).
- Comprobar si un contacto existe.
- Listar los contactos ordenados por nombre y apellido.
- Consultar el espacio libre y si la agenda está llena.

### Reglas de validación

- El nombre y el apellido son obligatorios.
- No se permiten contactos duplicados (mismo nombre y apellido, sin importar mayúsculas).
- El teléfono debe tener 10 dígitos, con o sin el prefijo `+57`. Ejemplo: `3001234567`.
- Capacidad máxima: 10 contactos.

## Requisitos

- Java JDK 17 o superior.

## Cómo ejecutar

### Opción 1: IntelliJ IDEA

1. `File > Open` y seleccionar la carpeta del proyecto.
2. Si lo solicita, configurar un JDK 17 o superior en `File > Project Structure > Project > SDK`.
3. Abrir `src/Main.java` y ejecutar el método `main`.

### Opción 2: Consola

Desde la carpeta raíz del proyecto:

```bash
javac -encoding UTF-8 -d out src/*.java
java -cp out Main
```

## Estructura del proyecto

```
AgendaContactos/
├── src/
│   ├── Main.java            # Punto de entrada: crea la agenda y abre la ventana
│   ├── Agenda.java          # Lógica de la agenda (añadir, buscar, eliminar, listar...)
│   ├── Contacto.java        # Modelo de contacto y validaciones
│   └── VentanaAgenda.java   # Interfaz gráfica (Swing)
├── AgendaContactos.iml      # Módulo de IntelliJ
└── README.md
```
