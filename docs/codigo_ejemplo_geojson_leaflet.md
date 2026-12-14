# Código: GeoJSON con Leaflet

Abre el [visor Leaflet](ejemplos/comparar_geojson_leaflet.html). En el panel introduce tu clave de MapTiler Cloud; no la añadas al código ni la compartas. El control de capas crea bajo demanda una de las dos representaciones para que puedas comparar su construcción y dibujo sin mantener ambas capas en memoria.

## Cargar el GeoJSON

```javascript
const url = new URL(
  'https://api.maptiler.com/data/01a26a47-fb89-7712-affa-287e437bbe97/features.json'
);
url.searchParams.set('key', claveIntroducidaEnElFormulario);
const respuesta = await fetch(url);
const geojson = await respuesta.json();
```

## Crear las representaciones bajo demanda

```javascript
const ComparadorGeoJSON = L.Layer.extend({
  initialize(nombre, opciones) {
    this.nombre = nombre;
    this.opciones = opciones;
  },
  onAdd(mapa) {
    this.interior = L.geoJSON(geojson, this.opciones).addTo(mapa);
    // Aquí se miden la construcción y los fotogramas de dibujo.
  },
  onRemove(mapa) {
    if (this.interior) mapa.removeLayer(this.interior);
    this.interior = null;
  }
});

const capaMarcadores = new ComparadorGeoJSON('Marcador por defecto', {
  pointToLayer: (_feature, latlng) => L.marker(latlng), onEachFeature: popup
});
const capaCirculos = new ComparadorGeoJSON('CircleMarker (canvas)', {
  renderer: L.canvas(),
  pointToLayer: (_feature, latlng) => L.circleMarker(latlng, {
    radius: 5, color: '#183b70', fillColor: '#42b6e8', fillOpacity: 0.8
  }),
  onEachFeature: popup
});

L.control.layers({
  'Marcador Leaflet por defecto': capaMarcadores,
  'CircleMarker (canvas)': capaCirculos
}, null).addTo(mapa);
capaCirculos.addTo(mapa);
```

Leaflet muestra el marcador estándar como elemento DOM por punto; la segunda variante dibuja los círculos con canvas. El panel registra el tiempo y tamaño de descarga, análisis JSON, construcción de la capa, dos fotogramas posteriores al cambio, los elementos DOM/canvas y el heap de JavaScript disponible. El heap corresponde a toda la pestaña y puede variar por el recolector de basura; no es una medición aislada de la capa. Para comparar GeoJSON con teselas, usa también el [visor MapLibre](ejemplos/comparar_teselas_maplibre.html).




## Código HTML completo

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>GeoJSON en Leaflet: comparar marcadores y círculos</title>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
  <style>
    html, body, #mapa { width: 100%; height: 100%; margin: 0; }
    .panel { position: absolute; z-index: 1000; top: 12px; left: 12px; width: min(340px, calc(100vw - 48px)); max-height: calc(100vh - 48px); overflow: auto; padding: 12px; border-radius: 6px; background: white; box-shadow: 0 1px 8px #0004; font: 14px system-ui, sans-serif; }
    .panel label { display: block; margin: 6px 0; }
    .panel input { box-sizing: border-box; width: 100%; padding: 6px; }
    .panel button { margin-top: 6px; padding: 6px 10px; }
    #estado, .nota { margin: 8px 0 0; font-size: 12px; line-height: 1.4; }
    .metricas { display: grid; grid-template-columns: 1fr auto; gap: 4px 12px; margin: 12px 0 0; font-size: 12px; }
    .metricas dt { color: #475569; }
    .metricas dd { margin: 0; font-variant-numeric: tabular-nums; text-align: right; }
    h1 { margin: 0 0 8px; font-size: 16px; }
  </style>
</head>
<body>
  <div id="mapa" aria-label="Datos GeoJSON de ejemplo"></div>
  <form class="panel" id="formulario">
    <h1>Comparar representaciones GeoJSON</h1>
    <label for="clave">Clave de MapTiler Cloud</label>
    <input id="clave" type="password" autocomplete="off" required placeholder="Pega tu clave para esta sesión">
    <button id="cargar" type="submit">Cargar GeoJSON</button>
    <p id="estado" aria-live="polite">El control de capas permite alternar entre marcador DOM y CircleMarker en canvas. La clave no se almacena.</p>
    <dl class="metricas" aria-label="Métricas de carga y representación">
      <dt>Descarga del GeoJSON</dt><dd id="descarga">—</dd>
      <dt>Análisis JSON</dt><dd id="analisis">—</dd>
      <dt>Tamaño recibido</dt><dd id="bytes">—</dd>
      <dt>Entidades</dt><dd id="entidades">—</dd>
      <dt>Construcción de capa activa</dt><dd id="construccion">—</dd>
      <dt>Hasta dos fotogramas</dt><dd id="dibujo">—</dd>
      <dt>Elemento visible</dt><dd id="elementos">—</dd>
      <dt>Heap JS de la pestaña</dt><dd id="memoria">—</dd>
    </dl>
    <p class="nota">El tiempo hasta dos fotogramas es orientativo, no una prueba universal de velocidad. El heap es de toda la pestaña, depende del recolector y solo se expone en algunos navegadores; no mide por separado cada capa.</p>
  </form>
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script>
    const $ = (selector) => document.querySelector(selector);
    const mapa = L.map('mapa').setView([41.39, 2.17], 12);
    L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
      attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>'
    }).addTo(mapa);

    const ms = (value) => `${value.toFixed(0)} ms`;
    const kb = (value) => `${(value / 1024).toFixed(1)} KB`;
    const mostrarHeap = () => {
      const heap = performance.memory?.usedJSHeapSize;
      $('#memoria').textContent = heap === undefined ? 'No disponible en este navegador' : `${kb(heap)} (pestaña)`;
    };
    const dosFotogramas = (callback) => requestAnimationFrame(() => requestAnimationFrame(callback));

    $('#formulario').addEventListener('submit', async (evento) => {
      evento.preventDefault();
      const clave = $('#clave').value.trim();
      if (!clave) return;
      $('#cargar').disabled = true;
      $('#estado').textContent = 'Descargando y analizando el GeoJSON…';
      const inicioDescarga = performance.now();
      try {
        const url = new URL('https://api.maptiler.com/data/01a26a47-fb89-7712-affa-287e437bbe97/features.json');
        url.searchParams.set('key', clave);
        const respuesta = await fetch(url);
        if (!respuesta.ok) throw new Error(`La solicitud respondió ${respuesta.status}.`);
        const buffer = await respuesta.arrayBuffer();
        const tiempoDescarga = performance.now() - inicioDescarga;
        const inicioAnalisis = performance.now();
        const geojson = JSON.parse(new TextDecoder().decode(buffer));
        const tiempoAnalisis = performance.now() - inicioAnalisis;
        const cantidad = geojson.features?.length ?? 0;
        $('#descarga').textContent = ms(tiempoDescarga);
        $('#analisis').textContent = ms(tiempoAnalisis);
        $('#bytes').textContent = kb(buffer.byteLength);
        $('#entidades').textContent = cantidad.toLocaleString('es-ES');

        const popup = (feature, layer) => {
          const propiedades = feature.properties || {};
          const titulo = propiedades.name || propiedades.nombre || feature.id || 'Elemento';
          layer.bindPopup(`<strong>${String(titulo)}</strong><br>Propiedades: ${Object.keys(propiedades).length}`);
        };
        let primeraVista = true;
        const ComparadorGeoJSON = L.Layer.extend({
          initialize(nombre, opciones, tipo) {
            this.nombre = nombre;
            this.opciones = opciones;
            this.tipo = tipo;
          },
          onAdd(mapaActivo) {
            const inicio = performance.now();
            this.interior = L.geoJSON(geojson, this.opciones).addTo(mapaActivo);
            this.tiempoConstruccion = performance.now() - inicio;
            if (primeraVista) {
              primeraVista = false;
              const limites = this.interior.getBounds();
              if (limites.isValid()) mapaActivo.fitBounds(limites.pad(0.08), { maxZoom: 15 });
            }
            dosFotogramas(() => {
              $('#construccion').textContent = ms(this.tiempoConstruccion);
              $('#dibujo').textContent = ms(performance.now() - inicio);
              const iconos = document.querySelectorAll('#mapa .leaflet-marker-icon').length;
              const canvas = document.querySelectorAll('#mapa .leaflet-overlay-pane canvas').length;
              $('#elementos').textContent = this.tipo === 'marker'
                ? `${iconos.toLocaleString('es-ES')} elementos DOM`
                : `${canvas} canvas para ${cantidad.toLocaleString('es-ES')} puntos`;
              $('#estado').textContent = `Activa: ${this.nombre}. Cambia de capa y compara los tiempos de construcción y dibujo.`;
              mostrarHeap();
            });
          },
          onRemove(mapaActivo) {
            if (this.interior) mapaActivo.removeLayer(this.interior);
            this.interior = null;
          }
        });

        const capaMarcadores = new ComparadorGeoJSON('Marcador Leaflet por defecto', {
          pointToLayer: (_feature, latlng) => L.marker(latlng), onEachFeature: popup
        }, 'marker');
        const capaCirculos = new ComparadorGeoJSON('CircleMarker (canvas)', {
          renderer: L.canvas(),
          pointToLayer: (_feature, latlng) => L.circleMarker(latlng, {
            radius: 5, color: '#183b70', weight: 1, fillColor: '#42b6e8', fillOpacity: 0.8
          }),
          onEachFeature: popup
        }, 'circle');
        L.control.layers({
          'Marcador Leaflet por defecto': capaMarcadores,
          'CircleMarker (canvas)': capaCirculos
        }, null, { collapsed: false }).addTo(mapa);
        capaCirculos.addTo(mapa);
        $('#estado').textContent = `${cantidad.toLocaleString('es-ES')} entidades recibidas. CircleMarker está activada; alterna las capas para medir cada representación.`;
      } catch (error) {
        $('#estado').textContent = `No se pudieron cargar los datos: ${error.message} Comprueba la clave y la conexión.`;
        $('#cargar').disabled = false;
      }
    });
  </script>
</body>
</html>
```
