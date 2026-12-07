# 17 · Fichas de atención en un banco (Laravel sin JWT)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **anfitrión** (Forms) verifica en el **SEGIP** (SOAP) y registra la **ficha** en la **Central** (REST Laravel). El **ventanilla** consulta por **GraphQL** (Node) y registra el cambio de estado por **socket TCP** (Java). El **cliente** consulta en la **web** (REST).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `fichas` en Laravel | VS Code → `php artisan serve` | 8000 |
| `CentralGraphql` | GraphQL en Node (misma base) | VS Code → `npm run dev` | 4000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `Ventanilla` | Ventanilla: consulta la ficha por GraphQL y registra la atención por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Anfitrion` | Anfitrión: verifica el CI en el SEGIP, emite y cancela fichas | Visual Studio → `Anfitrion.sln` → `F5` | — |
| `Web` | Página del cliente (consulta por CI con REST) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_banco`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_banco`**.
2. Descomprimir `17-fichas-banco.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\17-fichas-banco` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\17-fichas-banco` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralGraphql` → `npm run dev`
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `Ventanilla` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Anfitrion\Anfitrion.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Reglas: un cliente solo puede tener una ficha en espera (409).

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores, `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | cliente | servicio | sucursal | estado |
|---|---|---|---|---|---|
| FIC-000001 | 1234567 | Juan Perez Mamani | caja | Central | espera |
| FIC-000002 | 7654321 | Maria Lopez Quispe | plataforma | Central | atendida |
| FIC-000003 | 5555555 | Carlos Rojas Flores | creditos | Mercado Campesino | cancelada |
| FIC-000004 | 8888888 | Luis Choque Condori | plataforma | Mercado Campesino | espera |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| Ficha créditos para 4433221 | Anfitrión | 201 |
| Otra ficha del mismo CI | Anfitrión | 409 |
| FIC-000001 en ventanilla plataforma | Ventanilla | Otro servicio |
| FIC-000001 en caja | Ventanilla | Cliente atendido |
| CI 1234567 | Web | Sus fichas |

## Contratos

**SOAP** `http://localhost:51305/Segip.asmx`: `bool verificarCI(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `GET /fichas?ci=` | no | 200 lista |
| `GET /fichas/{codigo}` | no | 200 · 404 |
| `POST /fichas` | no | 201 · 409 · 422 · 401 |
| `DELETE /fichas/{codigo}` (anula) | no | 200 · 409 · 404 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ ficha(codigo: "FIC-000001") { codigo ci servicio sucursal estado } }
{ fichas(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `LLAMAR|codigo|ci|servicio` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **espera** a **atendida**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- Variante sin JWT: el REST de Laravel es abierto (como el examen de multas).
- Un máximo de 1 activo = “no puede sacar otra ficha hasta que lo atiendan”.
