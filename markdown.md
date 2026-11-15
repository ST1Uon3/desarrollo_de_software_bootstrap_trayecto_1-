# Actividad Team Leader: Página de menú con Bootstrap 5

## Descripción general

En esta actividad construí una página web de **menú** (hamburguesas y sandwichs) usando **HTML, Bootstrap 5.3.3 y un poco de JavaScript**. La página muestra los productos en tarjetas, permite cambiar entre **modo claro y modo oscuro** y tiene un **footer** con información en tres columnas.

## Estructura de la página

```
body
├── main
│   └── .container
│       ├── .row  → selectores (idioma y color)
│       ├── .row  → 4 tarjetas de productos
│       └── .row  → 4 tarjetas de productos
└── footer
    └── .container
        └── .row → 3 columnas de texto
```

### 1. Selectores superiores

Dos `<select>` con la clase `form-select`, cada uno dentro de una columna `col-md-6`, para que queden **en la misma fila** en pantallas medianas o grandes:

- **Idioma:** Español u otro (aún sin funcionalidad).
- **Color:** Modo Claro o Modo Oscuro (con funcionalidad en JavaScript).

### 2. Tarjetas de productos

Hay 8 productos distribuidos en 2 filas de 4 tarjetas (`col-md-3`). Cada tarjeta incluye:

- Imagen (`img-fluid`)
- Precio y nombre (`h5`)
- Descripción (`p`)
- Botón **Comprar** (`btn btn-danger w-100`)

| Producto | Precio |
|---|---|
| BBQ Crunch | $8.900 |
| Kentucky Sandwich | $15.900 |
| Combo BBQ Crunch | $15.900 |
| Kentucky Coronel Sandwich | $16.900 |
| Combo Kentucky Sandwich | $21.900 |
| Combo Kentucky Coronel Sandwich | $22.900 |
| Sandwich Crispy BBQ | $23.900 |
| Combo Sandwich Crispy BBQ | $29.900 |

### 3. Footer

El `footer` va **por fuera** del `container`, y el `container` va **dentro del footer**. Así el fondo del footer puede ocupar todo el ancho de la pantalla, mientras el contenido queda centrado. Dentro hay un `row` con tres columnas `col-md-4`.

## Conceptos aplicados

### Sistema de grillas de Bootstrap

La jerarquía siempre es `container` → `row` → `col`. Con `col-md-6` o `col-md-3`, las columnas se muestran lado a lado desde 768px de ancho; por debajo se apilan.

### Botones siempre abajo de la tarjeta

Para que los botones queden alineados al fondo aunque las descripciones tengan distinta longitud, se combinan tres clases:

```html
<div class="card h-100">
    <div class="card-body d-flex flex-column">
        ...
        <button class="btn btn-danger w-100 mt-auto">Comprar</button>
    </div>
</div>
```

- `h-100` en la tarjeta: todas las tarjetas de la fila miden lo mismo.
- `d-flex flex-column` en el `card-body`: el contenido se apila en columna flexible.
- `mt-auto` en el botón: el margen superior automático lo empuja al fondo.

### Modo claro / oscuro

Bootstrap 5.3 soporta temas mediante el atributo `data-bs-theme`. Con JavaScript, al cambiar el selector se modifica ese atributo en el `body`:

```javascript
const selectColor = document.getElementById("select-color");

selectColor.addEventListener("change", (e) => {
    let modo = e.target.value;
    document.body.setAttribute("data-bs-theme", modo);
});
```


## Qué aprendí

- Cómo organizar una página con la jerarquía `container → row → col`.
- Cómo alinear elementos al fondo de una tarjeta con Flexbox y las utilidades de Bootstrap.
- Dónde colocar el `container` respecto al `footer`.
- Cómo cambiar el tema de la página con `data-bs-theme` y JavaScript.
- A revisar el código con detalle para encontrar errores de tipeo y de versiones.


nota: este archivo.md fue hecho con ayuda de inteligencia artificial.
