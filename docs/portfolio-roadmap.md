# Plan de reorganización del portfolio 2.0

Fecha de inicio: 2026-12-15.

## Inventario y conservación

La rama `archive/data-science-2026-12-15` conserva la versión original de `main` al inicio de la reorganización: 23 archivos, agrupados en tres directorios de formación y un README. No se eliminan ni se trasladan todavía los archivos.

| Directorio original | Contenido | Destino propuesto |
| --- | --- | --- |
| Certificado ciencia de datos IBM | SpaceX, SQL y Dash | data-science-portfolio |
| Proyectos Data Analyst | Tableau, series temporales, nivel del mar y otros análisis | data-science-portfolio |
| Proyectos ciencia de datos | MNIST, Keras y Titanic | data-science-portfolio |

## Repositorios objetivo

Nombres provisionales, pendientes de creación y revisión.

| Repositorio | Función |
| --- | --- |
| antalvort | README de perfil profesional |
| Mi-portfolio | Índice general |
| chatgpt-legacy | Aplicación personal de IA local |
| odoo-accounting-airbag | Caso de estudio o código autorizado |
| odoo-multifactura | Caso de estudio o código autorizado |
| pdf-contract-manager | Aplicación de escritorio para documentos PDF |
| odoo-addons | Módulos publicables |
| n8n-business-automations | Ejemplos publicables de automatización |
| data-science-portfolio | Archivo formativo con historial |

## Criterios de trabajo

- main: versión estable; no modificar directamente sin aprobación.
- development: preparación y revisión de cambios.
- feature/*: desarrollos aislados cuando sea necesario.
- No publicar código de terceros, información empresarial, credenciales, datos reales ni instaladores sin revisar derechos, seguridad y licencias.
- Mantener documentación, instrucciones de instalación, ejemplos y pruebas verificables.
- No retirar los directorios antiguos hasta verificar su copia y su historial en el repositorio de destino.

## Fases

- [x] Inventario inicial y rama de conservación.
- [x] Rama development e índice inicial.
- [ ] Crear repositorio de datos y verificar migración.
- [ ] Actualizar presentación del perfil.
- [ ] Revisar y preparar publicación del asistente local.
- [ ] Seleccionar casos de estudio y módulos Odoo autorizados.
- [ ] Revisar aplicaciones PDF y automatizaciones.
- [ ] Destacar repositorios terminados y actualizar enlaces profesionales.
