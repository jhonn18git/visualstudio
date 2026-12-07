# 02 · **Práctica bibliotecas** tal cual el enunciado (Node + Java)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

Misma lógica que la **práctica de bibliotecas** del Inge: el **bibliotecario** (Forms) verifica al estudiante en el Kardex Académico (SOAP), busca en el catálogo por **GraphQL** y registra / devuelve por **REST** con JWT. El **control de salida** (Java) pregunta a la Central por **socket TCP** si el ejemplar puede salir. El **estudiante** ve lo suyo en la web (GraphQL) con los vencidos en rojo.

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `KardexAcademico` | SOAP en **Java (JAX-WS)**, proyecto Maven: `verificarMatricula` y `nombreEstudiante` | NetBeans → *Open Project* → *Run* (`F6`) | 8086 |
| `Central` | Node: REST `/api/prestamo` con JWT + GraphQL `/graphql` en el mismo servidor (crea las tablas y los datos) | `npm run dev` | 3000 |
| `ServidorArco` | Java: servidor TCP de la Central (lee la base con JDBC y guarda cada salida) | NetBeans → `F6` | 5000 |
| `ArcoSeguridad` | Java: el lector del control de salida (cliente TCP) | NetBeans → `F6` (escribe en *Output*) | — |
| `Bibliotecario` | Forms del bibliotecario | Visual Studio → `Bibliotecario.sln` → `F5` | — |
| `Web` | Página del estudiante (GraphQL) | Doble clic en `index.html` | — |

Base de datos: **`bd_biblioteca`** (crearla vacía en phpMyAdmin).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** → phpMyAdmin → *Nueva* → **`bd_biblioteca`**.
2. Descomprimir `02-bibliotecas.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*.
3. VS Code → *File → Open Folder* → `C:\examen\02-bibliotecas` → *Terminal → New Terminal*:
   - `cd Central` → `npm run dev` (la primera vez crea las tablas y carga los datos)
4. NetBeans: *Open Project* → `KardexAcademico` → *Run* (`F6`). Debe decir `Servicio SOAP ... publicado en http://localhost:8086/Kardex`. WSDL: `http://localhost:8086/Kardex?wsdl`.
   > Es Maven y usa `jaxws-rt 4.0.3` (la misma que el Inge usa en `tema7/10-05 SOAP/ClienteJava`). Si es la primera vez y no la tienes descargada, necesita internet una vez para bajarla.
5. NetBeans: *Open Project* → `ServidorArco` → `F6` (dice `esperando en el puerto 5000`).
6. NetBeans: *Open Project* → `ArcoSeguridad` → `F6` → en *Output* escribe el código y el RU.
7. Visual Studio (otra ventana): `Bibliotecario\Bibliotecario.sln` → `F5`.
8. Navegador: `Web\index.html`.

## Datos de prueba

Usuario: **admin** / **123456**.

Kardex Académico: `1001` ANA FLORES ROJAS, `1002` PEDRO ROJAS PAZ, `1003` LUIS VARGAS CRUZ (**no habilitado**), `1004` CARLA MENDOZA SOTO, `1005` JORGE QUISPE MAMANI.

Catálogo (5 libros, 2 ejemplares de cada uno):

| Titulo | Autor | Códigos |
|---|---|---|
| Sistemas Distribuidos | George Coulouris | `EJ-001`, `EJ-002` |
| Redes de Computadoras | Andrew Tanenbaum | `EJ-003`, `EJ-004` |
| Sistemas Operativos Modernos | Andrew Tanenbaum | `EJ-005`, `EJ-006` |
| Ingenieria del Software | Ian Sommerville | `EJ-007`, `EJ-008` |
| Fundamentos de Bases de Datos | Abraham Silberschatz | `EJ-009`, `EJ-010` |

`EJ-010` ya está ocupado: es el prestamo **P-0001** de `1005` (JORGE QUISPE MAMANI), **vencido** hace 3 días.

Reglas: 3 días de plazo, máximo **3** prestamos activos por estudiante, no se registra si tiene uno vencido.

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| RU `1001` → Verificar | Bibliotecario | ANA FLORES ROJAS - MATRICULADO |
| RU `1003` → Verificar | Bibliotecario | NO MATRICULADO o no existe, no deja registrar |
| Buscar `Tanenbaum` | Bibliotecario (GraphQL) | Lista de ejemplares disponibles |
| Registrar `EJ-001` para `1001` | Bibliotecario | 201 `P-0002`, límite = hoy + 3 |
| Otro estudiante con `EJ-001` | Bibliotecario | 409 no está disponible |
| Código `NO-999` | REST | 404 |
| Registrar a `1005` | Bibliotecario | 409 tiene `P-0001` vencido |
| Pasar el límite de 3 | Bibliotecario | 409 llegó al límite |
| Control: `EJ-001` + `1001` | ArcoSeguridad | SALIDA PERMITIDA - ANA FLORES ROJAS |
| Control: `EJ-001` + `1002` | ArcoSeguridad | ALARMA: a nombre de otro estudiante |
| Control: `EJ-002` + `1001` | ArcoSeguridad | ALARMA: no tiene prestamo activo |
| Control: `ZZ-1` | ArcoSeguridad | ALARMA: no está registrado |
| Devolver `P-0002` (2 veces) | Bibliotecario | 200 devuelto · 409 |
| RU `1005` | Web | `P-0001` en rojo (VENCIDO) |

En phpMyAdmin, la tabla `salidas` guarda cada paso por el control con fecha y hora.

## Contratos

**SOAP Java** `http://localhost:8086/Kardex` (namespace `http://kardexacademico/`): `boolean verificarMatricula(String ru)`, `String nombreEstudiante(String ru)` ("" si no existe).

**REST** `http://localhost:3000/api` (todo con token salvo login; errores `{ "mensaje": ... }`):

| Método y ruta | Respuestas |
|---|---|
| `POST /login` `{usuario, password}` | 200 `{token, nombre}` · 401 |
| `GET /prestamo?ru=&estado=` | 200 lista |
| `GET /prestamo/{codigo}` | 200 · 404 |
| `POST /prestamo` `{ru, nombre, codigo_ejemplar}` | 201 · 404 · 409 · 422 |
| `PUT /prestamo/{codigo}` (devolver) | 200 · 404 · 409 |

**GraphQL** `http://localhost:3000/graphql`:

```graphql
{ libros(texto: "Tanenbaum") { titulo autor disponibles ejemplares { codigo } } }
{ prestamos(ru: "1005") { codigo titulo codigo_ejemplar fecha_limite vencido } }
```

**Socket TCP** `localhost:5000`: `SALIDA|codigo|ru` → `PERMITIDO|nombre|fecha_limite` · `ALERTA|motivo` · `ERROR|motivo`.

## Para defender

- El Forms habla **directo** con el Kardex Académico por SOAP: es un sistema externo; la Central no lo toca.
- Lo consume con una **referencia de servicio** (`srKardex`), igual que en el repo del Inge (`srOperaciones`): `srKardex.KardexClient cliente = new srKardex.KardexClient();`. Si cambia el puerto: clic derecho en *Connected Services → srKardex → Actualizar referencia de servicio*.
- GraphQL para buscar: el cliente pide solo los campos que muestra; `disponibles` y `vencido` son campos calculados en el resolver.
- El prestamo es un recurso REST: `POST` lo crea (estado `prestado`), `PUT` lo devuelve (`devuelto`). Nunca se borra.
- El control de salida usa **socket TCP** porque necesita respuesta inmediata; el servidor es multihilo (un `Thread` por conexión) y usa `PreparedStatement`.
- El mensaje lleva el RU: así se detecta si alguien saca algo que está a nombre de otro.
- Las tres partes (REST, GraphQL, TCP) usan la **misma base MySQL**.
- SOAP en Java: `@WebService` + `@WebMethod` y `Endpoint.publish(url, servicio)`; el WSDL se genera solo en `?wsdl`.
