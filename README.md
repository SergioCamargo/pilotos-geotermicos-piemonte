# Pilotos geotérmicos en la red viaria del Piemonte

Modelo interactivo (un único `index.html`, sin dependencias) de los pilotos de calefacción geotérmica de calzada en el Piemonte:

- **Piloto 1** – SS33 del Sempione, Varzo – Iselle di Trasquera (VCO): sistema helicoidal PEX DN20.
- **Piloto 2** – SR23 del Colle del Sestriere, y su alternativa en la SS24 del Monginevro: sistema helicoidal.
- **Piloto 3** – SS33, viaducto de la variante de Varzo: sistema transversal en puente (ramales Ø57 con PEX DN20 en U y XPS de 40 mm bajo la losa).

Incluye solver térmico 2D de volúmenes finitos, mapas en planta, esquema hidráulico, dimensionado de la fuente (geotermia directa o bomba de calor) y diseño óptimo. Interfaz en español e inglés (`#en`).

Las sondas se dimensionan con la temperatura del terreno: se toma la menor de las dos estimaciones a 100 m (desde la temperatura a 1.000 m y desde la superficie), se obtiene la media en una sonda de 150 m y, con la resistencia de la sonda y del terreno, la extracción por metro para la temperatura de fluido elegida (0 °C de media por defecto), sin superar el valor VDI 4640. Se supone que el calor extraído se repone en verano. Son valores de predimensionado, a confirmar con un ensayo de respuesta térmica.

La bomba de calor se dimensiona para mantener la calzada sin hielo en la noche media de enero. Calentarla desde fría pide varias veces más potencia, así que el modelo indica con cuántas horas de antelación hay que encender el sistema. No se cuenta el calor para fundir nieve.

La sección del viaducto es supuesta, a confirmar con los planos de Anas. Datos cartográficos: © colaboradores de OpenStreetMap (ODbL), ISTAT.