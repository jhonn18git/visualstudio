# 05 · Control de venta de combustible (ANH) · variante Node/Laravel

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **cajero de la estación** (Forms) verifica la placa en la **ANH** (SOAP) y registra la **orden de carga** en la Central (REST Node con JWT). En la isla, el **surtidor** consulta la orden por **GraphQL** (Laravel) y registra el despacho por **socket TCP** (Java). El **conductor** consulta sus cargas en la **web** (GraphQL).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Anh` | Servicio SOAP de ANH (C# ASMX) | Visual Studio → `Anh.sln` → `Ctrl + F5` | 51305 |
| `CentralGraphql` | GraphQL en Laravel (dueño de la tabla: migración y seeder) | VS Code → `php artisan serve` | 8000 |
| `CentralRest` | REST `cargas` + login JWT en Node | VS Code → `npm run dev` | 3000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `Surtidor` | Surtidor: consulta la orden por GraphQL y registra el despacho por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `CajeroEstacion` | Cajero: login, verifica la placa en la ANH, registra y anula órdenes | Visual Studio → `CajeroEstacion.sln` → `F5` | — |
| `Web` | Página del conductor (consulta por placa con GraphQL) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_combustible`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_combustible`**.
2. Descomprimir `05-gasolinera-node.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\05-gasolinera-node` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\05-gasolinera-node` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralGraphql` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralRest` → `npm run dev`
4. Visual Studio: abrir `Anh\Anh.sln` → `Ctrl + F5` → `http://localhost:51305/Anh.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `Surtidor` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `CajeroEstacion\CajeroEstacion.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **cajero@ypfb.bo** / **123456** (Cajero Turno Manana).

Reglas: máximo 100 litros por carga (422), máximo 2 cargas por placa al día (409), total = litros × precio (especial 3.74, diésel 3.72, premium 4.79).

ANH (`verificarPlaca`): `1234-ABC` Juan Perez Mamani, `2345-BCD` Maria Lopez Quispe, `3456-CDF` Transportes Sucre SRL, `4567-DFG` Carlos Rojas Flores, `5678-FGH` Ana Vargas Soto (**no habilitado**).

Registros iniciales (seeder):

| codigo | placa | propietario | combustible | litros | total | estacion | estado |
|---|---|---|---|---|---|---|---|
| CAR-000001 | 1234-ABC | Juan Perez Mamani | especial | 40 | 149.6 | Estacion Central | pendiente |
| CAR-000002 | 2345-BCD | Maria Lopez Quispe | diesel | 60 | 223.2 | Estacion Norte | despachada |
| CAR-000003 | 1234-ABC | Juan Perez Mamani | premium | 20 | 95.8 | Estacion Central | anulada |
| CAR-000004 | 3456-CDF | Transportes Sucre SRL | diesel | 80 | 297.6 | Estacion Sur | pendiente |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| Placa 5678-FGH (bloqueada) o 9999-ZZZ | Cajero → Verificar | No habilitado por la ANH, no deja registrar |
| Orden 30 L especial para 4567-DFG | Cajero | 201, total 112.20 |
| Tercera orden del día para la misma placa | Cajero | 409 límite de la ANH |
| 150 litros | Cajero | 422 |
| Anular CAR-000002 (despachada) | Cajero | 409 |
| CAR-000001, 1234-ABC, diesel | Surtidor | RECHAZADO: otro combustible |
| CAR-000001, 1234-ABC, especial | Surtidor | REGISTRADO; ServidorSocket notifica |
| CAR-000001 otra vez | Surtidor | RECHAZADO: ya fue despachada |
| Placa 1234-ABC | Web | Sus cargas con estado |

## Contratos

**SOAP** `http://localhost:51305/Anh.asmx`: `bool verificarPlaca(string placa)` y `string obtenerPropietario(string placa)` (Fault si no existe).

**REST** `http://localhost:3000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /cargas?placa=` | no | 200 lista |
| `GET /cargas/{codigo}` | no | 200 · 404 |
| `POST /cargas` | sí | 201 · 409 · 422 · 401 |
| `DELETE /cargas/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:8000/api/graphql`:

```graphql
{ carga(codigo: "CAR-000001") { codigo placa combustible litros total estacion estado } }
{ cargas(placa: "1234-ABC") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `DESPACHAR|codigo|placa|combustible` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **pendiente** a **despachada**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srAnh`), igual que en el repo del Inge (`srOperaciones`): `srAnh.AnhSoapClient cliente = new srAnh.AnhSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srAnh → Actualizar referencia de servicio*.
- SOAP para la ANH: sistema externo del Estado; devuelve si el vehículo está habilitado (B-SISA).
- REST para registrar la orden: la Central calcula el total con el precio de cada combustible y aplica el límite diario (409).
- GraphQL para el surtidor: pide solo placa, combustible, litros y estado.
- Socket TCP para despachar: actualiza el estado al instante y el servidor imprime la notificación.
- Base compartida: un servicio es dueño de la tabla (migración o sync) y los demás la usan.
