# 15 · Control de ingreso y salida de un parqueo (todo en Node)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **garita** (Forms) verifica en el **RUAT** (SOAP) y registra el **ingreso** en la **Central** (REST Node + JWT). El **barrera** consulta por **GraphQL** (Node) y registra el cambio de estado por **socket TCP** (Java). El **conductor** consulta en la **web** (REST).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Ruat` | Servicio SOAP de RUAT (C# ASMX) | Visual Studio → `Ruat.sln` → `Ctrl + F5` | 51305 |
| `Central` | REST `ingresos` + login JWT + GraphQL en Node | VS Code → `npm run dev` | 3000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `BarreraSalida` | Barrera: consulta el ingreso por GraphQL y registra la salida por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Garita` | Garita: login, verifica la placa en el RUAT, registra y anula ingresos | Visual Studio → `Garita.sln` → `F5` | — |
| `Web` | Página del conductor (consulta por placa con REST) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_parqueo`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_parqueo`**.
2. Descomprimir `15-parqueo.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\15-parqueo` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\15-parqueo` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd Central` → `npm run dev` (crea la tabla y los datos la primera vez)
4. Visual Studio: abrir `Ruat\Ruat.sln` → `Ctrl + F5` → `http://localhost:51305/Ruat.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `BarreraSalida` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Garita\Garita.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **garita@sucre.gob.bo** / **123456** (Garita Parqueo Central).

Reglas: tarifa por tipo (auto 5, moto 2, camioneta 7), un vehículo no puede entrar dos veces sin salir (409).

RUAT (`verificarPlaca`): `1234-ABC` Juan Perez Mamani, `2345-BCD` Maria Lopez Quispe, `3456-CDF` Transportes Sucre SRL, `4567-DFG` Carlos Rojas Flores, `5678-FGH` Ana Vargas Soto.

Registros iniciales (seeder):

| codigo | placa | propietario | tipo | nivel | tarifa | estado |
|---|---|---|---|---|---|---|
| PAR-000001 | 1234-ABC | Juan Perez Mamani | auto | N1 | 5 | dentro |
| PAR-000002 | 2345-BCD | Maria Lopez Quispe | moto | N2 | 2 | salio |
| PAR-000003 | 3456-CDF | Transportes Sucre SRL | camioneta | N3 | 7 | anulado |
| PAR-000004 | 5678-FGH | Ana Vargas Soto | auto | N2 | 5 | dentro |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| Placa 9999-ZZZ | Garita → Verificar | No registrada en el RUAT |
| Ingreso camioneta 4567-DFG | Garita | 201, tarifa 7 |
| Otra vez 4567-DFG sin salir | Garita | 409 ya está dentro |
| PAR-000001 en barrera N3 | Barrera | Otro nivel |
| PAR-000001 en N1 | Barrera | Salida registrada |

## Contratos

**SOAP** `http://localhost:51305/Ruat.asmx`: `bool verificarPlaca(string placa)` y `string obtenerPropietario(string placa)` (Fault si no existe).

**REST** `http://localhost:3000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /ingresos?placa=` | no | 200 lista |
| `GET /ingresos/{codigo}` | no | 200 · 404 |
| `POST /ingresos` | sí | 201 · 409 · 422 · 401 |
| `DELETE /ingresos/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:3000/graphql`:

```graphql
{ ingreso(codigo: "PAR-000001") { codigo placa tipo nivel tarifa estado } }
{ ingresos(placa: "1234-ABC") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `SALIR|codigo|placa|nivel` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **dentro** a **salio**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srRuat`), igual que en el repo del Inge (`srOperaciones`): `srRuat.RuatSoapClient cliente = new srRuat.RuatSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srRuat → Actualizar referencia de servicio*.
- Todo el central en un Node (REST con JWT + GraphQL en el mismo server.js).
- La regla “ya está dentro” es un máximo de 1 registro activo por placa.
- Después de salir, la placa puede volver a entrar (el activo pasó a “salio”).
