# 20 · Venta de boletos de cine (REST y GraphQL en Node)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **boletería** (Forms) verifica en el **SEGIP** (SOAP) y registra el **boleto** en la **Central** (REST Node + JWT). El **portero** consulta por **GraphQL** (Node) y registra el cambio de estado por **socket TCP** (Java). El **cliente** consulta en la **web** (GraphQL).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `Central` | REST `boletos` + login JWT + GraphQL en Node | VS Code → `npm run dev` | 3000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `Portero` | Portero: consulta el boleto por GraphQL y registra el ingreso por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Boleteria` | Boletería: login, verifica el CI en el SEGIP, vende y anula boletos | Visual Studio → `Boleteria.sln` → `F5` | — |
| `Web` | Página del cliente (consulta por CI con GraphQL) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_cine`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_cine`**.
2. Descomprimir `20-cine.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\20-cine` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\20-cine` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd Central` → `npm run dev` (crea la tabla y los datos la primera vez)
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `Portero` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Boleteria\Boleteria.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **boleteria@cinecenter.bo** / **123456** (Boleteria Cine Center).

Reglas: precio por formato (2D 35, 3D 45), una butaca no se vende dos veces en la misma función (409).

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores, `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | cliente | pelicula | sala | horario | butaca | estado |
|---|---|---|---|---|---|---|---|
| CIN-000001 | 1234567 | Juan Perez Mamani | Avatar 3 | Sala 1 | 18:00 | F7 | vendido |
| CIN-000002 | 7654321 | Maria Lopez Quispe | Toy Story 5 | Sala 2 | 15:00 | A1 | usado |
| CIN-000003 | 1234567 | Juan Perez Mamani | Zootopia 2 | Sala 3 | 21:00 | C4 | anulado |
| CIN-000004 | 5555555 | Carlos Rojas Flores | Avatar 3 | Sala 1 | 18:00 | F8 | vendido |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| Butaca D5 3D a las 21:00 | Boletería | 201, precio 45 |
| Misma butaca y función | Boletería | 409 |
| CIN-000001 en Sala 2 | Portero | Otra sala |
| CIN-000001 en Sala 1 | Portero | Ingreso registrado |
| CI 1234567 | Web (GraphQL) | Sus boletos |

## Contratos

**SOAP** `http://localhost:51305/Segip.asmx`: `bool verificarCI(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:3000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /boletos?ci=` | no | 200 lista |
| `GET /boletos/{codigo}` | no | 200 · 404 |
| `POST /boletos` | sí | 201 · 409 · 422 · 401 |
| `DELETE /boletos/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:3000/graphql`:

```graphql
{ boleto(codigo: "CIN-000001") { codigo ci pelicula sala horario butaca estado } }
{ boletos(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `INGRESAR|codigo|ci|sala` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **vendido** a **usado**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- Central en un solo Node: REST con JWT y GraphQL en el mismo server.js.
- El 409 compara sala + horario + butaca, sin contar los anulados (se puede revender).
