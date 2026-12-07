# 13 · Trámite y entrega de licencias de conducir

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **ventanilla** (Forms) verifica en el **SEGIP** (SOAP) y registra el **trámite** en la **Central** (REST Node + JWT). El **entrega** consulta por **GraphQL** (Laravel) y registra el cambio de estado por **socket TCP** (Java). El **conductor** consulta en la **web** (REST).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `CentralGraphql` | GraphQL en Laravel (dueño de la tabla: migración y seeder) | VS Code → `php artisan serve` | 8000 |
| `CentralRest` | REST `tramites` + login JWT en Node | VS Code → `npm run dev` | 3000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `EntregaLicencias` | Entrega: consulta el trámite por GraphQL y registra la entrega por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `VentanillaTramites` | Ventanilla: login, verifica el CI en el SEGIP, registra y anula trámites | Visual Studio → `VentanillaTramites.sln` → `F5` | — |
| `Web` | Página del conductor (consulta por CI con REST) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_transito`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_transito`**.
2. Descomprimir `13-licencias.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\13-licencias` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\13-licencias` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralGraphql` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralRest` → `npm run dev`
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `EntregaLicencias` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `VentanillaTramites\VentanillaTramites.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **tramites@transito.bo** / **123456** (Ventanilla Tramites).

Reglas: costo por categoría (M 150, P 200, A 250, B 300, C 350), un CI no puede tener dos trámites de la misma categoría (409).

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores, `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | titular | categoria | oficina | costo | estado |
|---|---|---|---|---|---|---|
| LIC-000001 | 1234567 | Juan Perez Mamani | B | Sucre Centro | 300 | en_tramite |
| LIC-000002 | 7654321 | Maria Lopez Quispe | A | Sucre Norte | 250 | entregada |
| LIC-000003 | 1234567 | Juan Perez Mamani | C | Sucre Centro | 350 | anulada |
| LIC-000004 | 5555555 | Carlos Rojas Flores | P | Sucre Norte | 200 | en_tramite |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| Trámite categoría B para 4433221 | Ventanilla | 201, costo 300 |
| Otra vez categoría B, mismo CI | Ventanilla | 409 |
| LIC-000001 entregando categoría A | Entrega | RECHAZADO: otra categoría |
| LIC-000001 correcto | Entrega | Licencia entregada |
| CI 1234567 | Web | Sus trámites |

## Contratos

**SOAP** `http://localhost:51305/Segip.asmx`: `bool verificarCI(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:3000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /tramites?ci=` | no | 200 lista |
| `GET /tramites/{codigo}` | no | 200 · 404 |
| `POST /tramites` | sí | 201 · 409 · 422 · 401 |
| `DELETE /tramites/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:8000/api/graphql`:

```graphql
{ tramite(codigo: "LIC-000001") { codigo ci categoria oficina costo estado } }
{ tramites(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `ENTREGAR|codigo|ci|categoria` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **en_tramite** a **entregada**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- REST en Node (con JWT hecho a mano) es dueño de la tabla; Laravel solo expone el GraphQL leyendo esa tabla.
- El costo lo pone la Central según la categoría.
- La regla 409 compara CI + categoría sin contar los anulados.
