# Infografía Interactiva - Trucha Arcoíris

## Descripción
Infografía interactiva de tipo **Estadística / Datos** sobre la producción acuícola de trucha arcoíris (*Oncorhynchus mykiss*) en la región de Puno, Perú. Compara los métodos de alimentación **Ad Libitum** vs **Convencional** en la etapa de engorde.

## Estructura de Carpetas

```
/mnt/agents/output/
├── index.html              ← Archivo FUSIONADO (CSS + JS embebidos)
│                             Listo para usar directamente en navegador
├── css/
│   └── styles.css          ← Hoja de estilos modular (para desarrollo)
├── js/
│   └── script.js           ← Scripts modulares (para desarrollo)
├── data/
│   └── datos.json          ← Datos estadísticos en formato JSON
└── README.md               ← Este archivo
```

## Cómo usar

### Opción A: Archivo Fusionado (Más simple)
Simplemente abre `index.html` en cualquier navegador moderno. Contiene todo el CSS y JavaScript embebido, por lo que no requiere configuración adicional.

### Opción B: Archivos Separados (Para desarrollo)
1. Descomenta la línea de CSS externo en `<head>`:
   ```html
   <link rel="stylesheet" href="css/styles.css">
   ```
2. Elimina el bloque `<style>` del HTML.
3. Descomenta la línea de JS externo al final del `<body>`:
   ```html
   <script src="js/script.js" defer></script>
   ```
4. Elimina el bloque `<script>` del HTML.

## Características

### Efectos Implementados
- **#15 Tarjetas de la misma altura**: Las tarjetas crecen ligeramente (`scale(1.05)`) al pasar el cursor.
- **#39 Sombra interior**: `box-shadow: inset` revela contenido estadístico profundo que estaba oculto.
- **Cursor styles**: zoom-in, crosshair, grab, pointer (cada tarjeta tiene uno distinto).
- **Pulse**: Animación pulsante en la primera tarjeta.
- **Shake**: Efecto de vibración leve en la segunda tarjeta.
- **Rotate**: Rotación de icono en la tercera tarjeta.
- **Gradient sweep**: Gradiente diagonal animado en la cuarta tarjeta.

### Diseño
- **Paleta de colores**:
  - Principal `#005F73`: Encabezados, íconos activos
  - Secundario `#0A9396`: Fondos de tarjeta, hover
  - Acento `#94D2BD`: Bordes, textos destacados
- **Mobile First**: Diseño responsivo que se adapta desde móviles (1 columna) hasta escritorio (4 columnas).
- **Animaciones fluidas**: Todas las transiciones usan `0.3s ease-in-out`.

### Secciones de la Infografía
1. **Header**: Título, subtítulo y ubicación con fondo animado.
2. **Problemática**: 4 tarjetas explicando los problemas del sector.
3. **Datos Estadísticos**: 4 tarjetas interactivas con contenido oculto revelado en hover.
4. **Gráfico Comparativo**: Barras animadas de peso y resumen de conclusiones.
5. **Indicadores Clave**: FCR, SGR y Factor de Condición (K) con diseño glassmorphism.
6. **Diagrama de Flujo**: Proceso de 4 pasos del sistema de alimentación.
7. **Footer**: Referencia bibliográfica y créditos del diseñador.

## Datos de la Investigación

| # | Dato | Cifra | Unidad |
|---|------|-------|--------|
| 1 | Incremento de Peso Máximo (Ad libitum) | 532.4 | gramos (g) |
| 2 | Incremento de Peso (Convencional) | 335.7 | gramos (g) |
| 3 | Incremento de Longitud (Ad libitum) | +13 | centímetros (cm) |
| 4 | FCR (Convencional) | 0.83 | kg alimento / kg carne |
| 5 | FCR (Ad libitum) | 1.02 | kg alimento / kg carne |
| 6 | Factor de Condición (Convencional) | 1.42 | Índice K |
| 7 | Factor de Condición (Ad libitum) | 1.61 | Índice K |
| 8 | TCE (Ad libitum vs Convencional) | 2.06 vs 1.66 | Índice |

## Referencia
> Gomez Mulluni, Y. D. (2017). Crecimiento de trucha arco iris (Oncorhynchus mykiss) en jaulas flotantes en la etapa de engorde alimentadas ad libitum y convencionalmente, en Chucasuyo-Juli [Tesis de licenciatura, Universidad Nacional del Altiplano].

## Créditos
**Diseñado por:** Diego Sebastian Salazar Bullon

## Notas Técnicas
- No se usan frameworks pesados (Bootstrap/Tailwind). Todo es CSS puro (Vanilla CSS) y HTML semántico.
- El script externo usa `defer` para no bloquear el renderizado.
- Se incluye código preparado para `fetch()` de datos externos JSON o CSV.
- Compatible con Chrome, Firefox, Safari, Edge (últimas 2 versiones).
