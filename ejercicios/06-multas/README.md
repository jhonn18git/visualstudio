# 06 · Gestión de multas de tránsito (examen del semestre anterior)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

Examen tal cual. El **policía** (Forms) verifica el CI en el **SEGIP** (SOAP) y registra la boleta en la **Central** (REST Laravel). La **entidad recaudadora** valida la boleta por **GraphQL** (Node) y registra el pago por **socket TCP** (Java). El **conductor** consulta en la **web** (REST).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `multas` en Laravel | VS Code → `php artisan serve` | 8000 |
| `CentralGraphql` | GraphQL en Node (misma base) | VS Code → `npm run dev` | 4000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `Recaudadora` | Entidad recaudadora: valida la boleta por GraphQL y registra el pago por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Policia` | Policía: verifica el CI en el SEGIP, registra y anula boletas | Visual Studio → `Policia.sln` → `F5` | — |
| `Web` | Página del conductor (consulta por CI con REST) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_multas`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_multas`**.
2. Descomprimir `06-multas.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\06-multas` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\06-multas` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralGraphql` → `npm run dev`
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `Recaudadora` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Policia\Policia.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores, `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | conductor | fecha | tipo_infraccion | lugar | monto | estado |
|---|---|---|---|---|---|---|---|
| MUL-000001 | 1234567 | Juan Perez Mamani | hoy -3 | Exceso de velocidad | Av. Las Americas | 300 | pendiente |
| MUL-000002 | 7654321 | Maria Lopez Quispe | hoy -10 | Semaforo en rojo | Calle Junin | 200 | pagada |
| MUL-000003 | 1234567 | Juan Perez Mamani | hoy -20 | Estacionamiento prohibido | Plaza 25 de Mayo | 100 | anulada |
| MUL-000004 | 5555555 | Carlos Rojas Flores | hoy -1 | Sin licencia | Av. del Maestro | 500 | pendiente |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| CI 9999999 | Policía → Verificar | No registrado, no deja registrar |
| Boleta nueva para 4433221 | Policía | 201, código MUL-xxxxxx |
| Monto 0 | Policía | 422 |
| MUL-999999 | Recaudadora | La boleta no existe |
| MUL-000001 con CI 7654321 | Recaudadora | No fue emitida para ese conductor |
| MUL-000003 | Recaudadora | Está anulada |
| MUL-000001 con 1234567 | Recaudadora | Pago registrado; notificación en ServidorSocket |
| MUL-000001 otra vez | Recaudadora | Ya fue pagada |
| CI 1234567 | Web | Boletas y su estado |

## Contratos

**SOAP** `http://localhost:51305/Segip.asmx`: `bool verificarCI(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `GET /multas?ci=` | no | 200 lista |
| `GET /multas/{codigo}` | no | 200 · 404 |
| `POST /multas` | no | 201 · 409 · 422 · 401 |
| `DELETE /multas/{codigo}` (anula) | no | 200 · 409 · 404 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ multa(codigo: "MUL-000001") { codigo ci fecha tipo_infraccion lugar monto estado } }
{ multas(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `PAGAR|codigo|ci` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **pendiente** a **pagada**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- Es el examen del semestre anterior: SOAP SEGIP, REST multas, GraphQL para la recaudadora, socket para el pago.
- Aquí no hay JWT porque el enunciado no lo pide (comparar con el ejercicio 07, que sí lo tiene).
- El estado cambia solo por el socket (pendiente → pagada); el REST solo registra, consulta y anula.
