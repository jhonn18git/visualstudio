# 30 · Entradas a concierto: RMI + TCP + UDP con SOAP, REST, GraphQL y web

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **comprador** compra en línea con un **cliente RMI**; la **Ticketera** (servidor RMI) valida el CI con el **SEGIP por TCP** (y que sea mayor de edad), registra la venta en la **Central** (REST Laravel + JWT) y cobra con el **Banco** (RMI), que consulta al **antifraude por UDP**; si el banco rechaza, anula la venta por REST. En la **taquilla** (Forms) se verifica el CI en el **SEGIP por SOAP** y se vende por REST. La **puerta** consulta la entrada por **GraphQL** (Node) y registra el ingreso por **socket TCP** (Java). El comprador consulta en la **web** (GraphQL).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `entradas` en Laravel + JWT | VS Code → `php artisan serve` | 8000 |
| `CentralGraphql` | GraphQL en Node (misma base) | VS Code → `npm run dev` | 4000 |
| `ticketera` | Proyecto Maven RMI: Ticketera, Banco, SEGIP (TCP) y Antifraude (UDP) | NetBeans → *Run File* en cada servidor | 1100 · 1099 · 5002 · 6789 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `PuertaIngreso` | Puerta: consulta la entrada por GraphQL y registra el ingreso por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Taquilla` | Taquilla: login, verifica el CI en el SEGIP (SOAP), vende y anula entradas | Visual Studio → `Taquilla.sln` → `F5` | — |
| `Web` | Página del comprador (consulta por CI con GraphQL) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_concierto`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_concierto`**.
2. Descomprimir `30-rmi-entradas.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\30-rmi-entradas` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\30-rmi-entradas` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralGraphql` → `npm run dev`
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `PuertaIngreso` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Taquilla\Taquilla.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **taquilla@kjarkas.bo** / **123456** (Taquilla Concierto Kjarkas).

Reglas: total = precio del sector × cantidad (GENERAL 100, PREFERENCIA 200, VIP 350 Bs); solo mayores de 18 (409). Lo calcula y controla la Central.

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores (**no habilitado**), `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | comprador | sector | cantidad | total | estado |
|---|---|---|---|---|---|---|
| ENT-000001 | 1234567 | Juan Perez Mamani | GENERAL | 2 | 200 | vendida |
| ENT-000002 | 7654321 | Maria Lopez Quispe | VIP | 1 | 350 | usada |
| ENT-000003 | 1234567 | Juan Perez Mamani | PREFERENCIA | 1 | 200 | anulada |
| ENT-000004 | 4433221 | Ana Vargas Soto | GENERAL | 1 | 100 | vendida |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| Cliente RMI: 1234567, GENERAL, 2 | ClienteComprador | APROBADO, total 200 Bs, entrada en la Central |
| Cliente RMI: 8888888 (16 años) | ClienteComprador | Solo para mayores de edad |
| Cliente RMI: 1234567, VIP, 4 | ClienteComprador | Riesgo alto: la entrada se registra y se anula |
| Taquilla: 8888888, edad 16 | Taquilla (REST) | 409 solo mayores de edad |
| Taquilla: 4433221, VIP, 2, edad 24 | Taquilla (REST) | 201, total 700 |
| ENT-000001 en la puerta VIP | PuertaIngreso | La entrada es de otro sector |
| ENT-000001 correcto | PuertaIngreso | Ingreso registrado |
| CI 1234567 | Web (GraphQL) | Sus entradas |

## Compra en línea por RMI (proyecto `ticketera`)

Con la **Central REST ya levantada** (paso 3), en NetBeans: *File → Open Project* → `C:\examen\30-rmi-entradas\ticketera` → *Build*. En *Source Packages → com.sis258.ticketera*, clic derecho → **Run File** (`Shift + F6`) en este orden:

1. `ServidorAntifraude` (UDP 6789)
2. `ServidorSegip` (TCP 5002)
3. `ServidorBanco` (RMI 1099)
4. `ServidorTicketera` (RMI 1100)
5. `ClienteComprador` → escribir los datos en la pestaña *Output*.

Flujo de `comprarEntradas`: valida código y cantidad → SEGIP por **TCP** → `POST /login` y `POST /entradas` en la Central (**REST + JWT**, la Central da el código y el total) → `Banco.debitar` por **RMI** (el Banco consulta al antifraude por **UDP**) → si el pago se rechaza, `DELETE /entradas/{codigo}` (**anula**).

SEGIP (TCP): `1234567` → `valido:Juan Perez Mamani:35`, `7654321` → `valido:Maria Lopez Quispe:67`, `5555555` → `invalido:CI con observaciones`, `8888888` → `valido:Luis Choque Condori:16`.

| CI | Sector | Cantidad | Resultado |
|---|---|---|---|
| `1234567` | `GENERAL` | 2 | APROBADO: entradas ENT-xxxxxx · Total: 200.0 Bs |
| `7654321` | `VIP` | 2 | APROBADO · Total: 700.0 Bs |
| `1234567` | `VIP` | 4 | RECHAZADO: Pago rechazado por riesgo alto (queda **anulado** en la Central) |
| `8888888` | `GENERAL` | 1 | RECHAZADO: El concierto es solo para mayores |
| `5555555` | `GENERAL` | 1 | RECHAZADO: SEGIP: CI con observaciones |
| `1234567` | `PALCO` | 1 | RECHAZADO: No existe el sector PALCO |

Protocolos: **RMI** `localhost:1100` `"Ticketera"`: `Entrada comprarEntradas(String ci, String sector, int cantidad)` · **RMI** `localhost:1099` `"Banco"`: `Pago debitar(String ci, double monto)` · **TCP** `5002`: `ci:<ci>` → `valido:...` / `invalido:motivo` · **UDP** `6789`: `<ci>-<monto>` → `alto` / `bajo`.

## Contratos

**SOAP** `http://localhost:51305/Segip.asmx`: `bool verificarCI(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /entradas?ci=` | no | 200 lista |
| `GET /entradas/{codigo}` | no | 200 · 404 |
| `POST /entradas` | sí | 201 · 409 · 422 · 401 |
| `DELETE /entradas/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ entrada(codigo: "ENT-000001") { codigo ci sector cantidad total estado } }
{ entradas(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `INGRESAR|codigo|ci|sector` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **vendida** a **usada**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- El total lo calcula la Central (precio × cantidad) y también controla que sea mayor de edad (409), venga de la Taquilla o de la Ticketera RMI.
- La Ticketera es servidor RMI para el comprador y a la vez cliente TCP del SEGIP, cliente RMI del Banco y cliente REST de la Central.
- Primero registra la venta y después cobra; si el banco rechaza, la **anula** con `DELETE` (compensación).
- El SEGIP tiene dos caras: SOAP para la taquilla (C#) y TCP para la Ticketera (Java).
- RMI: la interfaz extiende `Remote` y sus métodos lanzan `RemoteException`; la clase extiende `UnicastRemoteObject`; `Entrada` y `Pago` son `Serializable`; cada servidor hace `createRegistry` + `rebind` y el cliente `getRegistry` + `lookup`.
- TCP (con conexión, confiable) para validar; UDP (sin conexión, rápido) para el antifraude, con `setSoTimeout` por si no responde.
