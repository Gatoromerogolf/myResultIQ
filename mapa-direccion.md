# EntreVecinos – Dirección + mapa en la ficha (modista, manicura, etc.)

Qué hace:
- Los rubros que vos marques (`usa_direccion = 1`) muestran un campo **Dirección** en el formulario de la ficha.
- El proveedor elige si quiere mostrarla (`mostrar_direccion`, por defecto NO).
- En la ficha aparece un mapa de Google (iframe, gratis, sin API key) y un botón **Cómo llegar**.
- El backend NO manda la dirección a nadie si el proveedor no la habilitó (solo la ven el autor y el admin).

Costo: cero. El iframe sin key y los links `maps/dir` no se facturan y no requieren cuenta de Google Cloud.

---

## 1) SQL (correr en la base generous-energy, la que tiene las tablas)

```sql
ALTER TABLE db_proveedores
  ADD COLUMN direccion VARCHAR(200) NULL,
  ADD COLUMN mostrar_direccion TINYINT(1) NOT NULL DEFAULT 0;

ALTER TABLE db_rubros
  ADD COLUMN usa_direccion TINYINT(1) NOT NULL DEFAULT 0;

-- Marcá los rubros donde la ubicación importa (ajustá los nombres a los tuyos):
UPDATE db_rubros
   SET usa_direccion = 1
 WHERE nombre IN ('Costura y confección', 'Manicura', 'Peluquería', 'Estética');
```

---

## 2) Backend (routes_dv.js, dentro de registerDVRoutes())

### 2.1 Constante de ciudad (para que Google encuentre bien la dirección)

```js
// Se agrega al buscar en el mapa. Ajustá a tu localidad real.
const DV_CIUDAD_MAPA = 'Rosario, Santa Fe, Argentina';
```

### 2.2 Sanitizar la dirección (una sola función)

```js
function limpiarDireccion(v) {
  if (v === undefined || v === null) return null;
  const s = String(v).replace(/[<>]/g, '').replace(/\s+/g, ' ').trim().slice(0, 200);
  return s || null;
}
```

### 2.3 Alta / edición de proveedor

En tu ruta de alta (INSERT) y de edición (UPDATE) de `db_proveedores` agregá los dos campos.
Ejemplo de cómo queda el fragmento (adaptalo al nombre de tus variables):

```js
const direccion = limpiarDireccion(req.body.direccion);
const mostrarDireccion = req.body.mostrarDireccion ? 1 : 0;

// INSERT: sumá  direccion, mostrar_direccion  a la lista de columnas y a los valores
//   ..., direccion, mostrar_direccion) VALUES (..., ?, ?)   -> [..., direccion, mostrarDireccion]

// UPDATE: sumá
//   SET ..., direccion = ?, mostrar_direccion = ?   -> [..., direccion, mostrarDireccion, ...]
```

### 2.4 normalizeProvider(): mapear los campos

```js
// dentro de normalizeProvider(row)
direccion: row.direccion || '',
mostrarDireccion: !!row.mostrar_direccion,
```

### 2.5 No filtrar la dirección a quien no corresponde

Justo después de normalizar (en el listado y en el detalle), antes de responder:

```js
function ocultarDireccionSiCorresponde(prov, req) {
  const esAdmin = req.dvUser && req.dvUser.rol === 'admin';           // ajustá a cómo marcás admin
  const esAutor = req.dvUser && String(req.dvUser.id) === String(prov.creadoPor);
  if (!prov.mostrarDireccion && !esAdmin && !esAutor) {
    prov.direccion = '';
  }
  return prov;
}

// uso: proveedores.map(p => ocultarDireccionSiCorresponde(normalizeProvider(p), req))
```

### 2.6 Que el endpoint de rubros mande `usa_direccion`

En el SELECT que alimenta `state.rubros` agregá `r.usa_direccion`, y en el mapeo al frontend `usaDireccion: !!r.usa_direccion`.

---

## 3) Frontend (directorio-vecinal.html)

### 3.1 Formulario de alta/edición de la ficha

Agregá este bloque (oculto por defecto) cerca del campo teléfono/descripción:

```html
<div id="bloque-direccion" style="display:none">
  <label for="f-direccion">Dirección (calle y número)</label>
  <input type="text" id="f-direccion" maxlength="200" placeholder="Ej: Av. Siempreviva 742">
  <label style="display:flex;gap:8px;align-items:center;margin-top:6px">
    <input type="checkbox" id="f-mostrar-direccion">
    Mostrar mi dirección y el mapa en la ficha
  </label>
  <small>Si no lo tildás, tu dirección no se muestra a nadie.</small>
</div>
```

Mostrar/ocultar según el rubro elegido (ajustá el id del select de rubro y el nombre de `state.rubros`):

```js
function actualizarBloqueDireccion() {
  const rubroId = Number(document.getElementById('f-rubro').value);   // tu select de rubro
  const rubro = (state.rubros || []).find(r => Number(r.id) === rubroId);
  document.getElementById('bloque-direccion').style.display =
    rubro && rubro.usaDireccion ? '' : 'none';
}
document.getElementById('f-rubro').addEventListener('change', actualizarBloqueDireccion);
// llamarla también al abrir el modal de edición, después de cargar los valores
```

Al guardar, sumá al body del fetch:

```js
direccion: document.getElementById('f-direccion').value.trim(),
mostrarDireccion: document.getElementById('f-mostrar-direccion').checked
```

Y al abrir en modo edición, cargá los valores:

```js
document.getElementById('f-direccion').value = p.direccion || '';
document.getElementById('f-mostrar-direccion').checked = !!p.mostrarDireccion;
```

### 3.2 Bloque del mapa en la ficha (openDetail)

Función nueva (usa tu helper de escape si ya tenés uno; si no, esta alcanza):

```js
const DV_CIUDAD_MAPA = 'Rosario, Santa Fe, Argentina';   // misma ciudad que en el backend

function escHtml(s) {
  return String(s).replace(/[&<>"']/g, c => (
    { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]
  ));
}

function htmlMapaFicha(p) {
  if (!p.direccion || !p.mostrarDireccion) return '';
  const consulta = encodeURIComponent(p.direccion + ', ' + DV_CIUDAD_MAPA);
  const src = 'https://www.google.com/maps?q=' + consulta + '&output=embed';
  const linkComo = 'https://www.google.com/maps/dir/?api=1&destination=' + consulta;
  return `
    <div class="ficha-mapa">
      <div class="ficha-mapa-dir"><i class="ti ti-map-pin"></i> ${escHtml(p.direccion)}</div>
      <iframe src="${src}" width="100%" height="220" style="border:0;border-radius:12px"
              loading="lazy" referrerpolicy="no-referrer-when-downgrade"
              title="Mapa de ${escHtml(p.nombre)}"></iframe>
      <a class="btn-como-llegar" href="${linkComo}" target="_blank" rel="noopener">
        <i class="ti ti-route"></i> Cómo llegar
      </a>
    </div>`;
}
```

Insertá `${htmlMapaFicha(p)}` en el template de `openDetail()` (por ejemplo debajo de la descripción y arriba de las imágenes/video).

Si el autor/admin ve la ficha con la dirección pero sin tildar "mostrar", `htmlMapaFicha` no dibuja nada (correcto: la ven en el formulario de edición).

### 3.3 CSS mínimo

```css
.ficha-mapa { margin: 14px 0; }
.ficha-mapa-dir { font-size: .95rem; margin-bottom: 8px; color: #333; }
.btn-como-llegar {
  display: inline-flex; align-items: center; gap: 6px;
  margin-top: 10px; padding: 10px 16px; border-radius: 10px;
  background: #2e7d32; color: #fff; text-decoration: none; font-weight: 600;
}
.btn-como-llegar:hover { filter: brightness(1.08); }
```

### 3.4 Log de navegación (opcional, ya tenés dvLog)

```js
document.querySelector('.btn-como-llegar')?.addEventListener('click', () => dvLog('como_llegar', String(p.id)));
```
Y sumá `'como_llegar'` a `EVENTOS_NAV` para verlo en las estadísticas.

---

## 4) Si algún día querés un mapa general con todos los marcadores (opcional)

No hace falta ahora. Cuando quieras:
1. Columnas `lat DECIMAL(9,6)`, `lng DECIMAL(9,6)` en `db_proveedores`.
2. Geocodificar **una sola vez al guardar** la dirección (en el backend) y guardar lat/lng.
   - Gratis: Nominatim (OpenStreetMap), con `User-Agent` propio y máximo ~1 consulta por segundo. Al guardar una ficha alcanza de sobra.
   - Google Geocoding API: 10.000 consultas gratis por mes, pero exige cuenta de Google Cloud con tarjeta.
3. Dibujar el mapa con Leaflet + tiles de OpenStreetMap (sin API key).

Si querés, lo armo en un segundo paso.

---

## 5) Prueba rápida

1. Corré el SQL y marcá un rubro con `usa_direccion = 1`.
2. Editá una ficha de ese rubro: tiene que aparecer el campo Dirección.
3. Cargá una dirección SIN tildar "mostrar": en la ficha, otro usuario no ve nada.
4. Tildá "mostrar": aparece el mapa y el botón **Cómo llegar** (en el celular abre la app de Maps).
5. Verificá en la respuesta de `/api/dv/proveedores` (con otro usuario) que `direccion` venga vacío cuando no está habilitada.