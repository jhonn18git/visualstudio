# 29 · Pasajes aéreos: RMI + TCP + UDP con SOAP, REST, GraphQL y web

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **pasajero** compra en línea con un **cliente RMI**; la **Aerolínea** (servidor RMI) valida el CI con el **SEGIP por TCP**, registra el pasaje en la **Central** (REST Laravel + JWT) y cobra con el **Banco** (RMI), que consulta al **antifraude por UDP**; si el banco rechaza, anula el pasaje por REST. En el **counter** (Forms) se verifica el CI en el **SEGIP por SOAP** y se vende por REST. La **puerta de embarque** consulta el pasaje por **GraphQL** (Node) y registra el embarque por **socket TCP** (Java). El pasajero consulta en la **web** (GraphQL).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `pasajes` en Laravel + JWT | VS Code → `php artisan serve` | 8000 |
| `CentralGraphql` | GraphQL en Node (misma base) | VS Code → `npm run dev` | 4000 |
| `aerolinea` | Proyecto Maven RMI: Aerolinea, Banco, SEGIP (TCP) y Antifraude (UDP) | NetBeans → *Run File* en cada servidor | 1100 · 1099 · 5002 · 6789 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `PuertaEmbarque` | Puerta de embarque: consulta el pasaje por GraphQL y registra el embarque por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Counter` | Counter: login, verifica el CI en el SEGIP (SOAP), vende y anula pasajes | Visual Studio → `Counter.sln` → `F5` | — |
| `Web` | Página del pasajero (consulta por CI con GraphQL) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_aerolinea`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_aerolinea`**.
2. Descomprimir `29-rmi-pasajes-aereos.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\29-rmi-pasajes-aereos` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\29-rmi-pasajes-aereos` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralGraphql` → `npm run dev`
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `PuertaEmbarque` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Counter\Counter.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **counter@boa.bo** / **123456** (Counter BoA Sucre).

Reglas: total = precio del vuelo × asientos (OB101 450, OB202 520, OB303 380 Bs); 60 años o más, 20% de descuento (tercera edad). Lo calcula la Central.

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores (**no habilitado**), `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | pasajero | vuelo | asientos | total | estado |
|---|---|---|---|---|---|---|
| PAS-000001 | 1234567 | Juan Perez Mamani | OB101 | 1 | 450 | emitido |
| PAS-000002 | 7654321 | Maria Lopez Quispe | OB202 | 1 | 416 | embarcado |
| PAS-000003 | 1234567 | Juan Perez Mamani | OB303 | 2 | 760 | anulado |
| PAS-000004 | 4433221 | Ana Vargas Soto | OB303 | 1 | 380 | emitido |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| Cliente RMI: 1234567, OB101, 2 | ClientePasajero | APROBADO, total 900 Bs, pasaje en la Central |
| Cliente RMI: 7654321, OB101, 1 | ClientePasajero | APROBADO, total 360 Bs (tercera edad) |
| Cliente RMI: 1234567, OB202, 4 | ClientePasajero | Riesgo alto: el pasaje se registra y se anula |
| Counter: CI 5555555 | Counter (SOAP) | CI con observaciones |
| Counter: 4433221, OB101, 2, edad 24 | Counter (REST) | 201, total 900 |
| PAS-000001 en la puerta del OB202 | PuertaEmbarque | El pasaje es de otro vuelo |
| PAS-000001 correcto | PuertaEmbarque | Embarque registrado |
| CI 1234567 | Web (GraphQL) | Sus pasajes |

## Compra en línea por RMI (proyecto `aerolinea`)

Con la **Central REST ya levantada** (paso 3), en NetBeans: *File → Open Project* → `C:\examen\29-rmi-pasajes-aereos\aerolinea` → *Build*. En *Source Packages → com.sis258.aerolinea*, clic derecho → **Run File** (`Shift + F6`) en este orden:

1. `ServidorAntifraude` (UDP 6789)
2. `ServidorSegip` (TCP 5002)
3. `ServidorBanco` (RMI 1099)
4. `ServidorAerolinea` (RMI 1100)
5. `ClientePasajero` → escribir los datos en la pestaña *Output*.

Flujo de `comprarPasaje`: valida código y cantidad → SEGIP por **TCP** → `POST /login` y `POST /pasajes` en la Central (**REST + JWT**, la Central da el código y el total) → `Banco.debitar` por **RMI** (el Banco consulta al antifraude por **UDP**) → si el pago se rechaza, `DELETE /pasajes/{codigo}` (**anula**).

SEGIP (TCP): `1234567` → `valido:Juan Perez Mamani:35`, `7654321` → `valido:Maria Lopez Quispe:67`, `5555555` → `invalido:CI con observaciones`, `4433221` → `valido:Ana Vargas Soto:24`.

| CI | Codigo del vuelo | Asientos | Resultado |
|---|---|---|---|
| `1234567` | `OB101` | 2 | APROBADO: boleto PAS-xxxxxx · Total: 900.0 Bs |
| `7654321` | `OB101` | 1 | APROBADO · Total: 360.0 Bs |
| `1234567` | `OB202` | 4 | RECHAZADO: Pago rechazado por riesgo alto (queda **anulado** en la Central) |
| `5555555` | `OB303` | 1 | RECHAZADO: SEGIP: CI con observaciones |
| `9999999` | `OB303` | 1 | RECHAZADO: SEGIP: CI no registrado |
| `4433221` | `OB303` | 6 | RECHAZADO: La cantidad debe ser de 1 a 5 |

Protocolos: **RMI** `localhost:1100` `"Aerolinea"`: `Boleto comprarPasaje(String ci, String codigoVuelo, int asientos)` · **RMI** `localhost:1099` `"Banco"`: `Pago debitar(String ci, double monto)` · **TCP** `5002`: `ci:<ci>` → `valido:...` / `invalido:motivo` · **UDP** `6789`: `<ci>-<monto>` → `alto` / `bajo`.

## Contratos

**SOAP** `http://localhost:51305/Segip.asmx`: `bool verificarCI(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /pasajes?ci=` | no | 200 lista |
| `GET /pasajes/{codigo}` | no | 200 · 404 |
| `POST /pasajes` | sí | 201 · 409 · 422 · 401 |
| `DELETE /pasajes/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ pasaje(codigo: "PAS-000001") { codigo ci vuelo asientos total estado } }
{ pasajes(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `EMBARCAR|codigo|ci|vuelo` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **emitido** a **embarcado**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- El total lo calcula la Central (precio × asientos y 20% si tiene 60 años o más), venga del Counter o de la Aerolínea RMI.
- La Aerolínea es servidor RMI para el pasajero y a la vez cliente TCP del SEGIP, cliente RMI del Banco y cliente REST de la Central.
- Primero registra el pasaje y después cobra; si el banco rechaza, lo **anula** con `DELETE` (compensación).
- El SEGIP tiene dos caras: SOAP para el counter (C#) y TCP para la Aerolínea (Java).
- RMI: la interfaz extiende `Remote` y sus métodos lanzan `RemoteException`; la clase extiende `UnicastRemoteObject`; `Boleto` y `Pago` son `Serializable`; cada servidor hace `createRegistry` + `rebind` y el cliente `getRegistry` + `lookup`.
- TCP (con conexión, confiable) para validar; UDP (sin conexión, rápido) para el antifraude, con `setSoTimeout` por si no responde.
