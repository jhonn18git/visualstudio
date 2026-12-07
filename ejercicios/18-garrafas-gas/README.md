# 18 · Venta y distribución de garrafas de GLP

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **punto de venta** (Forms) verifica en el **SEGIP** (SOAP) y registra la **venta** en la **Central** (REST Node + JWT). El **camión** consulta por **GraphQL** (Laravel) y registra el cambio de estado por **socket TCP** (Java). El **comprador** consulta en la **web** (GraphQL).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `CentralGraphql` | GraphQL en Laravel (dueño de la tabla: migración y seeder) | VS Code → `php artisan serve` | 8000 |
| `CentralRest` | REST `ventas` + login JWT en Node | VS Code → `npm run dev` | 3000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `CamionDistribuidor` | Camión: consulta la venta por GraphQL y registra la entrega por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `PuntoVenta` | Punto de venta: login, verifica el CI en el SEGIP, vende y anula | Visual Studio → `PuntoVenta.sln` → `F5` | — |
| `Web` | Página del comprador (consulta por CI con GraphQL) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_glp`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_glp`**.
2. Descomprimir `18-garrafas-gas.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\18-garrafas-gas` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\18-garrafas-gas` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralGraphql` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralRest` → `npm run dev`
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `CamionDistribuidor` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `PuntoVenta\PuntoVenta.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **venta@ypfb.bo** / **123456** (Punto de Venta Mercado Central).

Reglas: de 1 a 2 garrafas (422), una compra por CI al día (409), total = cantidad × precio (doméstica 22.50, industrial 100).

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores, `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | comprador | tipo | cantidad | total | zona | estado |
|---|---|---|---|---|---|---|---|
| GLP-000001 | 1234567 | Juan Perez Mamani | domestica | 1 | 22.5 | Zona Norte | pagada |
| GLP-000002 | 7654321 | Maria Lopez Quispe | domestica | 2 | 45 | Zona Sur | entregada |
| GLP-000003 | 1234567 | Juan Perez Mamani | industrial | 1 | 100 | Zona Central | anulada |
| GLP-000004 | 5555555 | Carlos Rojas Flores | domestica | 1 | 22.5 | Zona Central | pagada |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| 2 domésticas para 4433221 | Punto de venta | 201, total 45 |
| Otra compra el mismo día | Punto de venta | 409 |
| 3 garrafas | Punto de venta | 422 |
| GLP-000001 en camión Zona Sur | Camión | Otra zona |
| GLP-000001 en Zona Norte | Camión | Entrega registrada |

## Contratos

**SOAP** `http://localhost:51305/Segip.asmx`: `bool verificarCI(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:3000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /ventas?ci=` | no | 200 lista |
| `GET /ventas/{codigo}` | no | 200 · 404 |
| `POST /ventas` | sí | 201 · 409 · 422 · 401 |
| `DELETE /ventas/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:8000/api/graphql`:

```graphql
{ venta(codigo: "GLP-000001") { codigo ci tipo cantidad total zona estado } }
{ ventas(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `ENTREGAR|codigo|ci|zona` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **pagada** a **entregada**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- REST en Node (dueño de la tabla con `sync()`), GraphQL en Laravel leyendo esa tabla.
- Límite por día: se cuentan las ventas de hoy (created_at) que no estén anuladas.
