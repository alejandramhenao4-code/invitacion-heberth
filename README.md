# Invitación interactiva de grado de Heberth

Invitación web interactiva para celebrar el grado de **Heberth F. Martínez Velásquez** como **Magíster en Ciencia de Datos**. El proyecto está construido con HTML, CSS y JavaScript puro, sin dependencias externas.

## Sitio publicado

La invitación está disponible en:

<https://alejandramhenao4-code.github.io/invitacion-heberth/>

## Funcionalidades realizadas

- Sobre animado que se abre al tocar la mano esquelética con la varita.
- Tarjeta con destinatario personalizado mediante un parámetro en la URL.
- Búhos animados que se transforman en estrellas al seleccionarlos.
- Botones para mostrar un mensaje especial y los detalles del evento.
- Opción para cerrar el sobre y repetir la animación.
- Diseño adaptable a pantallas de escritorio y dispositivos móviles.
- Navegación mediante teclado y reducción de movimiento según las preferencias del dispositivo.
- Fecha del evento resaltada en color coral sobre un fondo dorado claro.

## Datos del evento

- **Fecha:** Viernes 28 de agosto de 2026
- **Hora:** 8:45 p. m.
- **Lugar:** Bohío Restaurante
- **Dirección:** Av. 9 Nte #15N-40, Granada, Cali

## Estructura del proyecto

```text
.
|-- index.html
|-- README.md
`-- assets/
    |-- buho-cafe-hd.png
    |-- buho-dorado-hd.png
    `-- mano-varita-hd.png
```

Toda la estructura, los estilos y el comportamiento de la invitación se encuentran en `index.html`. Las imágenes utilizadas por las animaciones están en `assets/`.

## Invitaciones personalizadas

El destinatario se selecciona con el parámetro `invitado`:

```text
https://alejandramhenao4-code.github.io/invitacion-heberth/?invitado=CLAVE
```

| Clave | Destinatario |
| --- | --- |
| `heberth` | Heberth |
| `alejandra` | Alejandra |
| `andrea` | Andrea |
| `elsa` | Elsa |
| `mario` | Mario |
| `fabian` | Fabian |
| `grisman` | Grisman |
| `diana` | Diana |
| `daniela` | Daniela |
| `leonardo-esposa` | Leonardo y esposa |
| `andres` | Andrés |
| `bryan-carolina` | Bryan y Carolina |
| `jhossan` | Jhossan |
| `ernesto` | Ernesto |
| `carlos-laura` | Carlos y Laura |
| `chinazos` | Chinazos |

Si la clave no existe o no se incluye el parámetro, la tarjeta muestra **Ti** como destinatario.

### Enlaces agregados recientemente

- Carlos y Laura: <https://alejandramhenao4-code.github.io/invitacion-heberth/?invitado=carlos-laura>
- Chinazos: <https://alejandramhenao4-code.github.io/invitacion-heberth/?invitado=chinazos>

## Agregar un nuevo invitado

1. Abrir `index.html`.
2. Buscar el objeto `recipients` dentro del bloque `<script>`.
3. Agregar una nueva relación entre la clave de URL y el nombre visible:

```javascript
const recipients = {
  // Invitados existentes...
  'nueva-clave': 'Nombre del invitado'
};
```

4. Compartir el enlace usando la nueva clave:

```text
https://alejandramhenao4-code.github.io/invitacion-heberth/?invitado=nueva-clave
```

Se recomienda usar claves en minúsculas, sin espacios ni tildes, y separar las palabras con guiones.

## Ejecución local

No se requiere instalación. Se puede abrir `index.html` directamente en un navegador. Para probar un destinatario específico, añadir el parámetro correspondiente a la ruta local:

```text
index.html?invitado=carlos-laura
```

## Publicación

El proyecto se publica con **GitHub Pages** desde la rama `main`. Después de enviar un cambio al repositorio, GitHub ejecuta el flujo `pages build and deployment`; la actualización puede tardar unos minutos en aparecer en el sitio público.

## Verificaciones realizadas

- Validación de errores de HTML, CSS y JavaScript desde VS Code.
- Comprobación del diseño en una pantalla móvil de 390 x 844 píxeles.
- Verificación de ausencia de desbordamiento horizontal.
- Prueba de los destinatarios personalizados en el sitio publicado.
- Confirmación visual de la fecha destacada en GitHub Pages.