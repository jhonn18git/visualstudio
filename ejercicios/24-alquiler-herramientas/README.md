# 24 · Alquiler de herramientas en una ferretería (SOAP en Java)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

Misma lógica que la **práctica de bibliotecas** del Inge: el **vendedor** (Forms) verifica al cliente en el SEGIP (SOAP), busca en el catálogo por **GraphQL** y registra / devuelve por **REST** con JWT. El **control de salida** (Java) pregunta a la Central por **socket TCP** si el unidad puede salir. El **cliente** ve lo suyo en la web (GraphQL) con los vencidos en rojo.

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | SOAP en **Java (JAX-WS)**, proyecto Maven: `verificarCI` y `obtenerNombre` | NetBeans → *Open Project* → *Run* (`F6`) | 8086 |
| `CentralRest` | Laravel: `/api/login` y `/api/alquiler` con JWT (dueño de las tablas) | `php artisan migrate:fresh --seed` → `php artisan serve` | 8000 |
| `CentralGraphql` | Node: `herramientas(texto)` y `alquileres(ci)` | `npm run dev` | 4000 |
| `ServidorSalida` | Java: servidor TCP de la Central (lee la base con JDBC y guarda cada salida) | NetBeans → `F6` | 5000 |
| `PortonAlmacen` | Java: el lector del control de salida (cliente TCP) | NetBeans → `F6` (escribe en *Output*) | — |
| `Vendedor` | Forms del vendedor | Visual Studio → `Vendedor.sln` → `F5` | — |
| `Web` | Página del cliente (GraphQL) | Doble clic en `index.html` | — |

Base de datos: **`bd_ferreteria`** (crearla vacía en phpMyAdmin).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** → phpMyAdmin → *Nueva* → **`bd_ferreteria`**.
2. Descomprimir `24-alquiler-herramientas.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*.
3. VS Code → *File → Open Folder* → `C:\examen\24-alquiler-herramientas` → *Terminal → New Terminal*:
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal (**+**): `cd CentralGraphql` → `npm run dev`
4. NetBeans: *Open Project* → `Segip` → *Run* (`F6`). Debe decir `Servicio SOAP ... publicado en http://localhost:8086/ServicioSegip`. WSDL: `http://localhost:8086/ServicioSegip?wsdl`.
   > Es Maven y usa `jaxws-rt 4.0.3` (la misma que el Inge usa en `tema7/10-05 SOAP/ClienteJava`). Si es la primera vez y no la tienes descargada, necesita internet una vez para bajarla.
5. NetBeans: *Open Project* → `ServidorSalida` → `F6` (dice `esperando en el puerto 5000`).
6. NetBeans: *Open Project* → `PortonAlmacen` → `F6` → en *Output* escribe el código y el CI.
7. Visual Studio (otra ventana): `Vendedor\Vendedor.sln` → `F5`.
8. Navegador: `Web\index.html`.

## Datos de prueba

Usuario: **vendedor@ferreteria.bo** / **123456**.

SEGIP: `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores (**no habilitado**), `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Catálogo (5 herramientas, 2 unidades de cada uno):

| Herramienta | Marca | Códigos |
|---|---|---|
| Taladro | Bosch | `HER-001`, `HER-002` |
| Amoladora | Makita | `HER-003`, `HER-004` |
| Escalera de aluminio | Truper | `HER-005`, `HER-006` |
| Carretilla | Truper | `HER-007`, `HER-008` |
| Martillo demoledor | Bosch | `HER-009`, `HER-010` |

`HER-010` ya está ocupado: es el alquiler **A-0001** de `8888888` (Luis Choque Condori), **vencido** hace 3 días.

Reglas: 2 días de plazo, máximo **2** alquileres activos por cliente, no se registra si tiene uno vencido.

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| CI `1234567` → Verificar | Vendedor | Juan Perez Mamani - CI VIGENTE |
| CI `5555555` → Verificar | Vendedor | CI NO VIGENTE o no existe, no deja registrar |
| Buscar `Bosch` | Vendedor (GraphQL) | Lista de unidades disponibles |
| Registrar `HER-001` para `1234567` | Vendedor | 201 `A-0002`, límite = hoy + 2 |
| Otro cliente con `HER-001` | Vendedor | 409 no está disponible |
| Código `NO-999` | REST | 404 |
| Registrar a `8888888` | Vendedor | 409 tiene `A-0001` vencido |
| Pasar el límite de 2 | Vendedor | 409 llegó al límite |
| Control: `HER-001` + `1234567` | PortonAlmacen | SALIDA PERMITIDA - Juan Perez Mamani |
| Control: `HER-001` + `7654321` | PortonAlmacen | ALARMA: a nombre de otro cliente |
| Control: `HER-002` + `1234567` | PortonAlmacen | ALARMA: no tiene alquiler activo |
| Control: `ZZ-1` | PortonAlmacen | ALARMA: no está registrado |
| Devolver `A-0002` (2 veces) | Vendedor | 200 devuelto · 409 |
| CI `8888888` | Web | `A-0001` en rojo (VENCIDO) |

En phpMyAdmin, la tabla `salidas` guarda cada paso por el control con fecha y hora.

## Contratos

**SOAP Java** `http://localhost:8086/ServicioSegip` (namespace `http://segip/`): `boolean verificarCI(String ci)`, `String obtenerNombre(String ci)` ("" si no existe).

**REST** `http://localhost:8000/api` (todo con token salvo login; errores `{ "mensaje": ... }`):

| Método y ruta | Respuestas |
|---|---|
| `POST /login` `{email, password}` | 200 `{token, nombre}` · 401 |
| `GET /alquiler?ci=&estado=` | 200 lista |
| `GET /alquiler/{codigo}` | 200 · 404 |
| `POST /alquiler` `{ci, nombre, codigo_unidad}` | 201 · 404 · 409 · 422 |
| `PUT /alquiler/{codigo}` (devolver) | 200 · 404 · 409 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ herramientas(texto: "Bosch") { nombre marca disponibles unidades { codigo } } }
{ alquileres(ci: "8888888") { codigo nombre codigo_unidad fecha_limite vencido } }
```

**Socket TCP** `localhost:5000`: `SALIDA|codigo|ci` → `PERMITIDO|nombre|fecha_limite` · `ALERTA|motivo` · `ERROR|motivo`.

## Para defender

- El Forms habla **directo** con el SEGIP por SOAP: es un sistema externo; la Central no lo toca.
- Lo consume con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.ServicioSegipClient cliente = new srSegip.ServicioSegipClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- GraphQL para buscar: el cliente pide solo los campos que muestra; `disponibles` y `vencido` son campos calculados en el resolver.
- El alquiler es un recurso REST: `POST` lo crea (estado `alquilado`), `PUT` lo devuelve (`devuelto`). Nunca se borra.
- El control de salida usa **socket TCP** porque necesita respuesta inmediata; el servidor es multihilo (un `Thread` por conexión) y usa `PreparedStatement`.
- El mensaje lleva el CI: así se detecta si alguien saca algo que está a nombre de otro.
- Las tres partes (REST, GraphQL, TCP) usan la **misma base MySQL**.
- SOAP en Java: `@WebService` + `@WebMethod` y `Endpoint.publish(url, servicio)`; el WSDL se genera solo en `?wsdl`.
