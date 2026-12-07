# 07 · Recetas médicas en línea (examen del semestre anterior, con JWT)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

Examen tal cual, con login JWT para el médico. El **médico** (Forms) verifica el CI del paciente en el **SEGIP** (SOAP) y emite la receta en la **Central** (REST Laravel + JWT). La **farmacia** valida la receta por **GraphQL** (Node) y registra la venta por **socket TCP** (Java); una receta vence a los **30 días**. El **paciente** consulta en la **web** (REST).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `recetas` en Laravel + JWT | VS Code → `php artisan serve` | 8000 |
| `CentralGraphql` | GraphQL en Node (misma base) | VS Code → `npm run dev` | 4000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `Farmacia` | Farmacia: valida la receta por GraphQL y registra la venta por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `Medico` | Médico: login, verifica el CI en el SEGIP y emite recetas | Visual Studio → `Medico.sln` → `F5` | — |
| `Web` | Página del paciente (consulta por CI con REST) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_recetas`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_recetas`**.
2. Descomprimir `07-recetas.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\07-recetas` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\07-recetas` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralGraphql` → `npm run dev`
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `Farmacia` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `Medico\Medico.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **medico@salud.bo** / **123456** (Dr. Pedro Rios).

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores, `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | paciente | fecha | diagnostico | medicamentos | medico | estado |
|---|---|---|---|---|---|---|---|
| REC-000001 | 1234567 | Juan Perez Mamani | hoy -2 | Infeccion de garganta | Amoxicilina 500 mg c/8h por 7 dias | Dr. Pedro Rios | emitida |
| REC-000002 | 7654321 | Maria Lopez Quispe | hoy -5 | Gastritis | Omeprazol 20 mg c/24h | Dr. Pedro Rios | vendida |
| REC-000003 | 1234567 | Juan Perez Mamani | hoy -45 | Dolor de espalda | Ibuprofeno 400 mg c/8h | Dra. Ana Soliz | emitida |
| REC-000004 | 5555555 | Carlos Rojas Flores | hoy -1 | Dolor de muela | Diclofenaco 50 mg c/12h | Dra. Ana Soliz | emitida |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| CI 9999999 | Médico → Verificar | No deja emitir |
| Emitir sin login | Médico | "Primero inicie sesion" (401) |
| Receta nueva para 4433221 | Médico | 201 |
| REC-000003 (de hace 45 días) | Farmacia | RECHAZADO: vencida |
| REC-000001 con 1234567 | Farmacia | Venta registrada |
| REC-000001 otra vez | Farmacia | Ya fue utilizada |
| CI 1234567 | Web | Sus recetas |

## Contratos

**SOAP** `http://localhost:51305/Segip.asmx`: `bool verificarCI(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /recetas?ci=` | no | 200 lista |
| `GET /recetas/{codigo}` | no | 200 · 404 |
| `POST /recetas` | sí | 201 · 409 · 422 · 401 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ receta(codigo: "REC-000001") { codigo ci fecha diagnostico medicamentos medico estado } }
{ recetas(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `VENDER|codigo|ci` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **emitida** a **vendida**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- "Vencida" no se guarda: se calcula (fecha + 30 días < hoy) en la farmacia y otra vez en el servidor de sockets.
- El médico necesita token: el JWT identifica a quien emite (401 sin token).
- Mismo esquema que multas; cambia el recurso, el estado final (vendida) y la regla de vencimiento.
