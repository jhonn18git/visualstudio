# 26 · Alquiler de autos (rent a car) con control en la tranca

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

Misma lógica que la **práctica de bibliotecas** del Inge: el **agente** (Forms) verifica al cliente en Tránsito (SOAP), busca en el catálogo por **GraphQL** y registra / devuelve por **REST** con JWT. El **control de salida** (Java) pregunta a la Central por **socket TCP** si el vehiculo puede salir. El **cliente** ve lo suyo en la web (GraphQL) con los vencidos en rojo.

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Transito` | SOAP en **C# (ASMX)**: `verificarLicencia` y `nombreConductor` | Visual Studio → `Transito.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | Laravel: `/api/login` y `/api/alquiler` con JWT (dueño de las tablas) | `php artisan migrate:fresh --seed` → `php artisan serve` | 8000 |
| `CentralGraphql` | Node: `modelos(texto)` y `alquileres(ci)` | `npm run dev` | 4000 |
| `ServidorSalida` | Java: servidor TCP de la Central (lee la base con JDBC y guarda cada salida) | NetBeans → `F6` | 5000 |
| `TrancaSalida` | Java: el lector del control de salida (cliente TCP) | NetBeans → `F6` (escribe en *Output*) | — |
| `RentaCar` | Forms del agente | Visual Studio → `RentaCar.sln` → `F5` | — |
| `Web` | Página del cliente (GraphQL) | Doble clic en `index.html` | — |

Base de datos: **`bd_rentacar`** (crearla vacía en phpMyAdmin).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** → phpMyAdmin → *Nueva* → **`bd_rentacar`**.
2. Descomprimir `26-alquiler-autos.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*.
3. VS Code → *File → Open Folder* → `C:\examen\26-alquiler-autos` → *Terminal → New Terminal*:
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal (**+**): `cd CentralGraphql` → `npm run dev`
4. Visual Studio: `Transito\Transito.sln` → `Ctrl + F5` → `http://localhost:51305/Transito.asmx`
5. NetBeans: *Open Project* → `ServidorSalida` → `F6` (dice `esperando en el puerto 5000`).
6. NetBeans: *Open Project* → `TrancaSalida` → `F6` → en *Output* escribe el código y el CI.
7. Visual Studio (otra ventana): `RentaCar\RentaCar.sln` → `F5`.
8. Navegador: `Web\index.html`.

## Datos de prueba

Usuario: **agente@rentacar.bo** / **123456**.

Tránsito: `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores (**no habilitado**), `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Catálogo (5 modelos, 2 vehiculos de cada uno):

| Modelo | Marca | Códigos |
|---|---|---|
| Corolla | Toyota | `2145-KLM`, `2146-KLM` |
| Hilux | Toyota | `3310-PRT`, `3311-PRT` |
| Swift | Suzuki | `4520-BDF`, `4521-BDF` |
| Frontier | Nissan | `5602-GHJ`, `5603-GHJ` |
| Rio | Kia | `6718-NST`, `6719-NST` |

`6719-NST` ya está ocupado: es el alquiler **R-0001** de `8888888` (Luis Choque Condori), **vencido** hace 3 días.

Reglas: 3 días de plazo, máximo **1** alquiler activo por cliente, no se registra si tiene uno vencido.

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| CI `1234567` → Verificar | RentaCar | Juan Perez Mamani - LICENCIA VIGENTE |
| CI `5555555` → Verificar | RentaCar | SIN LICENCIA VIGENTE, no deja registrar |
| Buscar `Toyota` | RentaCar (GraphQL) | Lista de vehiculos disponibles |
| Registrar `2145-KLM` para `1234567` | RentaCar | 201 `R-0002`, límite = hoy + 3 |
| Otro cliente con `2145-KLM` | RentaCar | 409 no está disponible |
| Código `NO-999` | REST | 404 |
| Registrar a `8888888` | RentaCar | 409 tiene `R-0001` vencido |
| Pasar el límite de 1 | RentaCar | 409 llegó al límite |
| Control: `2145-KLM` + `1234567` | TrancaSalida | SALIDA PERMITIDA - Juan Perez Mamani |
| Control: `2145-KLM` + `7654321` | TrancaSalida | ALARMA: a nombre de otro cliente |
| Control: `2146-KLM` + `1234567` | TrancaSalida | ALARMA: no tiene alquiler activo |
| Control: `ZZ-1` | TrancaSalida | ALARMA: no está registrado |
| Devolver `R-0002` (2 veces) | RentaCar | 200 devuelto · 409 |
| CI `8888888` | Web | `R-0001` en rojo (VENCIDO) |

En phpMyAdmin, la tabla `salidas` guarda cada paso por el control con fecha y hora.

## Contratos

**SOAP C#** `http://localhost:51305/Transito.asmx`: `bool verificarLicencia(string ci)`, `string nombreConductor(string ci)`.

**REST** `http://localhost:8000/api` (todo con token salvo login; errores `{ "mensaje": ... }`):

| Método y ruta | Respuestas |
|---|---|
| `POST /login` `{email, password}` | 200 `{token, nombre}` · 401 |
| `GET /alquiler?ci=&estado=` | 200 lista |
| `GET /alquiler/{codigo}` | 200 · 404 |
| `POST /alquiler` `{ci, nombre, placa}` | 201 · 404 · 409 · 422 |
| `PUT /alquiler/{codigo}` (devolver) | 200 · 404 · 409 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ modelos(texto: "Toyota") { nombre marca disponibles vehiculos { codigo } } }
{ alquileres(ci: "8888888") { codigo nombre placa fecha_limite vencido } }
```

**Socket TCP** `localhost:5000`: `SALIDA|codigo|ci` → `PERMITIDO|nombre|fecha_limite` · `ALERTA|motivo` · `ERROR|motivo`.

## Para defender

- El Forms habla **directo** con Tránsito por SOAP: es un sistema externo; la Central no lo toca.
- Lo consume con una **referencia de servicio** (`srTransito`), igual que en el repo del Inge (`srOperaciones`): `srTransito.TransitoSoapClient cliente = new srTransito.TransitoSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srTransito → Actualizar referencia de servicio*.
- GraphQL para buscar: el cliente pide solo los campos que muestra; `disponibles` y `vencido` son campos calculados en el resolver.
- El alquiler es un recurso REST: `POST` lo crea (estado `alquilado`), `PUT` lo devuelve (`devuelto`). Nunca se borra.
- El control de salida usa **socket TCP** porque necesita respuesta inmediata; el servidor es multihilo (un `Thread` por conexión) y usa `PreparedStatement`.
- El mensaje lleva el CI: así se detecta si alguien saca algo que está a nombre de otro.
- Las tres partes (REST, GraphQL, TCP) usan la **misma base MySQL**.
