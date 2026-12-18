# GestixHome – landing (index.html)

Sitio de una sola página (HTML/CSS/JS puro), publicado en GitHub Pages. Responder en español; cambios puntuales.

## Regla fija: franja "Familia Gestix" (footer)

En el footer, entre las columnas y la línea de copyright, va la franja de la familia Gestix, delimitada por
`FAMILIA GESTIX · inicio` / `FAMILIA GESTIX · fin` (un bloque en el CSS y otro en el HTML).
Es **el mismo código en las 3 webs** (soyleomunoz/gestixpro, soyleomunoz/gestixgo, soyleomunoz/gestixhome):

- Línea 1: "Parte de la familia Gestix." · Línea 2: "Tres empresas hermanas que comparten una misma forma de trabajar: orden, tecnología y trato directo."
- Orden fijo: GestixPro → GestixGo → GestixHome. Cada tarjeta lleva el **logo oficial** de esa empresa
  (GestixPro · Agencia Digital, GestixGo · Transporte de Pasajeros, GestixHome · Venta de Propiedades).
- La única diferencia entre webs es qué tarjeta es `is-here` ("Estás aquí", sin enlace); sus colores salen de las variables
  `--gxf-*` del bloque "Familia Gestix · colores de este sitio", que va fuera de los marcadores y es propio de cada web.
- **Si cambia el logo (nombre, texto pequeño, colores, tipografía) de cualquiera de las 3 empresas, actualizar de inmediato
  la franja en las 3 webs**, para que los logos oficiales queden siempre en sintonía. Lo mismo si cambia el dominio de alguna
  (enlaces de "Visitar": hoy gestixpro.cl, www.gestixgo.cl y soyleomunoz.github.io/gestixhome).

## Regla fija: las propiedades las lee la web Familia Gestix

La web de la familia Gestix (soyleomunoz/familiagestix) lee **cada hora** lo publicado aquí para su sección
"Proyectos y clientes" (script `tools/sync_proyectos.py` de ese repo). Lee el arreglo `const PROPIEDADES = [...]` de
`index.html`, y de cada propiedad: `id`, `titulo`, `estado`, `precio`, `datos` (primeros 4), `descripcion` y la primera foto
de `fotos` (`src` y `alt`). El enlace apunta a `#propiedades`.

Agregar, cambiar o quitar una propiedad en `PROPIEDADES` basta para que se refleje allá. **No renombrar `PROPIEDADES`,
esos campos ni el id `propiedades` sin actualizar también `tools/sync_proyectos.py` en soyleomunoz/familiagestix**; si no,
esa sección deja de actualizarse (queda como estaba, no se vacía).
