# API de Carga de Archivos - Órdenes de Compra

Endpoint para la carga de archivos de órdenes de compra al sistema Kontroll.

---

## Información General

| Campo | Valor |
|-------|-------|
| **URL Pruebas** | `https://us-central1-kontroll-platform-qa-ba160.cloudfunctions.net/uploadFile` |
| **URL Prod** | `https://us-central1-kontroll-platform.cloudfunctions.net/uploadFile` |
| **Método** | `POST` |
| **Content-Type** | `multipart/form-data` |
| **Autenticación** | Header `x-api-key` |
| **Tamaño máximo por archivo** | 32 MB |
| **Archivos por request** | Hasta 5 |
| **Timeout** | 300 segundos |

---

## Autenticación

La autenticación del servicio se realiza mediante una API Key, la cual debe enviarse en cada solicitud para permitir el acceso a los endpoints.

```
x-api-key: API_KEY
```

> Si el header no está presente o el valor es incorrecto, el endpoint retornará `401 Unauthorized`.

---

## Parámetros (form-data)

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `file` | `file` | ✅ Sí | Archivo(s) de orden de compra a cargar. Se pueden enviar múltiples archivos en un mismo request (máximo 5). |
| `folder` | `string` | ❌ No | Subcarpeta para organizar los archivos (ej: `2024`, `proveedor-abc`). Si no se envía, se usa la ruta por defecto. |

---

## Ejemplos de Integración

### cURL - Un archivo

```bash
curl -X POST \
  'https://us-central1-kontroll-platform-qa-ba160.cloudfunctions.net/uploadFile' \
  -H 'x-api-key: API_KEY' \
  -F 'file=@/ruta/al/archivo/orden_compra.pdf'
```

### cURL - Múltiples archivos

```bash
curl -X POST \
  'https://us-central1-kontroll-platform-qa-ba160.cloudfunctions.net/uploadFile' \
  -H 'x-api-key: API_KEY' \
  -F 'file=@/ruta/orden_compra_001.pdf' \
  -F 'file=@/ruta/orden_compra_002.xlsx' \
  -F 'file=@/ruta/orden_compra_003.pdf'
```

### cURL - Con carpeta opcional

```bash
curl -X POST \
  'https://us-central1-kontroll-platform-qa-ba160.cloudfunctions.net/uploadFile' \
  -H 'x-api-key: API_KEY' \
  -F 'folder=2024-Q1' \
  -F 'file=@/ruta/orden_compra.pdf'
```

### JavaScript (fetch)

```javascript
const formData = new FormData();
formData.append('file', fileInput.files[0]);

const response = await fetch(
  'https://us-central1-kontroll-platform-qa-ba160.cloudfunctions.net/uploadFile',
  {
    method: 'POST',
    headers: {
      'x-api-key': 'API_KEY',
    },
    body: formData,
  }
);

const data = await response.json();
console.log(data);
```

### JavaScript - Múltiples archivos

```javascript
const formData = new FormData();

// Agregar varios archivos
for (const file of selectedFiles) {
  formData.append('file', file);
}

const response = await fetch(
  'https://us-central1-kontroll-platform-qa-ba160.cloudfunctions.net/uploadFile',
  {
    method: 'POST',
    headers: {
      'x-api-key': 'API_KEY',
    },
    body: formData,
  }
);

const data = await response.json();
console.log(data);
```

### Python (requests)

```python
import requests

url = "https://us-central1-kontroll-platform-qa-ba160.cloudfunctions.net/uploadFile"

headers = {
    "x-api-key": "API_KEY"
}

files = {
    "file": ("orden_compra.pdf", open("orden_compra.pdf", "rb"), "application/pdf")
}

response = requests.post(url, headers=headers, files=files)
print(response.json())
```

### C# (HttpClient)

```csharp
using var client = new HttpClient();
client.DefaultRequestHeaders.Add("x-api-key", "API_KEY");

using var content = new MultipartFormDataContent();
var fileBytes = File.ReadAllBytes("orden_compra.pdf");
content.Add(new ByteArrayContent(fileBytes), "file", "orden_compra.pdf");

var response = await client.PostAsync(
    "https://us-central1-kontroll-platform-qa-ba160.cloudfunctions.net/uploadFile",
    content
);

var result = await response.Content.ReadAsStringAsync();
Console.WriteLine(result);
```

---

## Respuestas

### 200 - Carga exitosa

```json
{
  "success": true,
  "filesUploaded": 1,
  "files": [
    {
      "fileName": "orden_compra.pdf",
      "storagePath": "a1b2c3d4_orden_compra.pdf",
      "downloadUrl": "https://...",
      "size": 2048576,
      "mimeType": "application/pdf"
    }
  ]
}
```

**Campos del response:**

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `success` | `boolean` | `true` si la carga fue exitosa |
| `filesUploaded` | `number` | Cantidad de archivos cargados |
| `files` | `array` | Detalle de cada archivo cargado |
| `files[].fileName` | `string` | Nombre original del archivo |
| `files[].storagePath` | `string` | Ruta interna del archivo en el sistema |
| `files[].downloadUrl` | `string` | URL de descarga permanente (no expira) |
| `files[].size` | `number` | Tamaño del archivo en bytes |
| `files[].mimeType` | `string` | Tipo MIME del archivo |

### 400 - Bad Request

```json
{
  "success": false,
  "error": "Se requiere al menos un archivo."
}
```

### 401 - Unauthorized

```json
{
  "success": false,
  "error": "API key inválida o no proporcionada."
}
```

### 405 - Method Not Allowed

```json
{
  "success": false,
  "error": "Método no permitido. Use POST."
}
```

### 500 - Error Interno

```json
{
  "success": false,
  "error": "El archivo \"archivo.pdf\" excede el límite de 32MB"
}
```

---

## Límites

| Concepto | Valor |
|----------|-------|
| Tamaño máximo por archivo | 32 MB |
| Archivos por request | 5 |
| Timeout del endpoint | 300 segundos |
| URL de descarga | Permanente (no expira) |

---

## Formatos de archivo soportados

El endpoint acepta cualquier tipo de archivo. Los formatos más comunes para órdenes de compra:

- **PDF** (`.pdf`)
- **Excel** (`.xlsx`, `.xls`)

---

## Códigos de error HTTP

| Código | Significado |
|--------|-------------|
| `200` | Archivo(s) cargado(s) correctamente |
| `400` | No se envió ningún archivo |
| `401` | API key inválida o no proporcionada |
| `405` | Método HTTP diferente a POST |
| `500` | Error interno o archivo excede el límite de 32MB |
