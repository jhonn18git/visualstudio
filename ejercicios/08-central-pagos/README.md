# 08 · Central de pagos (práctica del Inge: SOAP que orquesta GraphQL y REST)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

Aquí el **SOAP no es un servicio de datos, es el orquestador**: el **ClientePagos** (Forms) solo habla SOAP con el **ServidorPagos** (C#), y este valida al cliente en el **SEGIP** (GraphQL Node) y trae/paga las facturas de **CESSA** y **ELAPAS** (dos REST Laravel con JWT, cada uno con su base).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Node GraphQL `persona(ci)` (crea `bd_segip` con `sync()`) | `node server.js` | 4000 |
| `Cessa` | Laravel REST facturas de luz + JWT | `php artisan migrate:fresh --seed` → `php artisan serve --port=8001` | 8001 |
| `Elapas` | Laravel REST facturas de agua + JWT | `php artisan migrate:fresh --seed` → `php artisan serve --port=8002` | 8002 |
| `ServidorPagos` | SOAP C# ASMX: `verDeuda` y `PagarDeuda` | Visual Studio → `ServidorPagos.sln` → `Ctrl + F5` | 51305 |
| `ClientePagos` | Forms: CI + apellidos + nombres → ver deudas → pagar | Visual Studio → `ClientePagos.sln` → `F5` | — |

Bases: **`bd_segip`**, **`bd_cessa`**, **`bd_elapas`** (crearlas vacías).

## Levantar todo

1. XAMPP → MySQL → crear las 3 bases.
2. Descomprimir `08-central-pagos.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer* (ya trae `vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *Open Folder* `C:\examen\08-central-pagos` → *Terminal → New Terminal* → `cd Segip` → `node server.js`
4. Otra terminal: `cd Cessa` → `php artisan migrate:fresh --seed` → `php artisan serve --port=8001`
5. Otra terminal: `cd Elapas` → `php artisan migrate:fresh --seed` → `php artisan serve --port=8002`
6. Visual Studio: `ServidorPagos\ServidorPagos.sln` → `Ctrl + F5` → `http://localhost:51305/ServidorPagos.asmx`
7. Visual Studio (otra ventana): `ClientePagos\ClientePagos.sln` → `F5`.

## Datos de prueba

SEGIP: `1234567` JUAN PEREZ MAMANI, `7654321` MARIA LOPEZ QUISPE, `5555555` CARLOS ROJAS FLORES, `4433221` ANA VARGAS SOTO, `8888888` LUIS CHOQUE CONDORI.

| Empresa | Código | CI | Periodo | Bs | Estado |
|---|---|---|---|---|---|
| CESSA | CES-1001 | 1234567 | 2026-10 | 120.50 | pendiente |
| CESSA | CES-1002 | 1234567 | 2026-11 | 98.00 | pendiente |
| CESSA | CES-1003 | 1234567 | 2026-09 | 110.00 | pagada |
| CESSA | CES-1004 | 7654321 | 2026-11 | 75.30 | pendiente |
| CESSA | CES-1005 | 4433221 | 2026-11 | 64.00 | pagada |
| ELAPAS | ELA-2001 | 1234567 | 2026-11 | 45.00 | pendiente |
| ELAPAS | ELA-2002 | 5555555 | 2026-10 | 38.50 | pendiente |
| ELAPAS | ELA-2003 | 5555555 | 2026-11 | 41.20 | pendiente |
| ELAPAS | ELA-2004 | 7654321 | 2026-10 | 30.00 | pagada |

## Pruebas

| Caso | Resultado |
|---|---|
| 1234567 · PEREZ · MAMANI · JUAN | 3 deudas (CES-1001, CES-1002, ELA-2001), total Bs 263.50 |
| Mismo CI con apellido LOPEZ | Fault: Los datos no coinciden con el SEGIP |
| CI 999 | Fault: El CI 999 no esta registrado en el SEGIP |
| 8888888 · CHOQUE · CONDORI · LUIS | No tiene deudas pendientes |
| Pagar CES-1001 | "Pago registrado en CESSA: factura CES-1001 por Bs 120.50", se refresca la lista |
| Pagar la misma por Postman/otra vez | Fault: La factura CES-1001 ya esta pagada |
| `GET http://localhost:8001/api/facturas` sin token | 401 |

## Contratos

**SOAP** `http://localhost:51305/ServidorPagos.asmx`:
- `Deuda[] verDeuda(string ci, string primerApellido, string segundoApellido, string nombres)`
- `string PagarDeuda(Deuda deuda)` con `Deuda { Empresa, Codigo, Ci, Titular, Periodo, Monto, Estado }`

**GraphQL SEGIP** `http://localhost:4000/graphql`:

```graphql
query($ci: String!) { persona(ci: $ci) { ci nombres primerApellido segundoApellido } }
```

**REST CESSA / ELAPAS** `http://localhost:8001/api` y `http://localhost:8002/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login {email, password}` | no | 200 `{token}` · 401 |
| `GET /facturas?ci=&estado=pendiente` | sí | 200 lista |
| `GET /facturas/{codigo}` | sí | 200 · 404 |
| `PUT /facturas/{codigo}/pagar` | sí | 200 · 404 · 409 |

## Para defender

- El cliente no sabe que existen SEGIP, CESSA ni ELAPAS: solo conoce el WSDL del ServidorPagos (fachada / orquestador). Lo consume con una **referencia de servicio** (`srPagos`), como `srOperaciones` en el repo del Inge: `srPagos.Deuda[] deudas = cliente.verDeuda(...)`.
- El ServidorPagos es **cliente** de GraphQL y de REST: usa `WebClient` + `JavaScriptSerializer` (referencia `System.Web.Extensions` en `Web.config`).
- Los errores de los otros servicios se convierten en `SoapException` (Fault), que el Forms lee de `faultstring`.
- Cada empresa tiene su propia base: es un sistema distribuido de verdad, no una sola base compartida.
- `Deuda` es una clase con propiedades públicas: ASMX la serializa a XML en el WSDL automáticamente.
