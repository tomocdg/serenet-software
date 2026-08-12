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

*Inicio de sesión*
<img width="2560" height="1282" alt="image" src="https://github.com/user-attachments/assets/d3a6aa39-cd9f-4cf9-8f4f-5986f77997db" />
*Inicio & Dashboard*
<img width="2560" height="1297" alt="image" src="https://github.com/user-attachments/assets/d2002782-cb42-4881-85ac-861a9c8c14d0" />
*Mapa Operativo*
<img width="2560" height="1299" alt="image" src="https://github.com/user-attachments/assets/80e08c55-688b-4ecb-a8c3-e2efe91d3662" />
*Total de reportes*
<img width="2560" height="1303" alt="image" src="https://github.com/user-attachments/assets/ee48120f-1658-46f3-8bee-e90a2480c73e" />
*Registrar incidencias / Adjuntar archivos*
<img width="2560" height="1302" alt="image" src="https://github.com/user-attachments/assets/2c8ec9b4-ccc8-46b8-afcc-65b6ff738bc4" />
<img width="2560" height="1301" alt="image" src="https://github.com/user-attachments/assets/fe51da2e-2404-41f7-a3b9-9d163142883d" />
*Excel import/export*
<img width="2560" height="1304" alt="image" src="https://github.com/user-attachments/assets/5132a32b-f78f-4e89-9e10-7b541e65c30d" />
*Bitácora del sistema*
<img width="2560" height="1294" alt="image" src="https://github.com/user-attachments/assets/3a5c59cf-66b6-4705-84ab-9fbcd552591a" />
*Boletín municipal*
<img width="2560" height="1305" alt="image" src="https://github.com/user-attachments/assets/2c4c9286-30f4-4eef-a7f4-5be02257ac78" />


---

## 📄 Licencia

Este proyecto se comparte con fines académicos / institucionales. Si deseas reutilizarlo, contacta al autor del repositorio.
