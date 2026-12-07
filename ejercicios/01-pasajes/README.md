# 01 · Venta y control de pasajes interdepartamentales

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **boletero** (Forms) verifica el CI en el **SEGIP** (SOAP) y vende el pasaje en la **Central** (REST Laravel con JWT). En la plataforma, el **control de abordaje** consulta el pasaje por **GraphQL** (Node) y registra el abordaje por **socket TCP** (Java). El **pasajero** consulta sus pasajes en la **web** (REST).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `pasajes` en Laravel + JWT | VS Code → `php artisan serve` | 8000 |
| `CentralGraphql` | GraphQL en Node (misma base) | VS Code → `npm run dev` | 4000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `ControlAbordaje` | Control de abordaje: consulta por GraphQL y registra el abordaje por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Boletero` | Boletero: login, verifica el CI en el SEGIP, vende y anula pasajes | Visual Studio → `Boletero.sln` → `F5` | — |
| `Web` | Página del pasajero (consulta por CI con REST) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_terminal`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_terminal`**.
2. Descomprimir `01-pasajes.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\01-pasajes` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\01-pasajes` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralGraphql` → `npm run dev`
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `ControlAbordaje` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Boletero\Boletero.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **boletero@terminal.bo** / **123456** (Pedro Rios).

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores, `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | pasajero | destino | placa | fecha_salida | hora_salida | asiento | estado |
|---|---|---|---|---|---|---|---|---|
| PAS-000001 | 1234567 | Juan Perez Mamani | La Paz | 2345-ABC | hoy 2 | 21:00 | 5 | vendido |
| PAS-000002 | 7654321 | Maria Lopez Quispe | Santa Cruz | 3456-BCD | hoy 2 | 19:30 | 12 | abordado |
| PAS-000003 | 1234567 | Juan Perez Mamani | Cochabamba | 4567-CDE | hoy 2 | 20:00 | 8 | anulado |
| PAS-000004 | 5555555 | Carlos Rojas Flores | Santa Cruz | 3456-BCD | hoy 2 | 19:30 | 3 | vendido |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| CI 9999999 | Boletero → Verificar | CI no registrado en el SEGIP, no deja vender |
| Vender sin iniciar sesión | Boletero | "Primero inicie sesion" (Insomnia: 401) |
| Vender PAS nuevo, CI 1234567, 2345-ABC, asiento 10 | Boletero | 201, muestra el código PAS-xxxxxx |
| Vender el mismo asiento, bus y fecha | Boletero | 409 El asiento ya fue vendido... |
| Asiento 45 o precio 0 | Boletero | 422 |
| Anular PAS-000002 (abordado) | Boletero | 409 Solo se puede anular un pasaje vendido... |
| Código PAS-999999 | ControlAbordaje | RECHAZADO: El pasaje no existe |
| PAS-000001 con CI 7654321 | ControlAbordaje | RECHAZADO: no fue emitido para ese pasajero |
| PAS-000001, CI 1234567, placa 3456-BCD | ControlAbordaje | RECHAZADO: El pasaje es de otro bus |
| PAS-000003 (anulado) | ControlAbordaje | RECHAZADO: El pasaje esta anulado |
| PAS-000001, CI 1234567, placa 2345-ABC | ControlAbordaje | REGISTRADO; el ServidorSocket imprime la notificación |
| PAS-000001 otra vez | ControlAbordaje | RECHAZADO: El pasaje ya fue abordado |
| CI 1234567 | Web | Sus pasajes con estado (vendido en negrita) |

## Contratos

**SOAP** `http://localhost:51305/Segip.asmx`: `bool verificarCI(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /pasajes?ci=` | no | 200 lista |
| `GET /pasajes/{codigo}` | no | 200 · 404 |
| `POST /pasajes` | sí | 201 · 409 · 422 · 401 |
| `DELETE /pasajes/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ pasaje(codigo: "PAS-000001") { codigo ci destino placa fecha_salida hora_salida asiento estado } }
{ pasajes(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `ABORDAR|codigo|ci|placa` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **vendido** a **abordado**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- SOAP para el SEGIP: sistema externo con contrato WSDL; el Forms lo llama antes de vender.
- REST para vender: el pasaje es un recurso (POST crea, GET consulta, DELETE anula); cada error tiene su código (401, 404, 409, 422).
- JWT: el boletero inicia sesión y manda `Authorization: Bearer` en cada venta; sin token → 401.
- GraphQL para el control: pide solo los campos que necesita (CI, placa, estado) en una sola consulta.
- Socket TCP: canal directo para cambiar el estado al instante y notificar (el servidor imprime cada abordaje).
- Base compartida: Laravel crea la tabla (migración); Node y Java la usan (Sequelize y JDBC).
- El servidor de sockets valida otra vez aunque el control ya validó: nunca se confía en el cliente.
