# 28 · Venta de tours: RMI + TCP + UDP con SOAP, REST, GraphQL y web

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

Examen del primer parcial del Inge **completo con todo el final**: el **turista** compra en línea con un **cliente RMI**; la **Operadora** (servidor RMI) valida el pasaporte con **Migración por TCP**, registra el voucher en la **Central** (REST Laravel + JWT) y cobra con el **Banco** (RMI), que consulta al **antifraude por UDP**; si el banco rechaza, la Operadora **anula** el voucher por REST. En la **ventanilla** (Forms) se verifica el pasaporte en **Migración por SOAP** y se vende por REST. El **guía** consulta el voucher por **GraphQL** (Node) y registra el abordaje por **socket TCP** (Java). El turista consulta en la **web** (GraphQL).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Migracion` | Servicio SOAP de Migración (C# ASMX) | Visual Studio → `Migracion.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `vouchers` en Laravel + JWT | VS Code → `php artisan serve` | 8000 |
| `CentralGraphql` | GraphQL en Node (misma base) | VS Code → `npm run dev` | 4000 |
| `tours` | Proyecto Maven RMI: Operadora, Banco, Migracion (TCP) y Antifraude (UDP) | NetBeans → *Run File* en cada servidor | 1100 · 1099 · 5002 · 6789 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `GuiaTour` | Guía: consulta el voucher por GraphQL y registra el abordaje por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Ventanilla` | Ventanilla: login, verifica el pasaporte en Migración (SOAP), vende y anula vouchers | Visual Studio → `Ventanilla.sln` → `F5` | — |
| `Web` | Página del turista (consulta por pasaporte con GraphQL) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_tours`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_tours`**.
2. Descomprimir `28-rmi-tours.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\28-rmi-tours` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\28-rmi-tours` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralGraphql` → `npm run dev`
4. Visual Studio: abrir `Migracion\Migracion.sln` → `Ctrl + F5` → `http://localhost:51305/Migracion.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `GuiaTour` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Ventanilla\Ventanilla.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **ventanilla@boliviatours.bo** / **123456** (Ventanilla Bolivia Tours).

Reglas: total = precio del tour × personas (T01 180, T02 120, T03 60 USD); si la nacionalidad es BOLIVIA, 50% de descuento. Lo calcula la Central (en las dos ventas).

Migración (`verificarPasaporte`): `123` Juan Perez Mamani, `456` Pedro Castillo Ramos, `789` Lucia Fernandez Rios (**no habilitado**), `111` Diego Rojas Silva, `222` Ana Gomez Torres.

Registros iniciales (seeder):

| codigo | pasaporte | turista | tour | personas | total | estado |
|---|---|---|---|---|---|---|
| VOU-000001 | 123 | Juan Perez Mamani | T01 | 2 | 180 | pagado |
| VOU-000002 | 456 | Pedro Castillo Ramos | T02 | 1 | 120 | realizado |
| VOU-000003 | 123 | Juan Perez Mamani | T03 | 1 | 30 | anulado |
| VOU-000004 | 222 | Ana Gomez Torres | T02 | 3 | 360 | pagado |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| Cliente RMI: 123, T01, 2 | ClienteTurista | APROBADO, total 180 USD (50% boliviano), voucher en la Central |
| Cliente RMI: 456, T01, 8 | ClienteTurista | Riesgo alto: el voucher se registra y se anula |
| Cliente RMI: 789 | ClienteTurista | Migración: Pasaporte vencido |
| Ventanilla: pasaporte 789 | Ventanilla (SOAP) | Pasaporte vencido o no registrado |
| Ventanilla: 222, T01, 2, ARGENTINA | Ventanilla (REST) | 201, total 360 |
| VOU-000001 en el bus del T02 | GuiaTour | El voucher es de otro tour |
| VOU-000001 correcto | GuiaTour | Abordaje registrado |
| Pasaporte 123 | Web (GraphQL) | Sus vouchers |

## Compra en línea por RMI (proyecto `tours`)

Con la **Central REST ya levantada** (paso 3), en NetBeans: *File → Open Project* → `C:\examen\28-rmi-tours\tours` → *Build*. En *Source Packages → com.sis258.tours*, clic derecho → **Run File** (`Shift + F6`) en este orden:

1. `ServidorAntifraude` (UDP 6789)
2. `ServidorMigracion` (TCP 5002)
3. `ServidorBanco` (RMI 1099)
4. `ServidorOperadora` (RMI 1100)
5. `ClienteTurista` → escribir los datos en la pestaña *Output*.

Flujo de `comprarTour`: valida código y cantidad → Migracion por **TCP** → `POST /login` y `POST /vouchers` en la Central (**REST + JWT**, la Central da el código y el total) → `Banco.debitar` por **RMI** (el Banco consulta al antifraude por **UDP**) → si el pago se rechaza, `DELETE /vouchers/{codigo}` (**anula**).

Migracion (TCP): `123` → `valido:Juan Perez Mamani:BOLIVIA`, `456` → `valido:Pedro Castillo Ramos:PERU`, `789` → `invalido:Pasaporte vencido`, `111` → `valido:Diego Rojas Silva:CHILE`.

| Pasaporte | Codigo del tour | Personas | Resultado |
|---|---|---|---|
| `123` | `T01` | 2 | APROBADO: voucher VOU-xxxxxx · Total: 180.0 USD |
| `456` | `T01` | 2 | APROBADO · Total: 360.0 USD |
| `456` | `T01` | 8 | RECHAZADO: Pago rechazado por riesgo alto (queda **anulado** en la Central) |
| `789` | `T02` | 1 | RECHAZADO: Migracion: Pasaporte vencido |
| `999` | `T02` | 1 | RECHAZADO: Migracion: Pasaporte no registrado |
| `123` | `T09` | 1 | RECHAZADO: No existe el tour T09 |
| `111` | `T03` | 1 | RECHAZADO: Pago rechazado por riesgo alto (queda **anulado** en la Central) |

Protocolos: **RMI** `localhost:1100` `"Operadora"`: `Voucher comprarTour(String pasaporte, String codigoTour, int personas)` · **RMI** `localhost:1099` `"Banco"`: `Pago debitar(String pasaporte, double monto)` · **TCP** `5002`: `pasaporte:<pasaporte>` → `valido:...` / `invalido:motivo` · **UDP** `6789`: `<pasaporte>-<monto>` → `alto` / `bajo`.

## Contratos

**SOAP** `http://localhost:51305/Migracion.asmx`: `bool verificarPasaporte(string pasaporte)` y `string obtenerNombre(string pasaporte)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /vouchers?pasaporte=` | no | 200 lista |
| `GET /vouchers/{codigo}` | no | 200 · 404 |
| `POST /vouchers` | sí | 201 · 409 · 422 · 401 |
| `DELETE /vouchers/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ voucher(codigo: "VOU-000001") { codigo pasaporte tour personas total estado } }
{ vouchers(pasaporte: "123") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `ABORDAR|codigo|pasaporte|tour` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **pagado** a **realizado**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srMigracion`), igual que en el repo del Inge (`srOperaciones`): `srMigracion.MigracionSoapClient cliente = new srMigracion.MigracionSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srMigracion → Actualizar referencia de servicio*.
- El total lo calcula la Central (precio × personas y 50% si es BOLIVIA), venga la venta del Forms o de la Operadora RMI.
- La Operadora es servidor RMI para el turista y a la vez cliente TCP de Migración, cliente RMI del Banco y cliente REST de la Central.
- Primero registra el voucher (la Central da el código y el total) y después cobra; si el banco rechaza, lo **anula** con `DELETE` (compensación).
- Migración tiene dos caras: SOAP para la ventanilla (C#) y TCP para la Operadora (Java), con los mismos pasaportes.
- RMI: la interfaz extiende `Remote` y sus métodos lanzan `RemoteException`; la clase extiende `UnicastRemoteObject`; `Voucher` y `Pago` son `Serializable`; cada servidor hace `createRegistry` + `rebind` y el cliente `getRegistry` + `lookup`.
- TCP (con conexión, confiable) para validar; UDP (sin conexión, rápido) para el antifraude, con `setSoTimeout` por si no responde.
