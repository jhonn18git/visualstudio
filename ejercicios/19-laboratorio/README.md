# 19 · Reserva de máquinas en el laboratorio de computación

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **auxiliar** (Forms) verifica en el **Kardex** (SOAP) y registra el **turno** en la **Central** (REST Laravel + JWT). El **control de ingreso** consulta por **GraphQL** (Node) y registra el cambio de estado por **socket TCP** (Java). El **estudiante** consulta en la **web** (REST).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `KardexAcademico` | Servicio SOAP de Kardex (C# ASMX) | Visual Studio → `KardexAcademico.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `turnos` en Laravel + JWT | VS Code → `php artisan serve` | 8000 |
| `CentralGraphql` | GraphQL en Node (misma base) | VS Code → `npm run dev` | 4000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `ControlLaboratorio` | Control: consulta el turno por GraphQL y registra el uso por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Auxiliar` | Auxiliar: login, verifica la matrícula en el Kardex, reserva y cancela turnos | Visual Studio → `Auxiliar.sln` → `F5` | — |
| `Web` | Página del estudiante (consulta por RU con REST) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_laboratorio`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_laboratorio`**.
2. Descomprimir `19-laboratorio.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\19-laboratorio` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\19-laboratorio` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralGraphql` → `npm run dev`
4. Visual Studio: abrir `KardexAcademico\KardexAcademico.sln` → `Ctrl + F5` → `http://localhost:51305/Kardex.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `ControlLaboratorio` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Auxiliar\Auxiliar.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **auxiliar@sistemas.edu.bo** / **123456** (Auxiliar de Laboratorio).

Reglas: la máquina no se reserva dos veces en el mismo horario (409), máximo 2 turnos reservados por RU (409).

Kardex (`verificarMatricula`): `1001` ANA FLORES ROJAS, `1002` PEDRO ROJAS PAZ, `1003` LUIS VARGAS CRUZ (**no habilitado**), `1004` CARLA MENDOZA SOTO, `1005` JORGE QUISPE MAMANI.

Registros iniciales (seeder):

| codigo | ru | estudiante | laboratorio | maquina | fecha | hora | estado |
|---|---|---|---|---|---|---|---|
| LAB-000001 | 1001 | ANA FLORES ROJAS | Lab 1 | PC-01 | hoy 0 | 08:00 | reservado |
| LAB-000002 | 1002 | PEDRO ROJAS PAZ | Lab 2 | PC-03 | hoy 0 | 10:00 | usado |
| LAB-000003 | 1001 | ANA FLORES ROJAS | Lab 3 | PC-05 | hoy 1 | 14:00 | cancelado |
| LAB-000004 | 1004 | CARLA MENDOZA SOTO | Lab 1 | PC-02 | hoy 1 | 08:00 | reservado |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| RU 1003 | Auxiliar → Verificar | No matriculado |
| Misma máquina y horario | Auxiliar | 409 |
| Tercer turno del mismo RU | Auxiliar | 409 |
| LAB-000001 en Lab 2 | Control | Otro laboratorio |
| LAB-000001 en Lab 1 | Control | Ingreso registrado |

## Contratos

**SOAP** `http://localhost:51305/Kardex.asmx`: `bool verificarMatricula(string ru)` y `string nombreEstudiante(string ru)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /turnos?ru=` | no | 200 lista |
| `GET /turnos/{codigo}` | no | 200 · 404 |
| `POST /turnos` | sí | 201 · 409 · 422 · 401 |
| `DELETE /turnos/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ turno(codigo: "LAB-000001") { codigo ru laboratorio maquina fecha hora estado } }
{ turnos(ru: "1001") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `USAR|codigo|ru|laboratorio` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **reservado** a **usado**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srKardex`), igual que en el repo del Inge (`srOperaciones`): `srKardex.KardexSoapClient cliente = new srKardex.KardexSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srKardex → Actualizar referencia de servicio*.
- El 409 de horario compara 4 campos: laboratorio + máquina + fecha + hora.
- Laravel con JWT es dueño de la tabla; Node solo la lee para GraphQL.
