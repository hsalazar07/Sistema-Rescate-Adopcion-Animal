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

## Autor

Hugo Aldayr Salazar Acebo  
Universidad Técnica de Manabí  
Desarrollo de Sistemas Informáticos - 2026
