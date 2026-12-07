# 21 · Certificados del SERECI (todo en Laravel)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **caja** (Forms) verifica en el **SEGIP** (SOAP) y registra el **pedido de certificado** en la **Central** (REST Laravel + JWT). El **entrega** consulta por **GraphQL** (Laravel) y registra el cambio de estado por **socket TCP** (Java). El **solicitante** consulta en la **web** (REST).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `pedidos` en Laravel + JWT + GraphQL | VS Code → `php artisan serve` | 8000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `EntregaCertificados` | Entrega: consulta el pedido por GraphQL y registra la entrega por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `CajaSereci` | Caja: login, verifica el CI en el SEGIP, cobra y anula pedidos | Visual Studio → `CajaSereci.sln` → `F5` | — |
| `Web` | Página del solicitante (consulta por CI con REST) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_sereci`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_sereci`**.
2. Descomprimir `21-certificados.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\21-certificados` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\21-certificados` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `EntregaCertificados` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `CajaSereci\CajaSereci.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **caja@sereci.gob.bo** / **123456** (Caja SERECI Sucre).

Reglas: de 1 a 5 copias (422), máximo 2 pedidos por CI al día (409), costo = copias × precio (nacimiento 30, matrimonio 40, defunción 30).

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores, `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | solicitante | tipo | copias | costo | estado |
|---|---|---|---|---|---|---|
| CER-000001 | 1234567 | Juan Perez Mamani | nacimiento | 2 | 60 | pagado |
| CER-000002 | 7654321 | Maria Lopez Quispe | matrimonio | 1 | 40 | entregado |
| CER-000003 | 1234567 | Juan Perez Mamani | defuncion | 1 | 30 | anulado |
| CER-000004 | 5555555 | Carlos Rojas Flores | nacimiento | 3 | 90 | pagado |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| 3 copias de matrimonio | Caja | 201, costo 120 |
| Tercer pedido del día | Caja | 409 |
| 6 copias | Caja | 422 |
| CER-000001 como matrimonio | Entrega | Otro tipo |
| CER-000001 correcto | Entrega | Certificado entregado |

## Contratos

**SOAP** `http://localhost:51305/Segip.asmx`: `bool verificarCI(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /pedidos?ci=` | no | 200 lista |
| `GET /pedidos/{codigo}` | no | 200 · 404 |
| `POST /pedidos` | sí | 201 · 409 · 422 · 401 |
| `DELETE /pedidos/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:8000/api/graphql`:

```graphql
{ pedido(codigo: "CER-000001") { codigo ci tipo copias costo estado } }
{ pedidos(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `ENTREGAR|codigo|ci|tipo` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **pagado** a **entregado**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- Un solo Laravel con REST + GraphQL (webonyx) sobre el modelo `Pedido`.
- El costo usa cantidad × precio del tipo.
