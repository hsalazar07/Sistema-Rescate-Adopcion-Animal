# Sistema-Rescate-Adopcion-Animal

Diseño de un sistema de control de rescate y adopción animal aplicando diagramas UML, patrones de diseño, principios SOLID y Gitflow.

## Actividad 1 - Análisis y diseño del sistema

- Diagramas UML de casos de uso, clases y secuencia.
- Arquitectura general del sistema.
- Patrones de diseño Singleton, Observer y Factory Method.
- Principios SOLID y control de versiones mediante Gitflow.

## Actividad 3 - Maquetación estructural HTML5

Se desarrollaron tres páginas con etiquetas semánticas HTML5, sin estilos CSS:

- [index.html](index.html): página principal.
- [reportar.html](reportar.html): formulario de reporte de rescates.
- [rescates.html](rescates.html): listado de casos de ejemplo.

## Actividad 5 - Design System (UI Kit)

Biblioteca de componentes visuales reutilizables para establecer una identidad gráfica uniforme en el sistema de rescate animal. Se utiliza HTML5 y CSS3 puro, sin frameworks ni dependencias externas.

### Archivos

- [ui-kit/index.html](ui-kit/index.html): catálogo de demostración.
- [ui-kit/style.css](ui-kit/style.css): hoja de estilos reutilizables.

### Paleta de colores

| Color | Variable CSS | Código hexadecimal |
| --- | --- | --- |
| Primario | `--color-primario` | `#166534` |
| Secundario | `--color-secundario` | `#475569` |
| Éxito | `--color-exito` | `#15803D` |
| Error | `--color-error` | `#B91C1C` |
| Advertencia | `--color-advertencia` | `#B45309` |

Las variables se definen en `:root`. La tipografía base es Arial, Helvetica, sans-serif. El modelo de cajas utiliza `box-sizing: border-box`.

### Guía de uso de componentes

Para reutilizar los estilos desde una página ubicada en la raíz del repositorio, vincular la hoja CSS:

```html
<link rel="stylesheet" href="ui-kit/style.css">
```

Si la página se encuentra dentro de `ui-kit`, utilizar `href="style.css"`.

#### Botones

La clase `btn` establece el estilo común. Las variantes `btn-primario`, `btn-secundario` y `btn-peligro` distinguen los tipos de acción. Los botones incluyen estados `:hover` y `:focus`.

```html
<button type="button" class="btn btn-primario">
    Registrar rescate
</button>
```

#### Formularios

La clase `campo` aplica estilos comunes a `input`, `select` y `textarea`. Incluye bordes, espaciado interno y un indicador visual al recibir el foco. Cada control debe tener una etiqueta asociada.

```html
<label for="nombre">Nombre del animal</label>
<input type="text" id="nombre" name="nombre" class="campo">
```

#### Tarjetas

La clase `tarjeta` permite presentar información de los animales con sombras y bordes redondeados. La clase `rejilla-tarjetas` organiza las tarjetas en columnas adaptables.

```html
<article class="tarjeta">
    <h3>Max</h3>
    <p>Categoría: Perro</p>
</article>
```

#### Badges de urgencia

- `badge badge-alta`: urgencia alta.
- `badge badge-media`: urgencia media.
- `badge badge-baja`: urgencia baja.

```html
<span class="badge badge-alta">Urgencia alta</span>
```

#### Alertas

Las variantes `alerta-exito`, `alerta-advertencia` y `alerta-error` complementan la clase común `alerta`.

```html
<div class="alerta alerta-exito">
    <strong>Éxito:</strong> Ejemplo de registro satisfactorio.
</div>
```

### Diseño adaptable y accesibilidad

Se emplean CSS Grid, Flexbox y media queries para adaptar la distribución a computadoras, tablets y celulares. Se incorporan etiquetas descriptivas, indicadores de enfoque y textos que complementan los colores de urgencia. También se contempla la preferencia de movimiento reducido.

### Cómo visualizar el proyecto

1. Clonar o descargar el repositorio.
2. Ingresar a la carpeta `ui-kit`.
3. Abrir `index.html` en un navegador web.
4. Explorar los componentes y comprobar sus estados visuales con el cursor y la tecla Tab.

La página es una demostración visual: los casos son ejemplos, los botones de muestra no ejecutan operaciones reales y el formulario no almacena información en una base de datos.

### Control de versiones

- `master`: rama principal.
- `develop`: rama de integración.
- `feature/ui-kit`: rama de desarrollo de la Actividad 5.

## Actividad 6 - Implementación de Diseño Adaptable y Layout

Se integró la biblioteca de componentes UI desarrollada en la Actividad 5 en las tres páginas estructurales del Sistema de Control de Rescate y Adopción Animal. Se aplicaron técnicas de diseño adaptable utilizando HTML5 y CSS3 puro, sin frameworks externos.

### Archivos desarrollados y modificados

- [index.html](index.html): Dashboard con tarjetas de resumen y servicios.
- [reportar.html](reportar.html): formulario adaptable de reporte de rescates.
- [rescates.html](rescates.html): tabla adaptable y resumen de los casos.
- [layout.css](layout.css): hoja de estilos complementaria para el diseño adaptable.
- [ui-kit/style.css](ui-kit/style.css): biblioteca de componentes reutilizada de la Actividad 5.

### Tecnologías utilizadas

- HTML5 semántico.
- CSS3 y variables CSS.
- Flexbox.
- CSS Grid.
- Media Queries.
- Chrome DevTools.
- Validadores HTML y CSS del W3C.
- Git y GitHub.

### Integración del UI Kit

Se reutilizaron los colores corporativos, botones, tarjetas, campos de formulario, badges de urgencia y alertas definidos en la Actividad 5.

Las tres páginas incorporan la metaetiqueta viewport y vinculan las hojas de estilos ui-kit/style.css y layout.css.

### Diseño adaptable

Se implementaron puntos de ruptura para adaptar la distribución del contenido a diferentes tamaños de pantalla.

| Dispositivo | Ancho de pantalla | Distribución de tarjetas |
| --- | --- | --- |
| Escritorio | Desde 1025 px | Tres columnas |
| Tablet | De 768 a 1024 px | Dos columnas |
| Celular | Hasta 767 px | Una columna |

En dispositivos móviles, el menú se organiza verticalmente, los formularios se ajustan al ancho disponible y los registros de la tabla se presentan como bloques verticales para evitar el desplazamiento horizontal.

### Pruebas realizadas

Se utilizó Chrome DevTools para comprobar el diseño en las siguientes resoluciones:

- Escritorio: 1366 x 768 px.
- Tablet: 820 x 1180 px.
- Celular: 390 x 844 px.

Se verificó la ausencia de desbordamiento horizontal en las tres páginas a una resolución móvil de 390 px.

También se comprobó la validación de campos obligatorios, el ingreso de datos, la limpieza del formulario y el envío mediante el método GET.

### Validaciones W3C

| Archivo | Errores | Advertencias |
| --- | --- | --- |
| index.html | 0 | 0 |
| reportar.html | 0 | 0 |
| rescates.html | 0 | 0 |
| layout.css | 0 | 8 |

Durante la validación de rescates.html se detectaron atributos role redundantes o no permitidos en la tabla. Se corrigieron y se comprobó nuevamente su presentación adaptable.

Las advertencias de layout.css corresponden a la limitación del validador para comprobar estáticamente los valores dinámicos de las variables CSS.

### Cómo visualizar el sistema

1. Clonar o descargar el repositorio.
2. Abrir index.html de la carpeta principal en un navegador web.
3. Navegar entre Inicio, Reportar rescate y Consultar rescates.
4. Utilizar F12 para comprobar el diseño en diferentes resoluciones.

El sistema continúa siendo un prototipo académico. El formulario valida los datos y permite la navegación hacia la página de rescates, pero todavía no almacena registros en una base de datos.

### Control de versiones de la Actividad 6

- Rama de trabajo: feature/responsive-layout.
- Rama de integración: develop.
- Gestión de cambios mediante Git y GitHub.

## Autor

Hugo Aldayr Salazar Acebo  
Universidad Técnica de Manabí  
Desarrollo de Sistemas Informáticos - 2026
