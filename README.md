# Calculadora-interfaz
Apunte sobre la interfaz de una calculadora en Python

# Descripción
Este apunte explica el desarrollo de la interfaz gráfica de una calculadora utilizando Python y la librería Flet.

La interfaz cuenta con un área de texto (display) donde se muestran los números presionados y botones que permiten ingresar valores mediante eventos onclick.

# Interfaz de la calculadora
La calculadora está compuesta por:
- Un display que muestra los números ingresados.
- Un conjunto de botones organizados en una cuadrícula.
- Un layout principal usando Column para ordenar los elementos.

# Evento onclick
Cada botón de la calculadora tiene asignado un evento `on_click`.  
Cuando el usuario presiona un botón, se ejecuta una función que recibe el evento y obtiene el valor del botón usando la propiedad `data`.

# Escritura en el área de texto
El valor del botón presionado se concatena en el display, permitiendo que los números aparezcan conforme se van presionando los botones.  
Después de modificar el texto, se actualiza la interfaz con `page.update()`.

# Conclusión
Este desarrollo permite crear una base funcional de una calculadora, mostrando cómo se manejan eventos y se actualiza la interfaz gráfica en Python.
