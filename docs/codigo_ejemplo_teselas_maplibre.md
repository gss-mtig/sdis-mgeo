# Código: teselas vectoriales con MapLibre

Abre el [visor MapLibre](ejemplos/comparar_teselas_maplibre.html). Introduce una clave de MapTiler Cloud en el panel para esta sesión. El selector alterna el mismo conjunto publicado como GeoJSON completo o como teselas vectoriales; el mapa usa el estilo **Dataviz Dark**.

## Consultar TileJSON y detectar la capa

```javascript
const tileJSON = new URL(
  'https://api.maptiler.com/tiles/01a26a48-4d28-7e39-81cd-f0a4e5ab96a7/tiles.json'
);
tileJSON.searchParams.set('key', claveIntroducidaEnElFormulario);

const metadatos = await (await fetch(tileJSON)).json();
const capaFuente = metadatos.vector_layers[0].id;
```

El documento TileJSON describe las teselas disponibles. Su campo `vector_layers` permite obtener el valor `source-layer` que MapLibre necesita para dibujar la capa.

## Añadir fuente y estilo

```javascript
import * as maplibregl from 'https://unpkg.com/maplibre-gl@6.18.0/dist/maplibre-gl.mjs';

const estilo = new URL('https://api.maptiler.com/maps/dataviz-v4-dark/style.json');
estilo.searchParams.set('key', claveIntroducidaEnElFormulario);

const mapa = new maplibregl.Map({
  container: 'mapa',
  style: estilo.toString(),
  center: [2.17, 41.39],
  zoom: 11
});

mapa.on('load', () => {
  mapa.addSource('alojamientos', { type: 'vector', url: tileJSON.toString() });
  mapa.addLayer({
    id: 'alojamientos-puntos',
    type: 'circle',
    source: 'alojamientos',
    'source-layer': capaFuente,
    paint: { 'circle-radius': 5, 'circle-color': '#f4a261' }
  });
});
```

Al desplazar o ampliar la vista, el cliente pide las teselas que necesita para ese encuadre y nivel de zoom. En las herramientas del navegador, filtra la pestaña **Network / Red** por `tiles.json` y `.pbf`; compara esas solicitudes con el archivo `.json` completo del [ejemplo Leaflet](ejemplos/comparar_geojson_leaflet.html). El panel muestra los tiempos de descarga y análisis y el intervalo hasta que el mapa queda inactivo. Los bytes de las teselas solo se suman si el navegador permite leerlos mediante Resource Timing. El heap es de toda la pestaña y no incluye toda la memoria GPU. El tráfico del estilo base de MapTiler se excluye del tiempo total de los datos.

La importación como módulo ES sigue la [guía de MapTiler para usar MapLibre GL JS](https://docs.maptiler.com/maplibre/examples/how-to-use-maplibre/).




## Código HTML completo

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Comparar GeoJSON y teselas vectoriales en MapLibre</title>
  <link rel="stylesheet" href="https://unpkg.com/maplibre-gl@6.18.0/dist/maplibre-gl.css">
  <style>
    html, body, #mapa { width: 100%; height: 100%; margin: 0; }
    .panel { position: absolute; z-index: 2; top: 12px; left: 12px; width: min(340px, calc(100vw - 48px)); max-height: calc(100vh - 48px); overflow: auto; padding: 12px; border-radius: 6px; background: white; box-shadow: 0 1px 8px #0004; font: 14px system-ui, sans-serif; }
    .panel label { display: block; margin: 6px 0; }
    .panel input, .panel select { box-sizing: border-box; width: 100%; padding: 6px; }
    .panel button { margin-top: 6px; padding: 6px 10px; }
    #estado, .nota { margin: 8px 0 0; font-size: 12px; line-height: 1.4; }
    .metricas { display: grid; grid-template-columns: 1fr auto; gap: 4px 12px; margin: 12px 0 0; font-size: 12px; }
    .metricas dt { color: #475569; }
    .metricas dd { margin: 0; font-variant-numeric: tabular-nums; text-align: right; }
    h1 { margin: 0 0 8px; font-size: 16px; }
  </style>
</head>
<body>
  <div id="mapa" aria-label="Comparativa de GeoJSON y teselas vectoriales"></div>
  <form class="panel" id="formulario">
    <h1>Comparar GeoJSON y teselas</h1>
    <label for="clave">Clave de MapTiler Cloud</label>
    <input id="clave" type="password" autocomplete="off" required placeholder="Pega tu clave para esta sesión">
    <button id="cargar" type="submit">Cargar mapa</button>
    <label for="formato">Formato de los datos</label>
    <select id="formato" disabled>
      <option value="vector">Teselas vectoriales</option>
      <option value="geojson">GeoJSON completo</option>
    </select>
    <p id="estado" aria-live="polite">Usa el selector para alternar formatos. La clave no se almacena.</p>
    <dl class="metricas" aria-label="Métricas de carga">
      <dt>Descarga de datos</dt><dd id="descarga">—</dd>
      <dt>Lectura / análisis</dt><dd id="analisis">—</dd>
      <dt>Hasta mapa inactivo</dt><dd id="total">—</dd>
      <dt>Datos recibidos</dt><dd id="bytes">—</dd>
      <dt>Teselas: solicitudes · duración sumada</dt><dd id="solicitudes">—</dd>
      <dt>Heap JS de la pestaña</dt><dd id="memoria">—</dd>
    </dl>
    <p class="nota">El tiempo hasta inactividad incluye preparación y dibujo, pero no la carga inicial del estilo base. Las duraciones .pbf se suman aunque algunas solicitudes ocurran en paralelo. Los bytes de teselas solo se muestran si el navegador los expone. El heap es de toda la pestaña y no incluye toda la memoria GPU.</p>
  </form>
  <script type="module">
    import * as maplibregl from 'https://unpkg.com/maplibre-gl@6.18.0/dist/maplibre-gl.mjs';

    const DATA_ID = '01a26a48-4d28-7e39-81cd-f0a4e5ab96a7';
    const GEOJSON_ID = '01a26a47-fb89-7712-affa-287e437bbe97';
    const $ = (selector) => document.querySelector(selector);
    const estado = $('#estado');
    const formato = $('#formato');
    let mapa;
    let clave;
    let tileJSON;
    let capaFuente;
    let geojsonAdded = false;
    let vectorAdded = false;
    let activacion = 0;

    const ms = (value) => `${value.toFixed(0)} ms`;
    const kb = (value) => `${(value / 1024).toFixed(1)} KB`;
    const heapActual = () => performance.memory?.usedJSHeapSize ?? null;
    const mostrarHeap = () => {
      const heap = heapActual();
      $('#memoria').textContent = heap === null ? 'No disponible en este navegador' : `${kb(heap)} (pestaña)`;
    };
    const idle = (mapaActivo) => new Promise((resolve) => mapaActivo.once('idle', resolve));

    async function obtenerTileJSON() {
      const url = new URL(`https://api.maptiler.com/tiles/${DATA_ID}/tiles.json`);
      url.searchParams.set('key', clave);
      const inicio = performance.now();
      const respuesta = await fetch(url);
      if (!respuesta.ok) throw new Error(`El TileJSON respondió ${respuesta.status}.`);
      const buffer = await respuesta.arrayBuffer();
      const descarga = performance.now() - inicio;
      const inicioAnalisis = performance.now();
      const metadatos = JSON.parse(new TextDecoder().decode(buffer));
      const analisis = performance.now() - inicioAnalisis;
      capaFuente = metadatos.vector_layers?.[0]?.id;
      if (!capaFuente) throw new Error('El TileJSON no incluye capas vectoriales.');
      tileJSON = url.toString();
      return { descarga, analisis, bytes: buffer.byteLength };
    }

    async function cargarGeoJSON() {
      const inicio = performance.now();
      const url = new URL(`https://api.maptiler.com/data/${GEOJSON_ID}/features.json`);
      url.searchParams.set('key', clave);
      const respuesta = await fetch(url);
      if (!respuesta.ok) throw new Error(`La descarga GeoJSON respondió ${respuesta.status}.`);
      const buffer = await respuesta.arrayBuffer();
      const descarga = performance.now() - inicio;
      const inicioAnalisis = performance.now();
      const datos = JSON.parse(new TextDecoder().decode(buffer));
      const analisis = performance.now() - inicioAnalisis;
      return { datos, descarga, analisis, bytes: buffer.byteLength };
    }

    function mostrarTeselas(start, tileJSONMetrics) {
      if (mapa.getLayer('datos-geojson')) mapa.removeLayer('datos-geojson');
      if (mapa.getSource('datos-geojson')) mapa.removeSource('datos-geojson');
      geojsonAdded = false;
      $('#descarga').textContent = `${ms(tileJSONMetrics.descarga)} (TileJSON)`;
      $('#analisis').textContent = `${ms(tileJSONMetrics.analisis)} (TileJSON)`;
      $('#bytes').textContent = `${kb(tileJSONMetrics.bytes)} + teselas`;
      mapa.setLayoutProperty('datos-vector', 'visibility', 'visible');
      mapa.once('idle', () => {
        if (formato.value !== 'vector') return;
        $('#total').textContent = ms(performance.now() - start);
        const path = `/tiles/${DATA_ID}/`;
        const pbf = performance.getEntriesByType('resource').filter((entry) => {
          try { return new URL(entry.name).pathname.includes(path) && new URL(entry.name).pathname.endsWith('.pbf') && entry.startTime >= start; }
          catch { return false; }
        });
        const bytes = pbf.reduce((total, entry) => total + entry.transferSize, 0);
        const duracion = pbf.reduce((total, entry) => total + entry.duration, 0);
        $('#solicitudes').textContent = `${pbf.length} · Σ ${ms(duracion)}${bytes ? ` · ${kb(bytes)}` : ' · bytes no expuestos'}`;
        mostrarHeap();
        estado.textContent = `Teselas activas (${capaFuente}). Desplaza o amplía y vuelve a seleccionar para observar nuevas peticiones.`;
      });
    }

    async function mostrarGeoJSON(start) {
      if (mapa.getLayer('datos-vector')) mapa.setLayoutProperty('datos-vector', 'visibility', 'none');
      if (mapa.getSource('datos-geojson')) {
        mapa.removeLayer('datos-geojson');
        mapa.removeSource('datos-geojson');
        geojsonAdded = false;
      }
      estado.textContent = 'Descargando el GeoJSON completo…';
      const carga = await cargarGeoJSON();
      mapa.addSource('datos-geojson', { type: 'geojson', data: carga.datos });
      mapa.addLayer({
        id: 'datos-geojson', type: 'circle', source: 'datos-geojson',
        paint: {
          'circle-radius': ['interpolate', ['linear'], ['zoom'], 7, 2, 14, 6],
          'circle-color': '#f4a261', 'circle-stroke-color': '#fff3d6',
          'circle-stroke-width': 1, 'circle-opacity': 0.85
        }
      });
      geojsonAdded = true;
      $('#descarga').textContent = ms(carga.descarga);
      $('#analisis').textContent = ms(carga.analisis);
      $('#bytes').textContent = `${kb(carga.bytes)} · ${carga.datos.features?.length ?? 0} entidades`;
      $('#solicitudes').textContent = '1 GeoJSON completo';
      await idle(mapa);
      if (formato.value !== 'geojson') return;
      $('#total').textContent = ms(performance.now() - start);
      mostrarHeap();
      estado.textContent = 'GeoJSON completo activo. El conjunto se descarga y se analiza antes de dibujarlo.';
    }

    async function cambiarFormato() {
      if (!mapa) return;
      formato.disabled = true;
      const actual = ++activacion;
      const start = performance.now();
      $('#total').textContent = 'Midiendo…';
      $('#solicitudes').textContent = 'Midiendo…';
      try {
        if (formato.value === 'geojson') {
          await mostrarGeoJSON(start);
        } else {
          if (geojsonAdded && mapa.getLayer('datos-geojson')) {
            mapa.removeLayer('datos-geojson');
            mapa.removeSource('datos-geojson');
            geojsonAdded = false;
          }
          const metrica = await obtenerTileJSON();
          if (actual !== activacion) return;
          if (!vectorAdded) {
            mapa.addSource('datos-vector', { type: 'vector', url: tileJSON });
            mapa.addLayer({
              id: 'datos-vector', type: 'circle', source: 'datos-vector', 'source-layer': capaFuente,
              paint: {
                'circle-radius': ['interpolate', ['linear'], ['zoom'], 7, 2, 14, 6],
                'circle-color': '#f4a261', 'circle-stroke-color': '#fff3d6',
                'circle-stroke-width': 1, 'circle-opacity': 0.85
              }
            });
            vectorAdded = true;
          } else {
            mapa.setLayoutProperty('datos-vector', 'visibility', 'visible');
          }
          mostrarTeselas(start, metrica);
        }
      } catch (error) {
        estado.textContent = `No se pudieron cargar los datos: ${error.message} Comprueba la clave y la conexión.`;
        $('#total').textContent = 'Error';
      } finally {
        formato.disabled = false;
      }
    }

    $('#formulario').addEventListener('submit', async (evento) => {
      evento.preventDefault();
      clave = $('#clave').value.trim();
      if (!clave) return;
      $('#cargar').disabled = true;
      estado.textContent = 'Preparando el estilo y los metadatos…';
      try {
        const estilo = new URL('https://api.maptiler.com/maps/dataviz-v4-dark/style.json');
        estilo.searchParams.set('key', clave);
        mapa = new maplibregl.Map({ container: 'mapa', style: estilo.toString(), center: [2.17, 41.39], zoom: 11 });
        mapa.addControl(new maplibregl.NavigationControl(), 'top-right');
        await new Promise((resolve, reject) => {
          mapa.once('load', resolve);
          mapa.once('error', (event) => reject(event.error || new Error('No se pudo cargar el estilo del mapa.')));
        });
        formato.disabled = false;
        $('#cargar').disabled = true;
        await cambiarFormato();
      } catch (error) {
        estado.textContent = `No se pudo iniciar el mapa: ${error.message}`;
        $('#cargar').disabled = false;
        if (mapa) { mapa.remove(); mapa = null; }
      }
    });
    formato.addEventListener('change', cambiarFormato);
  </script>
</body>
</html>
```
