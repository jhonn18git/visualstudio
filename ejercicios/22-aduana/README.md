# 22 · Declaraciones de importación en frontera (SIN + Aduana)

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **agencia despachante** (Forms) verifica en el **SIN** (SOAP) y registra la **declaración** en la **Central** (REST Laravel + JWT). El **frontera** consulta por **GraphQL** (Node) y registra el cambio de estado por **socket TCP** (Java). El **empresa** consulta en la **web** (GraphQL).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Sin` | Servicio SOAP de SIN (C# ASMX) | Visual Studio → `Sin.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `declaraciones` en Laravel + JWT | VS Code → `php artisan serve` | 8000 |
| `CentralGraphql` | GraphQL en Node (misma base) | VS Code → `npm run dev` | 4000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `ControlFrontera` | Frontera: consulta la declaración por GraphQL y registra la liberación por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `AgenciaDespachante` | Agencia: login, verifica el NIT en el SIN, registra y anula declaraciones | Visual Studio → `AgenciaDespachante.sln` → `F5` | — |
| `Web` | Página de la empresa (consulta por NIT con GraphQL) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_aduana`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_aduana`**.
2. Descomprimir `22-aduana.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\22-aduana` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\22-aduana` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralGraphql` → `npm run dev`
4. Visual Studio: abrir `Sin\Sin.sln` → `Ctrl + F5` → `http://localhost:51305/Sin.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `ControlFrontera` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `AgenciaDespachante\AgenciaDespachante.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **despachante@aduana.gob.bo** / **123456** (Agencia Despachante Sucre).

Reglas: valor de 1 a 500000 (422), tributo = valor × tasa (electrónicos 20%, ropa 15%, alimentos 5%, maquinaria 10%), máximo 3 declaraciones pendientes por NIT (409).

SIN (`verificarNit`): `1020304050` Importadora Andina SRL, `2030405060` Comercial Sucre SA, `3040506070` Distribuidora Chuquisaca, `4050607080` Ferreteria El Constructor, `5060708090` Textiles Bolivia SRL (**no habilitado**).

Registros iniciales (seeder):

| codigo | nit | empresa | aduana | mercaderia | valor | tributo | estado |
|---|---|---|---|---|---|---|---|
| DUI-000001 | 1020304050 | Importadora Andina SRL | Tambo Quemado | electronicos | 50000 | 10000 | registrada |
| DUI-000002 | 2030405060 | Comercial Sucre SA | Desaguadero | ropa | 20000 | 3000 | liberada |
| DUI-000003 | 1020304050 | Importadora Andina SRL | Yacuiba | alimentos | 8000 | 400 | anulada |
| DUI-000004 | 3040506070 | Distribuidora Chuquisaca | Puerto Suarez | maquinaria | 100000 | 10000 | registrada |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| NIT 5060708090 (inactivo) | Agencia → Verificar | No deja registrar |
| Maquinaria Bs 30000 | Agencia | 201, tributo 3000 |
| Cuarta declaración pendiente | Agencia | 409 |
| DUI-000001 en Yacuiba | Frontera | Otra aduana |
| DUI-000001 en Tambo Quemado | Frontera | Mercadería liberada |

## Contratos

**SOAP** `http://localhost:51305/Sin.asmx`: `bool verificarNit(string nit)` y `string obtenerRazonSocial(string nit)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /declaraciones?nit=` | no | 200 lista |
| `GET /declaraciones/{codigo}` | no | 200 · 404 |
| `POST /declaraciones` | sí | 201 · 409 · 422 · 401 |
| `DELETE /declaraciones/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ declaracion(codigo: "DUI-000001") { codigo nit aduana mercaderia valor tributo estado } }
{ declaraciones(nit: "1020304050") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `LIBERAR|codigo|nit|aduana` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **registrada** a **liberada**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSin`), igual que en el repo del Inge (`srOperaciones`): `srSin.SinSoapClient cliente = new srSin.SinSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSin → Actualizar referencia de servicio*.
- El SOAP es del SIN y verifica NIT (no CI): la “persona” puede ser una empresa.
- El tributo es valor × tasa: la misma fórmula cantidad × precio con decimales.
