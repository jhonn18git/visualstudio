# 10 · Peajes de la ABC (todo en Laravel)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **cobrador** (Forms) verifica la placa en el **RUAT** (SOAP) y vende el ticket de peaje en la **Central** (REST + JWT en Laravel). En la salida del tramo, la **tranca** consulta el ticket por **GraphQL** (el mismo Laravel) y registra el paso por **socket TCP** (Java). El **conductor** consulta en la **web** (REST).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Ruat` | Servicio SOAP de RUAT (C# ASMX) | Visual Studio → `Ruat.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `tickets` en Laravel + JWT + GraphQL | VS Code → `php artisan serve` | 8000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `Tranca` | Tranca: consulta el ticket por GraphQL y registra el paso por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Cobrador` | Cobrador: login, verifica la placa en el RUAT, vende y anula tickets | Visual Studio → `Cobrador.sln` → `F5` | — |
| `Web` | Página del conductor (consulta por placa con REST) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_peajes`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_peajes`**.
2. Descomprimir `10-peaje.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\10-peaje` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\10-peaje` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
4. Visual Studio: abrir `Ruat\Ruat.sln` → `Ctrl + F5` → `http://localhost:51305/Ruat.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `Tranca` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Cobrador\Cobrador.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **cobrador@abc.gob.bo** / **123456** (Cobrador Caseta Yotala).

Reglas: monto por categoría (liviano 10, mediano 20, pesado 35), máximo 3 tickets por placa al día (409).

RUAT (`verificarPlaca`): `1234-ABC` Juan Perez Mamani, `2345-BCD` Maria Lopez Quispe, `3456-CDF` Transportes Sucre SRL, `4567-DFG` Carlos Rojas Flores, `5678-FGH` Ana Vargas Soto.

Registros iniciales (seeder):

| codigo | placa | propietario | tramo | categoria | monto | estado |
|---|---|---|---|---|---|---|
| TIC-000001 | 1234-ABC | Juan Perez Mamani | Sucre - Potosi | liviano | 10 | emitido |
| TIC-000002 | 2345-BCD | Maria Lopez Quispe | Sucre - Cochabamba | mediano | 20 | usado |
| TIC-000003 | 1234-ABC | Juan Perez Mamani | Sucre - Santa Cruz | liviano | 10 | anulado |
| TIC-000004 | 3456-CDF | Transportes Sucre SRL | Sucre - Potosi | pesado | 35 | emitido |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| Placa 9999-ZZZ | Cobrador → Verificar | No registrada en el RUAT |
| Ticket pesado | Cobrador | 201, monto 35 |
| Cuarto ticket del día, misma placa | Cobrador | 409 |
| TIC-000001 en tramo Sucre - Cochabamba | Tranca | Otro tramo |
| TIC-000001 correcto | Tranca | Paso registrado |
| Placa 1234-ABC | Web | Sus tickets |

## Contratos

**SOAP** `http://localhost:51305/Ruat.asmx`: `bool verificarPlaca(string placa)` y `string obtenerPropietario(string placa)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /tickets?placa=` | no | 200 lista |
| `GET /tickets/{codigo}` | no | 200 · 404 |
| `POST /tickets` | sí | 201 · 409 · 422 · 401 |
| `DELETE /tickets/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:8000/api/graphql`:

```graphql
{ ticket(codigo: "TIC-000001") { codigo placa tramo categoria monto estado } }
{ tickets(placa: "1234-ABC") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `PASAR|codigo|placa|tramo` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **emitido** a **usado**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srRuat`), igual que en el repo del Inge (`srOperaciones`): `srRuat.RuatSoapClient cliente = new srRuat.RuatSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srRuat → Actualizar referencia de servicio*.
- Todo el central en un solo Laravel: el REST (`/api/tickets`) y el GraphQL (`/api/graphql`, webonyx) usan el mismo modelo `Ticket`.
- El monto no lo manda el cobrador: lo calcula la Central según la categoría.
- La tranca solo se abre (OK) si el socket cambió el estado a "usado".
