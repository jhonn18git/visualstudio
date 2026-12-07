# 25 · Préstamo de implementos deportivos del coliseo (todo en Node)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

Misma lógica que la **práctica de bibliotecas** del Inge: el **encargado** (Forms) verifica al estudiante en el Kardex Académico (SOAP), busca en el catálogo por **GraphQL** y registra / devuelve por **REST** con JWT. El **control de salida** (Java) pregunta a la Central por **socket TCP** si el unidad puede salir. El **estudiante** ve lo suyo en la web (GraphQL) con los vencidos en rojo.

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `KardexAcademico` | SOAP en **C# (ASMX)**: `verificarMatricula` y `nombreEstudiante` | Visual Studio → `KardexAcademico.sln` → `Ctrl + F5` | 51305 |
| `Central` | Node: REST `/api/prestamo` con JWT + GraphQL `/graphql` en el mismo servidor (crea las tablas y los datos) | `npm run dev` | 3000 |
| `ServidorSalida` | Java: servidor TCP de la Central (lee la base con JDBC y guarda cada salida) | NetBeans → `F6` | 5000 |
| `PuertaColiseo` | Java: el lector del control de salida (cliente TCP) | NetBeans → `F6` (escribe en *Output*) | — |
| `Coliseo` | Forms del encargado | Visual Studio → `Coliseo.sln` → `F5` | — |
| `Web` | Página del estudiante (GraphQL) | Doble clic en `index.html` | — |

Base de datos: **`bd_deportes`** (crearla vacía en phpMyAdmin).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** → phpMyAdmin → *Nueva* → **`bd_deportes`**.
2. Descomprimir `25-implementos-deportivos.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*.
3. VS Code → *File → Open Folder* → `C:\examen\25-implementos-deportivos` → *Terminal → New Terminal*:
   - `cd Central` → `npm run dev` (la primera vez crea las tablas y carga los datos)
4. Visual Studio: `KardexAcademico\KardexAcademico.sln` → `Ctrl + F5` → `http://localhost:51305/Kardex.asmx`
5. NetBeans: *Open Project* → `ServidorSalida` → `F6` (dice `esperando en el puerto 5000`).
6. NetBeans: *Open Project* → `PuertaColiseo` → `F6` → en *Output* escribe el código y el RU.
7. Visual Studio (otra ventana): `Coliseo\Coliseo.sln` → `F5`.
8. Navegador: `Web\index.html`.

## Datos de prueba

Usuario: **coliseo** / **123456**.

Kardex Académico: `1001` ANA FLORES ROJAS, `1002` PEDRO ROJAS PAZ, `1003` LUIS VARGAS CRUZ (**no habilitado**), `1004` CARLA MENDOZA SOTO, `1005` JORGE QUISPE MAMANI.

Catálogo (5 implementos, 2 unidades de cada uno):

| Implemento | Deporte | Códigos |
|---|---|---|
| Balon de futbol | Futbol | `DEP-001`, `DEP-002` |
| Balon de basquet | Basquet | `DEP-003`, `DEP-004` |
| Balon de voley | Voley | `DEP-005`, `DEP-006` |
| Raqueta de ping pong | Ping pong | `DEP-007`, `DEP-008` |
| Juego de ajedrez | Ajedrez | `DEP-009`, `DEP-010` |

`DEP-010` ya está ocupado: es el prestamo **PD-0001** de `1005` (JORGE QUISPE MAMANI), **vencido** hace 3 días.

Reglas: 1 día de plazo, máximo **2** prestamos activos por estudiante, no se registra si tiene uno vencido.

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| RU `1001` → Verificar | Coliseo | ANA FLORES ROJAS - MATRICULADO |
| RU `1003` → Verificar | Coliseo | NO MATRICULADO o no existe, no deja registrar |
| Buscar `Balon` | Coliseo (GraphQL) | Lista de unidades disponibles |
| Registrar `DEP-001` para `1001` | Coliseo | 201 `PD-0002`, límite = hoy + 1 |
| Otro estudiante con `DEP-001` | Coliseo | 409 no está disponible |
| Código `NO-999` | REST | 404 |
| Registrar a `1005` | Coliseo | 409 tiene `PD-0001` vencido |
| Pasar el límite de 2 | Coliseo | 409 llegó al límite |
| Control: `DEP-001` + `1001` | PuertaColiseo | SALIDA PERMITIDA - ANA FLORES ROJAS |
| Control: `DEP-001` + `1002` | PuertaColiseo | ALARMA: a nombre de otro estudiante |
| Control: `DEP-002` + `1001` | PuertaColiseo | ALARMA: no tiene prestamo activo |
| Control: `ZZ-1` | PuertaColiseo | ALARMA: no está registrado |
| Devolver `PD-0002` (2 veces) | Coliseo | 200 devuelto · 409 |
| RU `1005` | Web | `PD-0001` en rojo (VENCIDO) |

En phpMyAdmin, la tabla `salidas` guarda cada paso por el control con fecha y hora.

## Contratos

**SOAP C#** `http://localhost:51305/Kardex.asmx`: `bool verificarMatricula(string ru)`, `string nombreEstudiante(string ru)`.

**REST** `http://localhost:3000/api` (todo con token salvo login; errores `{ "mensaje": ... }`):

| Método y ruta | Respuestas |
|---|---|
| `POST /login` `{usuario, password}` | 200 `{token, nombre}` · 401 |
| `GET /prestamo?ru=&estado=` | 200 lista |
| `GET /prestamo/{codigo}` | 200 · 404 |
| `POST /prestamo` `{ru, nombre, codigo_unidad}` | 201 · 404 · 409 · 422 |
| `PUT /prestamo/{codigo}` (devolver) | 200 · 404 · 409 |

**GraphQL** `http://localhost:3000/graphql`:

```graphql
{ implementos(texto: "Balon") { nombre deporte disponibles unidades { codigo } } }
{ prestamos(ru: "1005") { codigo nombre codigo_unidad fecha_limite vencido } }
```

**Socket TCP** `localhost:5000`: `SALIDA|codigo|ru` → `PERMITIDO|nombre|fecha_limite` · `ALERTA|motivo` · `ERROR|motivo`.

## Para defender

- El Forms habla **directo** con el Kardex Académico por SOAP: es un sistema externo; la Central no lo toca.
- Lo consume con una **referencia de servicio** (`srKardex`), igual que en el repo del Inge (`srOperaciones`): `srKardex.KardexSoapClient cliente = new srKardex.KardexSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srKardex → Actualizar referencia de servicio*.
- GraphQL para buscar: el cliente pide solo los campos que muestra; `disponibles` y `vencido` son campos calculados en el resolver.
- El prestamo es un recurso REST: `POST` lo crea (estado `prestado`), `PUT` lo devuelve (`devuelto`). Nunca se borra.
- El control de salida usa **socket TCP** porque necesita respuesta inmediata; el servidor es multihilo (un `Thread` por conexión) y usa `PreparedStatement`.
- El mensaje lleva el RU: así se detecta si alguien saca algo que está a nombre de otro.
- Las tres partes (REST, GraphQL, TCP) usan la **misma base MySQL**.
