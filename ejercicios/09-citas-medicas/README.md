# 09 · Fichas y citas médicas (todo en Node)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

La **recepcionista** (Forms) verifica en la **CNS** (SOAP) que el asegurado esté vigente y registra la cita en la **Central** (REST + JWT en Node). El **consultorio** consulta la cita por **GraphQL** (el mismo Node) y registra la atención por **socket TCP** (Java). El **asegurado** consulta sus citas en la **web** (GraphQL).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Cns` | Servicio SOAP de CNS (C# ASMX) | Visual Studio → `Cns.sln` → `Ctrl + F5` | 51305 |
| `Central` | REST `citas` + login JWT + GraphQL en Node | VS Code → `npm run dev` | 3000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `Consultorio` | Consultorio: consulta la cita por GraphQL y registra la atención por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Recepcion` | Recepción: login, verifica al asegurado en la CNS, registra y cancela citas | Visual Studio → `Recepcion.sln` → `F5` | — |
| `Web` | Página del asegurado (consulta por CI con GraphQL) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_citas`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_citas`**.
2. Descomprimir `09-citas-medicas.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\09-citas-medicas` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\09-citas-medicas` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd Central` → `npm run dev` (crea la tabla y los datos la primera vez)
4. Visual Studio: abrir `Cns\Cns.sln` → `Ctrl + F5` → `http://localhost:51305/Cns.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `Consultorio` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Recepcion\Recepcion.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **recepcion@cns.bo** / **123456** (Recepcion Policlinico).

Reglas: una ficha (especialidad + fecha + hora) no se repite (409); máximo 2 citas pendientes por asegurado (409).

CNS (`verificarAsegurado`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores, `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori (**no habilitado**).

Registros iniciales (seeder):

| codigo | ci | asegurado | especialidad | fecha | hora | consultorio | estado |
|---|---|---|---|---|---|---|---|
| CIT-000001 | 1234567 | Juan Perez Mamani | Medicina general | hoy 0 | 08:00 | C-1 | pendiente |
| CIT-000002 | 7654321 | Maria Lopez Quispe | Pediatria | hoy 0 | 09:00 | C-2 | atendida |
| CIT-000003 | 1234567 | Juan Perez Mamani | Traumatologia | hoy 1 | 10:00 | C-3 | cancelada |
| CIT-000004 | 5555555 | Carlos Rojas Flores | Ginecologia | hoy 1 | 11:00 | C-2 | pendiente |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| CI 8888888 (sin vigencia) | Recepción → Verificar | No deja registrar |
| Misma especialidad, fecha y hora | Recepción | 409 ficha ya asignada |
| Tercera cita pendiente del mismo CI | Recepción | 409 |
| CIT-000001 en Pediatría | Consultorio | RECHAZADO: otra especialidad |
| CIT-000001, 1234567, Medicina general | Consultorio | Atención registrada |
| CI 1234567 | Web (GraphQL) | Sus citas |

## Contratos

**SOAP** `http://localhost:51305/Cns.asmx`: `bool verificarAsegurado(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:3000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /citas?ci=` | no | 200 lista |
| `GET /citas/{codigo}` | no | 200 · 404 |
| `POST /citas` | sí | 201 · 409 · 422 · 401 |
| `DELETE /citas/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:3000/graphql`:

```graphql
{ cita(codigo: "CIT-000001") { codigo ci especialidad fecha hora consultorio estado } }
{ citas(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `ATENDER|codigo|ci|especialidad` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **pendiente** a **atendida**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srCns`), igual que en el repo del Inge (`srOperaciones`): `srCns.CnsSoapClient cliente = new srCns.CnsSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srCns → Actualizar referencia de servicio*.
- Todo el central está en un solo Node: `/api` (REST con JWT a mano) y `/graphql` en el mismo `server.js` (puerto 3000).
- Node es dueño de la tabla: `sequelize.sync()` la crea y carga los datos la primera vez.
- La web usa GraphQL (no REST): pide solo los campos que muestra.
- Dos reglas 409 distintas: ficha repetida y límite de citas pendientes.
