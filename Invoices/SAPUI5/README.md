9.2

## Application Details
|               |
| ------------- |
|**Generation Date and Time**<br>Wed Jan 21 2026 17:18:17 GMT+0000 (Coordinated Universal Time)|
|**App Generator**<br>SAP Fiori Application Generator|
|**App Generator Version**<br>1.20.1|
|**Generation Platform**<br>SAP Business Application Studio|
|**Template Used**<br>Basic|
|**Service Type**<br>None|
|**Service URL**<br>N/A|
|**Module Name**<br>sapui5|
|**Application Title**<br>Invoices|
|**Namespace**<br>logaligroup|
|**UI5 Theme**<br>sap_horizon|
|**UI5 Version**<br>1.143.2|
|**Enable TypeScript**<br>False|
|**Add Eslint configuration**<br>False|

## sapui5

Invoices LIst

### Starting the generated app

-   This app has been generated using the SAP Fiori tools - App Generator, as part of the SAP Fiori tools suite.  To launch the generated application, run the following from the generated application root folder:

```
    npm start
```

#### Pre-requisites:

1. Active NodeJS LTS (Long Term Support) version and associated supported NPM version.  (See https://nodejs.org)


Perfecto 👌 Aquí tienes **todo unificado en formato Markdown (.md)** listo para guardar como documentación:

---

# 📄 MockServer en SAPUI5 – Documentación funcional

## 🎯 Objetivo

El **MockServer** permite ejecutar una aplicación SAPUI5 utilizando **datos ficticios (mock data)** en lugar de consumir un servicio OData real.

Su propósito es facilitar:

- Desarrollo desacoplado del backend
- Pruebas funcionales
- Validación UI/UX
- Simulación de errores y latencia

---

## 🧩 Arquitectura general

El fichero define un módulo SAPUI5 mediante `sap.ui.define` que devuelve un objeto:

```js
oMockServerInterface
````

Este objeto expone el método principal:

```js
init()
```

Encargado de inicializar y arrancar el servidor mock.

---

## 🚀 Flujo de inicialización

### 1️⃣ Carga del `manifest.json`

Se carga el descriptor de la aplicación mediante:

```js
new JSONModel(sManifestUrl)
```

Una vez cargado, se obtiene la configuración del `dataSource` principal (`mainService`).

---

### 2️⃣ Lectura de parámetros de la URL

Se analizan flags desde:

```js
window.location.href
```

Ejemplos:

* `serverDelay`
* `metadataError`
* `errorType`

Estos parámetros permiten modificar dinámicamente el comportamiento del MockServer.

---

### 3️⃣ Resolución de rutas relevantes

Se construyen las URLs necesarias:

* Ruta base de la aplicación
* Ruta de los JSON mock (`mockdata/`)
* Ruta del `metadata.xml`
* `rootUri` del servicio OData simulado

👉 **rootUri** define qué peticiones serán interceptadas.

---

### 4️⃣ Creación o reinicialización del MockServer

```js
if (!oMockServer) {
   oMockServer = new MockServer(...)
} else {
   oMockServer.stop()
}
```

Si existe una instancia previa, se detiene para evitar:

* Interceptores duplicados
* Configuraciones inconsistentes

---

### 5️⃣ Configuración global

```js
MockServer.config({
   autoRespond: true,
   autoRespondAfter: delay
})
```

* **autoRespond** → Respuestas automáticas
* **autoRespondAfter** → Latencia simulada

---

### 6️⃣ Simulación del servicio OData

```js
oMockServer.simulate(sMetadataUrl, {
   sMockdataBaseUrl,
   bGenerateMissingMockData
})
```

Este paso:

✔ Lee `metadata.xml`
✔ Genera endpoints OData ficticios
✔ Consume JSON mock si existen
✔ Genera datos dummy en memoria si faltan

---

### 7️⃣ Simulación de errores (opcional)

#### ❌ Error en metadata

Activado mediante:

* `metadataError` en opciones
* `?metadataError=true` en URL

👉 Fuerza HTTP 500 en `$metadata`.

---

#### ❌ Error en requests

Activado mediante:

* `errorType` en opciones
* `?errorType=badRequest|serverError`

👉 Fuerza:

* `400` → badRequest
* `500` → resto

Aplicable a todas las rutas simuladas.

---

### 8️⃣ Arranque del MockServer

```js
oMockServer.start()
```

👉 A partir de aquí:

✔ Requests OData interceptadas
✔ Respuestas mock devueltas

---

### 9️⃣ Resolución de la Promise

* `resolve()` → Inicialización correcta
* `reject()` → Error al cargar manifest

---

## ✅ Resultado

La aplicación:

✔ Cree consumir backend real
✔ Opera con datos ficticios
✔ Permite simular errores y latencia

---

## 🎯 Beneficios en desarrollo

El MockServer permite:

✅ Desarrollar sin backend disponible
✅ Validar UX/UI tempranamente
✅ Simular fallos técnicos
✅ Acelerar pruebas funcionales
✅ Reducir dependencias entre equipos

---

---

# ⚡ MockServer en SAPUI5 – Resumen ultra corto

👉 **MockServer = backend OData falso**

### 🎯 ¿Para qué sirve?

✅ Desarrollo sin backend
✅ Pruebas UI/UX
✅ Simular errores
✅ Simular latencia

---

### 🚀 Flujo básico

1️⃣ Cargar `manifest.json`
2️⃣ Obtener `mainService`
3️⃣ Resolver rutas (`metadata.xml`, `mockdata/`)
4️⃣ Crear / reinicializar MockServer
5️⃣ Configurar (`autoRespond`, `delay`)
6️⃣ `simulate()` → metadata + JSON
7️⃣ (Opcional) Forzar errores
8️⃣ `start()`

---

### 🧩 Elementos clave

* **rootUri** → URL interceptada
* **metadata.xml** → estructura OData
* **mockdata JSON** → datos ficticios
* **autoRespond** → respuestas automáticas
* **autoRespondAfter** → delay artificial

---

### ❌ Simulación de errores

* `metadataError=true` → rompe `$metadata`
* `errorType=badRequest` → HTTP 400
* `errorType=serverError` → HTTP 500

---

### ✅ Resultado

✔ Requests interceptadas
✔ Datos mock devueltos

---

### 🧠 Idea clave

MockServer **no es lógica funcional**, es infraestructura de **testing/desarrollo**.

```