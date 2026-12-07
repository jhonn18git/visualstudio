# 16 · Inscripción a mesas de examen (todo en Laravel)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **secretaría** (Forms) verifica en el **Kardex** (SOAP) y registra la **inscripción** en la **Central** (REST Laravel + JWT). El **control de aula** consulta por **GraphQL** (Laravel) y registra el cambio de estado por **socket TCP** (Java). El **estudiante** consulta en la **web** (GraphQL).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `KardexAcademico` | Servicio SOAP de Kardex (C# ASMX) | Visual Studio → `KardexAcademico.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `inscripciones` en Laravel + JWT + GraphQL | VS Code → `php artisan serve` | 8000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `ControlAula` | Aula: consulta la inscripción por GraphQL y registra la asistencia por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Secretaria` | Secretaría: login, verifica la matrícula en el Kardex, inscribe y retira | Visual Studio → `Secretaria.sln` → `F5` | — |
| `Web` | Página del estudiante (consulta por RU con GraphQL) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_mesas`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_mesas`**.
2. Descomprimir `16-mesas-examen.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\16-mesas-examen` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\16-mesas-examen` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
4. Visual Studio: abrir `KardexAcademico\KardexAcademico.sln` → `Ctrl + F5` → `http://localhost:51305/Kardex.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `ControlAula` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Secretaria\Secretaria.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **secretaria@tecnologia.edu.bo** / **123456** (Secretaria Tecnologia).

Reglas: un RU no se inscribe dos veces a la misma materia (409), máximo 3 mesas vigentes por estudiante (409).

Kardex (`verificarMatricula`): `1001` ANA FLORES ROJAS, `1002` PEDRO ROJAS PAZ, `1003` LUIS VARGAS CRUZ (**no habilitado**), `1004` CARLA MENDOZA SOTO, `1005` JORGE QUISPE MAMANI.

Registros iniciales (seeder):

| codigo | ru | estudiante | materia | fecha | aula | estado |
|---|---|---|---|---|---|---|
| MES-000001 | 1001 | ANA FLORES ROJAS | SIS-258 Sistemas Distribuidos | hoy 2 | Laboratorio | inscrito |
| MES-000002 | 1002 | PEDRO ROJAS PAZ | SIS-256 Redes | hoy -1 | Aula 1 | rindio |
| MES-000003 | 1001 | ANA FLORES ROJAS | MAT-251 Estadistica | hoy 3 | Aula 2 | retirado |
| MES-000004 | 1004 | CARLA MENDOZA SOTO | SIS-325 Bases de Datos II | hoy 2 | Aula 2 | inscrito |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| RU 1003 (no matriculado) | Secretaría → Verificar | No deja inscribir |
| Misma materia dos veces | Secretaría | 409 |
| Cuarta mesa | Secretaría | 409 |
| MES-000001 en aula de Redes | Control de aula | Otra materia |
| MES-000001 correcto | Control de aula | Asistencia registrada |

## Contratos

**SOAP** `http://localhost:51305/Kardex.asmx`: `bool verificarMatricula(string ru)` y `string nombreEstudiante(string ru)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /inscripciones?ru=` | no | 200 lista |
| `GET /inscripciones/{codigo}` | no | 200 · 404 |
| `POST /inscripciones` | sí | 201 · 409 · 422 · 401 |
| `DELETE /inscripciones/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:8000/api/graphql`:

```graphql
{ inscripcion(codigo: "MES-000001") { codigo ru materia fecha aula estado } }
{ inscripciones(ru: "1001") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `RENDIR|codigo|ru|materia` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **inscrito** a **rindio**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srKardex`), igual que en el repo del Inge (`srOperaciones`): `srKardex.KardexSoapClient cliente = new srKardex.KardexSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srKardex → Actualizar referencia de servicio*.
- Un solo Laravel con REST (`/api/inscripciones`) y GraphQL (`/api/graphql`, webonyx).
- El SOAP es el Kardex con bandera `Matriculado`.
- Dos 409 distintos: materia repetida y máximo de mesas.
