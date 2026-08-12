# 🌊 SereNet San Miguel

Sistema web de gestión de incidencias y monitoreo operativo de Serenazgo para la **Municipalidad de San Miguel** (Lima, Perú).

Permite registrar, visualizar y analizar incidencias de seguridad ciudadana en tiempo real sobre un mapa interactivo, con evidencias multimedia, exportación de reportes y un dashboard ejecutivo para la toma de decisiones.

> 📌 Proyecto desarrollado como sistema de demostración / presentación institucional. No requiere backend: funciona 100% en el navegador (single-file HTML).

---

## ✨ Funcionalidades principales

- **Mapa Operativo** con marcadores de incidencias coloreados por gravedad (Baja, Media, Alta, Crítica) y por estado (Resuelta).
- **Mapa de Calor** de concentración de incidencias, con radio y transparencia configurables, filtrable por sector, fecha, tipología, prioridad y estado.
- **Dashboard Ejecutivo** con indicadores en tiempo real: total de incidencias, resueltas, críticas, sector más afectado y tipología más frecuente.
- **Registro de incidencias** con ubicación geográfica (clic en mapa, búsqueda de direcciones o GPS), evidencias fotográficas/video y clasificación de prioridad.
- **Itinerario / Historial** de patrullaje para el personal de Serenazgo.
- **Exportación de reportes** a Excel (con formato institucional) y PDF (hoja A4 y boletín municipal).
- **Ruta de patrullaje** sugerida entre incidencias seleccionadas.
- **Control de acceso por rol**: Serenazgo (registro y seguimiento propio) y Centro de Monitoreo (acceso completo).
- **Acceso biométrico** (huella / Face ID / Windows Hello) vía WebAuthn, además del login tradicional.
- **Diseño responsive**: interfaz adaptada tanto a escritorio como a celular (tipo app).

---

## 🛠️ Tecnologías utilizadas

| Categoría         | Tecnología                                  |
|--------------------|----------------------------------------------|
| Interfaz           | HTML5, CSS3, Bootstrap 4.6, Font Awesome     |
| Mapas              | Leaflet.js, Leaflet Routing Machine, Leaflet GeoSearch, OpenStreetMap |
| Gráficas           | Chart.js                                     |
| Exportación        | ExcelJS, SheetJS (XLSX), jsPDF, html2canvas  |
| Lógica de la app   | JavaScript (vanilla) + jQuery                |
| Autenticación      | Login por rol + WebAuthn (biometría local)   |

No requiere instalación de dependencias ni servidor: todo se carga desde CDN y corre directamente en el navegador.

---

## 🚀 Cómo usar el sistema

1. Descarga o clona este repositorio.
2. Abre el archivo `sistema_serenet_san_miguel_v10.html` directamente en tu navegador (Chrome recomendado).
3. Inicia sesión con una de las cuentas de prueba (ver abajo).

No necesitas ningún servidor local: puedes abrirlo con doble clic.

---

## 👤 Usuarios de prueba

> ⚠️ Estas son credenciales de **demostración**, no de producción. El sistema no tiene backend: los datos se almacenan solo en la sesión del navegador (no persisten al cerrar la pestaña, salvo la configuración de biometría).

| Rol                  | Correo                     | Contraseña |
|-----------------------|------------------------------|------------|
| Serenazgo (campo)     | `serenazgo@gmail.com`       | `1234`     |
| Centro de Monitoreo   | `centrogo@gmail.com`       | `1234`     |

---

## 📂 Estructura del repositorio

```
serenet-software/
└── sistema_serenet_san_miguel_v10.html   # Aplicación completa (single-file)
```

---

## 📸 Capturas

*(Agrega aquí imágenes del Dashboard, el Mapa Operativo y el registro de incidencias para que el repositorio se vea más completo. Puedes arrastrarlas directamente al editor de este README en GitHub.)*
<img width="2560" height="1282" alt="image" src="https://github.com/user-attachments/assets/d3a6aa39-cd9f-4cf9-8f4f-5986f77997db" />

---

## 📄 Licencia

Este proyecto se comparte con fines académicos / institucionales. Si deseas reutilizarlo, contacta al autor del repositorio.
