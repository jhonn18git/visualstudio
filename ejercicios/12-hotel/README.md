# 12 · Reservas y check-in de hotel (REST y GraphQL en Node)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

La **recepción** (Forms) verifica el CI en el **SEGIP** (SOAP) y registra la reserva en la **Central** (REST + JWT en Node). El **check-in** consulta la reserva por **GraphQL** (el mismo Node) y registra el ingreso del huésped por **socket TCP** (Java). El **huésped** consulta sus reservas en la **web** (REST).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `Central` | REST `reservas` + login JWT + GraphQL en Node | VS Code → `npm run dev` | 3000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `CheckIn` | Check-in: consulta la reserva por GraphQL y registra el ingreso por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `RecepcionHotel` | Recepción: login, verifica el CI en el SEGIP, registra y cancela reservas | Visual Studio → `RecepcionHotel.sln` → `F5` | — |
| `Web` | Página del huésped (consulta por CI con REST) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_hotel`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_hotel`**.
2. Descomprimir `12-hotel.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\12-hotel` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\12-hotel` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd Central` → `npm run dev` (crea la tabla y los datos la primera vez)
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `CheckIn` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `RecepcionHotel\RecepcionHotel.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **recepcion@hotel.bo** / **123456** (Recepcion Hotel Real).

Reglas: la habitación no se reserva dos veces para la misma fecha (409), de 1 a 15 noches (422), total = noches × precio de la habitación.

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores, `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | huesped | habitacion | fecha_ingreso | noches | total | estado |
|---|---|---|---|---|---|---|---|
| RES-000001 | 1234567 | Juan Perez Mamani | 101 | hoy 0 | 2 | 500 | reservada |
| RES-000002 | 7654321 | Maria Lopez Quispe | 201 | hoy 0 | 1 | 300 | ocupada |
| RES-000003 | 1234567 | Juan Perez Mamani | 301 | hoy 5 | 3 | 1350 | cancelada |
| RES-000004 | 5555555 | Carlos Rojas Flores | 202 | hoy 1 | 4 | 1200 | reservada |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| Habitación 102 el mismo día dos veces | Recepción | 409 |
| 16 noches | Recepción | 422 |
| RES-000001 en la 102 | Check-in | Otra habitación |
| RES-000001 correcto | Check-in | Check-in registrado |
| CI 1234567 | Web | Sus reservas |

## Contratos

**SOAP** `http://localhost:51305/Segip.asmx`: `bool verificarCI(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:3000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /reservas?ci=` | no | 200 lista |
| `GET /reservas/{codigo}` | no | 200 · 404 |
| `POST /reservas` | sí | 201 · 409 · 422 · 401 |
| `DELETE /reservas/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:3000/graphql`:

```graphql
{ reserva(codigo: "RES-000001") { codigo ci habitacion fecha_ingreso noches total estado } }
{ reservas(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `CHECKIN|codigo|ci|habitacion` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **reservada** a **ocupada**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- Central en un solo Node (REST + GraphQL); Node crea la tabla con `sync()`.
- El total lo calcula la Central: noches × precio de la habitación.
- El 409 compara habitación + fecha de ingreso (sin contar las canceladas).
