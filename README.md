# 📱 TrackerMe

Tracker de hábitos diario inspirado en bullet journals, hecho en **un solo archivo HTML** (HTML + CSS + JS vanilla). Sin frameworks, sin dependencias, sin servidor.

Ábrelo en el móvil, añádelo a la pantalla de inicio y listo: funciona como una app nativa, 100% offline.

![HTML](https://img.shields.io/badge/HTML-single--file-orange)
![JS](https://img.shields.io/badge/JS-vanilla-yellow)
![Offline](https://img.shields.io/badge/100%25-offline-green)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## ✨ Características

### ✅ Hábitos
- Hábitos iniciales: **Ejercicio, Limpiar, Botar basura, Trabajar**.
- Añade tus propios hábitos con nombre y color personalizados.
- Elimina hábitos (y su historial) cuando ya no los necesites.
- Marca/desmarca con un tap + vibración háptica.

### 🏠 Vista Hoy
- Barra de progreso del día en %.
- Racha 🔥 de días consecutivos completando todo.
- Contador mensual por hábito ("X veces este mes").
- Mini-gráfica de los últimos 7 días.
- Heatmap mensual estilo GitHub/bullet journal.

### 📈 Estadísticas
- **Gráfica de líneas SVG**: una línea de color por hábito mostrando tu constancia suavizada (sube si cumples varios días seguidos, baja si fallas), con línea punteada del promedio general.
- Rangos de análisis: **7 / 30 / 90 días**.
- **KPIs**: promedio general, días al 100% y racha actual.
- **Promedio por hábito**: %, conteo y barra, ordenados de mejor a peor.
- **Por día de la semana**: detecta qué días fallas más.
- **Observaciones automáticas**: la app analiza tus datos y te dice tu hábito más fuerte, el más flojo, tu mejor racha histórica y consejos según tus números.

### 🎨 Diseño
- Estética limpia, minimalista y responsive.
- Modo claro / oscuro ◐.
- Pensado para móvil primero (safe areas, sheets deslizantes, FAB).

### 💾 Datos
- Guardado automático en `localStorage`.
- **Exportar / Importar** respaldo en JSON (para backups o pasar a otro dispositivo).

---

## 🔒 Privacidad

Todos los datos se guardan **localmente en tu dispositivo**. Sin cuentas, sin internet, sin analytics, sin envío de datos a terceros.

> ⚠️ Los datos viven en el navegador: si borras los datos del sitio o usas modo incógnito, se pierden. Exporta tu JSON de vez en cuando como respaldo.

---

## 🚀 Uso

1. Descarga [`index.html`](index.html).
2. Ábrelo en el navegador de tu móvil.
3. Menú del navegador → **"Añadir a pantalla de inicio"**.
4. Úsalo como una app normal.

No requiere instalación, build ni conexión.

---

## 🗺️ Roadmap

- [ ] Más hábitos predefinidos y categorías
- [ ] Notas por día
- [ ] Sección de ánimo / clima (como el tracker original)
- [ ] Recordatorios / notificaciones
- [ ] Sincronización entre dispositivos
- [ ] Migración a IndexedDB

---

## 🛠️ Tecnología

| Capa | Tech |
|------|------|
| UI | HTML + CSS (variables, dark mode, responsive) |
| Lógica | JavaScript vanilla (ES6+) |
| Gráficas | SVG generado dinámicamente |
| Persistencia | localStorage + export JSON |

Cero dependencias. Un solo archivo. ~21 KB.

---

## 📄 Licencia

MIT — úsalo, modifícalo y compártelo libremente.

---

Hecho con ☕ por [allxti](https://github.com/allxti)
