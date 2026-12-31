# GiftMind — Gestor Anónimo de Regalos

Aplicación web ligera (PWA estática en `index.html`) para organizar perfiles anónimos, ideas de regalos, presupuestos, valoraciones, búsquedas en tiendas y respaldos por entidades sin depender de un backend. Está pensada para ejecutarse en navegador o móvil, versionarse en GitHub y servir como base para una futura migración a apps nativas (iOS/Android) con soporte multiidioma.

---

## Tabla de contenidos

- [Definición y enfoque](#definición-y-enfoque)
- [Funcionalidades principales](#funcionalidades-principales)
- [Arquitectura y estructura de archivos](#arquitectura-y-estructura-de-archivos)
- [Modelo de datos y esquemas JSON](#modelo-de-datos-y-esquemas-json)
- [Exportación, importación y fusión](#exportación-importación-y-fusión)
- [Motor de afinidad y propuestas dinámicas](#motor-de-afinidad-y-propuestas-dinámicas)
- [Integración con tiendas y enlaces](#integración-con-tiendas-y-enlaces)
- [Puesta en marcha y despliegue](#puesta-en-marcha-y-despliegue)
- [Privacidad y buenas prácticas en GitHub](#privacidad-y-buenas-prácticas-en-github)
- [Consideraciones para migración nativa y multiidioma](#consideraciones-para-migración-nativa-y-multiidioma)
- [Limitaciones conocidas](#limitaciones-conocidas)

---

## Definición y enfoque

**GiftMind** resuelve un problema cotidiano: recordar qué regalar a cada persona, respetar presupuestos globales y por perfil, evitar repetir ideas ya descartadas y registrar el historial de regalos realizados con valoración.

Principios de diseño aplicados en la versión actual:
- **Privacidad por defecto:** perfiles basados en alias (sin nombre completo ni datos sensibles), con persistencia local en `localStorage`.
- **Cero infraestructura obligatoria:** un único `index.html` autocontenido en lógica y estilos, complementado por ficheros JSON externos opcionales (`catalog.json`, `stores.json`, `manifest.json`).
- **Portabilidad real:** exportación e importación por entidades para mover datos entre navegadores, repositorios o futuros clientes nativos.

---

## Funcionalidades principales

### 1. Inicio (Dashboard)
- Seguimiento del **presupuesto general** (`gastado / globalBudget`), barra de progreso y saldo disponible.
- Contadores rápidos de **perfiles**, **ideas** y **regalos realizados** (`comprado`, `entregado`, `pasado`).
- Listado de los **últimos regalos guardados** con alias, estado, precio y valoración.

### 2. Personas (Perfiles anónimos)
- Alta, edición y borrado de perfiles con: `alias`, rango de edad (`0-12` a `65+`), sexo, localidad, profesión/educación, etiquetas de gustos (`tags`) y presupuesto individual.
- Vista de gasto acumulado frente al presupuesto por persona.
- Acceso directo a la **ficha modal de regalos e ideas** de cada persona.

### 3. Ficha modal por persona (`#personGiftsModal`)
- **Filtros de estado:** *Todos*, *Ideas*, *Comprando* y *Realizados*.
- **Ordenación de regalos guardados:** orden original, precio ascendente/descendente y valoración ascendente/descendente (enviando los elementos sin valorar al final).
- **Valoración y edición en capas:** el modal de regalo (`#giftModal`) se sitúa por encima (`top-modal`) para valorar o editar sin quedar oculto.
- **Ideas propuestas dinámicas:** recomendaciones calculadas para ese perfil, con selector de orden (*Afinidad*, *Precio ↑*, *Precio ↓*), botón de rotación (*↻ Otras afines*) y relleno estable al eliminar una propuesta.

### 4. Ideas y carga masiva
- Selector de perfil para recomendaciones generales, botón *Más ideas* y copia de la lista al portapapeles.
- Restauración de ideas descartadas por perfil.
- **Carga por comas para una persona** (eligiendo el estado inicial).
- **Carga de ideas generales al catálogo** con etiquetas opcionales.

### 5. Regalos y Realizados
- Pestaña **Regalos** con filtros (*Ideas y comprando*, *Solo ideas*, *Comprando*, *Todos*) y alta/edición manual.
- Pestaña **Realizados** con resumen de importe y filtros por `comprado`, `entregado` o `pasado`.
- Soporte para parámetros de compartición en URL (`shareTitle`/`title` y `shareUrl`/`url`) mediante `consumeShareParams()`.

### 6. Webs y ofertas
- Gestión de tiendas con plantillas de búsqueda (`{q}`) y URL de ofertas opcional.
- Activación/pausa, edición, borrado y rotación de páginas sugeridas.
- Generador de búsquedas de ofertas cruzando tiendas activas con las etiquetas y presupuesto del perfil.
- Enlaces en fichas de regalos e ideas **colapsados por defecto** (`<details class="store-details">`) para no saturar listas largas.

---

## Arquitectura y estructura de archivos
.
├── index.html          # Aplicación completa (HTML, CSS y JS)
├── catalog.json        # Catálogo externo de ideas (opcional, cargado vía fetch)
├── stores.json         # Tiendas por defecto (opcional, cargado vía fetch)
├── manifest.json       # Metadatos PWA (referenciado en <link rel="manifest">)
├── .gitignore          # Exclusión de respaldos privados y ficheros temporales
└── README.md           # Documentación del proyecto


## Carga de datos al iniciar:
Lectura síncrona de localStorage bajo la clave giftmind_data_v1.Renderizado inicial y consumo de parámetros de compartición en la URL.Carga asíncrona (cache: 'no-store') de ./catalog.json y ./stores.json, fusionando con customIdeas y stores del usuario; si no existen o fallan, se usan respaldos mínimos en memoria.Modelo de datos y esquemas JSONVersión de esquema actual: 1.0.0.Entidad / FicheroFormaCampos principalesmanifest.jsonObjetoapp, schemaVersion, exportedAt, countsbudget.jsonObjetoglobalBudget (número)profiles.jsonArrayid, alias, age, sex, city, job, tags[], budgetgifts.jsonArrayid, profileId, title, price, status, notes, rating, reviewcustom_ideas.jsonArraytitle, price, tags[], isCustomdismissed_ideas.jsonMapa{ [profileId]: string[] } (títulos en minúsculas)stores.jsonArrayid, name, url, dealsUrl, enabledcatalog.jsonArraytitle, price, tags[] (catálogo externo)Estados válidos de gift.status: idea, comprando, comprado, entregado, pasado.Exportación, importación y fusiónDesde el modal Datos / JSON es posible:Exportar:Bundle JSON único (giftmind-bundle-YYYY-MM-DD.json) con manifest + entities.Bundle + ficheros separados (descarga escalonada de cada entidad).Entidad suelta para cualquiera de los 7 ficheros del esquema.Importar:Soporta bundles por entidades, respaldos heredados v1 y ficheros individuales.Fusionar por ID (por defecto): conserva datos existentes y actualiza/añade coincidencias por id (o título/clave equivalente).Reemplazar: sobrescribe únicamente las entidades presentes en el archivo importado.Motor de afinidad y propuestas dinámicasgetAffinityTokens(profileId) construye el contexto de cada persona a partir de:Sus tags declarados (baseTags).Palabras de longitud igual o mayor a 4 extraídas de title y notes de sus regalos guardados, cruzadas con títulos del catálogo para inferir etiquetas adicionales (inferredTags).La puntuación prioriza coincidencias directas con baseTags, coincidencias inferidas y encaje con el presupuesto del perfil. Al descartar una propuesta en la ficha de persona, se añade a dismissedIdeas[profileId] y se re-renderiza la lista sin alterar el desplazamiento manual (personProposalOffset), rellenando el hueco con la siguiente candidata afín.Integración con tiendas y enlacesCada tienda define url con el marcador {q} (si falta, el término codificado se concatena al final).Los enlaces se abren con target="_blank" rel="noopener".Al exportar un bundle, buildEntitiesBundle() incluye las tiendas activas/combinadas (getActiveStores()).Puesta en marcha y despliegueSirve la carpeta con un servidor HTTP local (necesario para que fetch('./catalog.json') y fetch('./stores.json') funcionen sin restricciones de file://):Bashpython3 -m http.server 8080
Abre http://localhost:8080 en el navegador o instala la PWA desde el menú del móvil.Para publicar en GitHub Pages, sube index.html, catalog.json, stores.json y manifest.json a la rama configurada.Privacidad y buenas prácticas en GitHubAunque se usen alias, las notas o reseñas pueden contener pistas personales. Evita subir respaldos reales al repositorio.Ejemplo de .gitignore:Fragmento de códigobackups/
*-backup-*.json
giftmind-bundle-*.json
.DS_Store
Mantén en el repositorio solo catalog.json, stores.json y, si acaso, datos ficticios de ejemplo.Consideraciones para migración nativa y multiidiomaAlmacenamiento: sustituir localStorage por SQLite, SwiftData (iOS) o Room (Android), conservando el importador/exportador de entidades JSON.Multiidioma (i18n): desacoplar etiquetas UI, claves canónicas de tags, catálogos por idioma, monedas (€, $, etc.), formatos numéricos y dominios de tiendas por región.Empaquetado: valorar Capacitor (reutilización máxima de la v1), Flutter/React Native (base compartida con UI nativa) o SwiftUI + Jetpack Compose (máxima integración por plataforma).Limitaciones conocidasSin sincronización en la nube: los cambios viven en el dispositivo hasta que se exportan e importan manualmente.Precios orientativos: los importes del catálogo no se actualizan en tiempo real ni consultan APIs de comercios.Descargas múltiples en móvil: exportar Bundle + ficheros separados puede requerir confirmación del navegador en algunos sistemas operativos; el Bundle JSON único es el más fiable.Consistencia de stores al borrar: si se elimina una tienda de origen externo en sesión, conviene revisar stores.json o el bundle exportado para evitar reapariciones en futuras cargas.