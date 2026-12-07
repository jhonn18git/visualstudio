# 27 · Préstamo de equipos médicos a asegurados de la CNS (SOAP en Java)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

Misma lógica que la **práctica de bibliotecas** del Inge: el **encargado** (Forms) verifica al asegurado en la CNS (SOAP), busca en el catálogo por **GraphQL** y registra / devuelve por **REST** con JWT. El **control de salida** (Java) pregunta a la Central por **socket TCP** si el unidad puede salir. El **asegurado** ve lo suyo en la web (GraphQL) con los vencidos en rojo.

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Cns` | SOAP en **Java (JAX-WS)**, proyecto Maven: `verificarAsegurado` y `nombreAsegurado` | NetBeans → *Open Project* → *Run* (`F6`) | 8086 |
| `Central` | Node: REST `/api/prestamo` con JWT + GraphQL `/graphql` en el mismo servidor (crea las tablas y los datos) | `npm run dev` | 3000 |
| `ServidorSalida` | Java: servidor TCP de la Central (lee la base con JDBC y guarda cada salida) | NetBeans → `F6` | 5000 |
| `PuertaAlmacen` | Java: el lector del control de salida (cliente TCP) | NetBeans → `F6` (escribe en *Output*) | — |
| `Almacen` | Forms del encargado | Visual Studio → `Almacen.sln` → `F5` | — |
| `Web` | Página del asegurado (GraphQL) | Doble clic en `index.html` | — |

Base de datos: **`bd_equipos_medicos`** (crearla vacía en phpMyAdmin).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** → phpMyAdmin → *Nueva* → **`bd_equipos_medicos`**.
2. Descomprimir `27-equipos-medicos.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*.
3. VS Code → *File → Open Folder* → `C:\examen\27-equipos-medicos` → *Terminal → New Terminal*:
   - `cd Central` → `npm run dev` (la primera vez crea las tablas y carga los datos)
4. NetBeans: *Open Project* → `Cns` → *Run* (`F6`). Debe decir `Servicio SOAP ... publicado en http://localhost:8086/ServicioCns`. WSDL: `http://localhost:8086/ServicioCns?wsdl`.
   > Es Maven y usa `jaxws-rt 4.0.3` (la misma que el Inge usa en `tema7/10-05 SOAP/ClienteJava`). Si es la primera vez y no la tienes descargada, necesita internet una vez para bajarla.
5. NetBeans: *Open Project* → `ServidorSalida` → `F6` (dice `esperando en el puerto 5000`).
6. NetBeans: *Open Project* → `PuertaAlmacen` → `F6` → en *Output* escribe el código y el CI.
7. Visual Studio (otra ventana): `Almacen\Almacen.sln` → `F5`.
8. Navegador: `Web\index.html`.

## Datos de prueba

Usuario: **almacen** / **123456**.

CNS: `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores (**no habilitado**), `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Catálogo (5 equipos, 2 unidades de cada uno):

| Equipo | Tipo | Códigos |
|---|---|---|
| Silla de ruedas | Movilidad | `EQM-001`, `EQM-002` |
| Muletas | Movilidad | `EQM-003`, `EQM-004` |
| Andador | Movilidad | `EQM-005`, `EQM-006` |
| Nebulizador | Respiratorio | `EQM-007`, `EQM-008` |
| Tensiometro | Control | `EQM-009`, `EQM-010` |

`EQM-010` ya está ocupado: es el prestamo **PM-0001** de `8888888` (Luis Choque Condori), **vencido** hace 3 días.

Reglas: 7 días de plazo, máximo **2** prestamos activos por asegurado, no se registra si tiene uno vencido.

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| CI `1234567` → Verificar | Almacen | Juan Perez Mamani - ASEGURADO VIGENTE |
| CI `5555555` → Verificar | Almacen | NO ASEGURADO o sin vigencia, no deja registrar |
| Buscar `Movilidad` | Almacen (GraphQL) | Lista de unidades disponibles |
| Registrar `EQM-001` para `1234567` | Almacen | 201 `PM-0002`, límite = hoy + 7 |
| Otro asegurado con `EQM-001` | Almacen | 409 no está disponible |
| Código `NO-999` | REST | 404 |
| Registrar a `8888888` | Almacen | 409 tiene `PM-0001` vencido |
| Pasar el límite de 2 | Almacen | 409 llegó al límite |
| Control: `EQM-001` + `1234567` | PuertaAlmacen | SALIDA PERMITIDA - Juan Perez Mamani |
| Control: `EQM-001` + `7654321` | PuertaAlmacen | ALARMA: a nombre de otro asegurado |
| Control: `EQM-002` + `1234567` | PuertaAlmacen | ALARMA: no tiene prestamo activo |
| Control: `ZZ-1` | PuertaAlmacen | ALARMA: no está registrado |
| Devolver `PM-0002` (2 veces) | Almacen | 200 devuelto · 409 |
| CI `8888888` | Web | `PM-0001` en rojo (VENCIDO) |

En phpMyAdmin, la tabla `salidas` guarda cada paso por el control con fecha y hora.

## Contratos

**SOAP Java** `http://localhost:8086/ServicioCns` (namespace `http://cns/`): `boolean verificarAsegurado(String ci)`, `String nombreAsegurado(String ci)` ("" si no existe).

**REST** `http://localhost:3000/api` (todo con token salvo login; errores `{ "mensaje": ... }`):

| Método y ruta | Respuestas |
|---|---|
| `POST /login` `{usuario, password}` | 200 `{token, nombre}` · 401 |
| `GET /prestamo?ci=&estado=` | 200 lista |
| `GET /prestamo/{codigo}` | 200 · 404 |
| `POST /prestamo` `{ci, nombre, codigo_unidad}` | 201 · 404 · 409 · 422 |
| `PUT /prestamo/{codigo}` (devolver) | 200 · 404 · 409 |

**GraphQL** `http://localhost:3000/graphql`:

```graphql
{ equipos(texto: "Movilidad") { nombre tipo disponibles unidades { codigo } } }
{ prestamos(ci: "8888888") { codigo nombre codigo_unidad fecha_limite vencido } }
```

**Socket TCP** `localhost:5000`: `SALIDA|codigo|ci` → `PERMITIDO|nombre|fecha_limite` · `ALERTA|motivo` · `ERROR|motivo`.

## Para defender

- El Forms habla **directo** con la CNS por SOAP: es un sistema externo; la Central no lo toca.
- Lo consume con una **referencia de servicio** (`srCns`), igual que en el repo del Inge (`srOperaciones`): `srCns.ServicioCnsClient cliente = new srCns.ServicioCnsClient();`. Si cambia el puerto: clic derecho en *Connected Services → srCns → Actualizar referencia de servicio*.
- GraphQL para buscar: el cliente pide solo los campos que muestra; `disponibles` y `vencido` son campos calculados en el resolver.
- El prestamo es un recurso REST: `POST` lo crea (estado `prestado`), `PUT` lo devuelve (`devuelto`). Nunca se borra.
- El control de salida usa **socket TCP** porque necesita respuesta inmediata; el servidor es multihilo (un `Thread` por conexión) y usa `PreparedStatement`.
- El mensaje lleva el CI: así se detecta si alguien saca algo que está a nombre de otro.
- Las tres partes (REST, GraphQL, TCP) usan la **misma base MySQL**.
- SOAP en Java: `@WebService` + `@WebMethod` y `Endpoint.publish(url, servicio)`; el WSDL se genera solo en `?wsdl`.
