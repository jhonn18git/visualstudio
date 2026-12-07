# 11 · Venta y control de entradas a eventos

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

La **taquilla** (Forms) verifica el CI en el **SEGIP** (SOAP) y vende la entrada en la **Central** (REST Laravel + JWT). En la **puerta** del estadio se consulta la entrada por **GraphQL** (Node) y se registra el ingreso por **socket TCP** (Java). El **comprador** consulta sus entradas en la **web** (GraphQL).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `entradas` en Laravel + JWT | VS Code → `php artisan serve` | 8000 |
| `CentralGraphql` | GraphQL en Node (misma base) | VS Code → `npm run dev` | 4000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `PuertaIngreso` | Puerta: consulta la entrada por GraphQL y registra el ingreso por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Taquilla` | Taquilla: login, verifica el CI en el SEGIP, vende y anula entradas | Visual Studio → `Taquilla.sln` → `F5` | — |
| `Web` | Página del comprador (consulta por CI con GraphQL) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_eventos`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_eventos`**.
2. Descomprimir `11-entradas-eventos.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\11-entradas-eventos` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\11-entradas-eventos` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralGraphql` → `npm run dev`
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `PuertaIngreso` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Taquilla\Taquilla.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **taquilla@eventos.bo** / **123456** (Taquilla Estadio Patria).

Reglas: precio por sector (General 100, Preferencia 200, VIP 350), máximo 4 entradas vendidas sin usar por CI (409).

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores, `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | comprador | evento | sector | precio | estado |
|---|---|---|---|---|---|---|
| ENT-000001 | 1234567 | Juan Perez Mamani | Concierto Kjarkas | General | 100 | vendida |
| ENT-000002 | 7654321 | Maria Lopez Quispe | Final Copa Bolivia | VIP | 350 | usada |
| ENT-000003 | 1234567 | Juan Perez Mamani | Concierto Kjarkas | Preferencia | 200 | anulada |
| ENT-000004 | 5555555 | Carlos Rojas Flores | Festival de la Cultura | General | 100 | vendida |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| Quinta entrada del mismo CI | Taquilla | 409 |
| Entrada VIP | Taquilla | 201, precio 350 |
| ENT-000001 en puerta VIP | Puerta | Otro sector |
| ENT-000001 correcto | Puerta | Ingreso registrado |
| CI 1234567 | Web (GraphQL) | Sus entradas |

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
{ entrada(codigo: "ENT-000001") { codigo ci evento sector precio estado } }
{ entradas(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `INGRESAR|codigo|ci|sector` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **vendida** a **usada**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- El precio lo pone la Central según el sector (no se confía en el cliente).
- El límite de 4 entradas cuenta solo las vendidas sin usar.
- La web consulta por GraphQL al Node, que lee la tabla que creó Laravel.
