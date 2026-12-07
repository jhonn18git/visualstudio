# 23 · Préstamo de equipos del laboratorio de electrónica

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

Misma lógica que la **práctica de bibliotecas** del Inge: el **encargado** (Forms) verifica al estudiante en el Kardex Académico (SOAP), busca en el catálogo por **GraphQL** y registra / devuelve por **REST** con JWT. El **control de salida** (Java) pregunta a la Central por **socket TCP** si el unidad puede salir. El **estudiante** ve lo suyo en la web (GraphQL) con los vencidos en rojo.

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `KardexAcademico` | SOAP en **C# (ASMX)**: `verificarMatricula` y `nombreEstudiante` | Visual Studio → `KardexAcademico.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | Laravel: `/api/login` y `/api/prestamo` con JWT (dueño de las tablas) | `php artisan migrate:fresh --seed` → `php artisan serve` | 8000 |
| `CentralGraphql` | Node: `equipos(texto)` y `prestamos(ru)` | `npm run dev` | 4000 |
| `ServidorSalida` | Java: servidor TCP de la Central (lee la base con JDBC y guarda cada salida) | NetBeans → `F6` | 5000 |
| `PuertaLaboratorio` | Java: el lector del control de salida (cliente TCP) | NetBeans → `F6` (escribe en *Output*) | — |
| `Encargado` | Forms del encargado | Visual Studio → `Encargado.sln` → `F5` | — |
| `Web` | Página del estudiante (GraphQL) | Doble clic en `index.html` | — |

Base de datos: **`bd_laboratorio`** (crearla vacía en phpMyAdmin).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** → phpMyAdmin → *Nueva* → **`bd_laboratorio`**.
2. Descomprimir `23-equipos-laboratorio.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*.
3. VS Code → *File → Open Folder* → `C:\examen\23-equipos-laboratorio` → *Terminal → New Terminal*:
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal (**+**): `cd CentralGraphql` → `npm run dev`
4. Visual Studio: `KardexAcademico\KardexAcademico.sln` → `Ctrl + F5` → `http://localhost:51305/Kardex.asmx`
5. NetBeans: *Open Project* → `ServidorSalida` → `F6` (dice `esperando en el puerto 5000`).
6. NetBeans: *Open Project* → `PuertaLaboratorio` → `F6` → en *Output* escribe el código y el RU.
7. Visual Studio (otra ventana): `Encargado\Encargado.sln` → `F5`.
8. Navegador: `Web\index.html`.

## Datos de prueba

Usuario: **encargado@laboratorio.edu.bo** / **123456**.

Kardex Académico: `1001` ANA FLORES ROJAS, `1002` PEDRO ROJAS PAZ, `1003` LUIS VARGAS CRUZ (**no habilitado**), `1004` CARLA MENDOZA SOTO, `1005` JORGE QUISPE MAMANI.

Catálogo (5 equipos, 2 unidades de cada uno):

| Equipo | Marca | Códigos |
|---|---|---|
| Laptop | HP | `LAB-001`, `LAB-002` |
| Proyector | Epson | `LAB-003`, `LAB-004` |
| Kit Arduino Uno | Arduino | `LAB-005`, `LAB-006` |
| Multimetro | Truper | `LAB-007`, `LAB-008` |
| Cautin | Truper | `LAB-009`, `LAB-010` |

`LAB-010` ya está ocupado: es el prestamo **PE-0001** de `1005` (JORGE QUISPE MAMANI), **vencido** hace 3 días.

Reglas: 1 día de plazo, máximo **2** prestamos activos por estudiante, no se registra si tiene uno vencido.

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| RU `1001` → Verificar | Encargado | ANA FLORES ROJAS - MATRICULADO |
| RU `1003` → Verificar | Encargado | NO MATRICULADO o no existe, no deja registrar |
| Buscar `Truper` | Encargado (GraphQL) | Lista de unidades disponibles |
| Registrar `LAB-001` para `1001` | Encargado | 201 `PE-0002`, límite = hoy + 1 |
| Otro estudiante con `LAB-001` | Encargado | 409 no está disponible |
| Código `NO-999` | REST | 404 |
| Registrar a `1005` | Encargado | 409 tiene `PE-0001` vencido |
| Pasar el límite de 2 | Encargado | 409 llegó al límite |
| Control: `LAB-001` + `1001` | PuertaLaboratorio | SALIDA PERMITIDA - ANA FLORES ROJAS |
| Control: `LAB-001` + `1002` | PuertaLaboratorio | ALARMA: a nombre de otro estudiante |
| Control: `LAB-002` + `1001` | PuertaLaboratorio | ALARMA: no tiene prestamo activo |
| Control: `ZZ-1` | PuertaLaboratorio | ALARMA: no está registrado |
| Devolver `PE-0002` (2 veces) | Encargado | 200 devuelto · 409 |
| RU `1005` | Web | `PE-0001` en rojo (VENCIDO) |

En phpMyAdmin, la tabla `salidas` guarda cada paso por el control con fecha y hora.

## Contratos

**SOAP C#** `http://localhost:51305/Kardex.asmx`: `bool verificarMatricula(string ru)`, `string nombreEstudiante(string ru)`.

**REST** `http://localhost:8000/api` (todo con token salvo login; errores `{ "mensaje": ... }`):

| Método y ruta | Respuestas |
|---|---|
| `POST /login` `{email, password}` | 200 `{token, nombre}` · 401 |
| `GET /prestamo?ru=&estado=` | 200 lista |
| `GET /prestamo/{codigo}` | 200 · 404 |
| `POST /prestamo` `{ru, nombre, codigo_unidad}` | 201 · 404 · 409 · 422 |
| `PUT /prestamo/{codigo}` (devolver) | 200 · 404 · 409 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ equipos(texto: "Truper") { nombre marca disponibles unidades { codigo } } }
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
