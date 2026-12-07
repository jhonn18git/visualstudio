# Ejercicios SIS-258 · Variantes del examen final

Cada carpeta es un ejercicio **resuelto y probado**, con su `ENUNCIADO.pdf` (estilo Inge) y su `README.md` (cómo levantarlo, datos, pruebas, contratos y qué decir en la defensa).

Todos siguen el patrón del Inge: un actor en **Forms C#** verifica a la persona por **SOAP C# (ASMX)** y registra por **REST**; un operador consulta por **GraphQL** y cambia el estado por **socket TCP (Java)**; una **web** consulta. *"Para Soquets utilizar java / Para Rest Laravel / Para Grapql Node js"*.

| # | Ejercicio | SOAP (C#) | REST | GraphQL | Sockets | Web | Comando TCP |
|---|---|---|---|---|---|---|---|
| [01](01-pasajes/README.md) | Venta y control de pasajes interdepartamentales | SEGIP | Laravel + JWT | Node | Java | REST | ABORDAR |
| [02](02-bibliotecas/README.md) | **Práctica bibliotecas** tal cual el enunciado | Kardex (Java JAX-WS) | Node + JWT | Node | Java (servidor + arco) | GraphQL | SALIDA |
| [03](03-bibliotecas-laravel/README.md) | Bibliotecas con REST en Laravel | Kardex (C#) | Laravel + JWT | Node | Java (servidor + arco) | GraphQL | SALIDA |
| [04](04-gasolinera/README.md) | Control de venta de combustible (ANH) | ANH | Laravel + JWT | Node | Java | REST | DESPACHAR |
| [05](05-gasolinera-node/README.md) | Control de venta de combustible (ANH) · variante Node/Laravel | ANH | Node + JWT | Laravel | Java | GraphQL | DESPACHAR |
| [06](06-multas/README.md) | Gestión de multas de tránsito (examen del semestre anterior) | SEGIP | Laravel | Node | Java | REST | PAGAR |
| [07](07-recetas/README.md) | Recetas médicas en línea (examen del semestre anterior, con JWT) | SEGIP | Laravel + JWT | Node | Java | REST | VENDER |
| [08](08-central-pagos/README.md) | **Práctica central de pagos**: SOAP orquesta GraphQL + 2 REST | ServidorPagos (orquestador) | 2 Laravel + JWT (CESSA, ELAPAS) | Node (SEGIP) | — | — | — |
| [09](09-citas-medicas/README.md) | Fichas y citas médicas (todo en Node) | CNS | Node + JWT | Node | Java | GraphQL | ATENDER |
| [10](10-peaje/README.md) | Peajes de la ABC (todo en Laravel) | RUAT | Laravel + JWT | Laravel | Java | REST | PASAR |
| [11](11-entradas-eventos/README.md) | Venta y control de entradas a eventos | SEGIP | Laravel + JWT | Node | Java | GraphQL | INGRESAR |
| [12](12-hotel/README.md) | Reservas y check-in de hotel (REST y GraphQL en Node) | SEGIP | Node + JWT | Node | Java | REST | CHECKIN |
| [13](13-licencias/README.md) | Trámite y entrega de licencias de conducir | SEGIP | Node + JWT | Laravel | Java | REST | ENTREGAR |
| [14](14-encomiendas/README.md) | Envío y entrega de encomiendas | SEGIP | Laravel + JWT | Node | Java | GraphQL | ENTREGAR |
| [15](15-parqueo/README.md) | Control de ingreso y salida de un parqueo (todo en Node) | RUAT | Node + JWT | Node | Java | REST | SALIR |
| [16](16-mesas-examen/README.md) | Inscripción a mesas de examen (todo en Laravel) | Kardex | Laravel + JWT | Laravel | Java | GraphQL | RENDIR |
| [17](17-fichas-banco/README.md) | Fichas de atención en un banco (Laravel sin JWT) | SEGIP | Laravel | Node | Java | REST | LLAMAR |
| [18](18-garrafas-gas/README.md) | Venta y distribución de garrafas de GLP | SEGIP | Node + JWT | Laravel | Java | GraphQL | ENTREGAR |
| [19](19-laboratorio/README.md) | Reserva de máquinas en el laboratorio de computación | Kardex | Laravel + JWT | Node | Java | REST | USAR |
| [20](20-cine/README.md) | Venta de boletos de cine (REST y GraphQL en Node) | SEGIP | Node + JWT | Node | Java | GraphQL | INGRESAR |
| [21](21-certificados/README.md) | Certificados del SERECI (todo en Laravel) | SEGIP | Laravel + JWT | Laravel | Java | REST | ENTREGAR |
| [22](22-aduana/README.md) | Declaraciones de importación en frontera (SIN + Aduana) | SIN | Laravel + JWT | Node | Java | GraphQL | LIBERAR |
| [23](23-equipos-laboratorio/README.md) | Préstamo de equipos del laboratorio (lógica bibliotecas) | Kardex (C#) | Laravel + JWT | Node | Java | GraphQL | SALIDA |
| [24](24-alquiler-herramientas/README.md) | Alquiler de herramientas en ferretería (lógica bibliotecas) | SEGIP (Java JAX-WS) | Laravel + JWT | Node | Java | GraphQL | SALIDA |
| [25](25-implementos-deportivos/README.md) | Implementos deportivos del coliseo (lógica bibliotecas) | Kardex (C#) | Node + JWT | Node | Java | GraphQL | SALIDA |
| [26](26-alquiler-autos/README.md) | Alquiler de autos con tranca de salida (lógica bibliotecas) | Tránsito (C#) | Laravel + JWT | Node | Java | GraphQL | SALIDA |
| [27](27-equipos-medicos/README.md) | Equipos médicos de la CNS (lógica bibliotecas) | CNS (Java JAX-WS) | Node + JWT | Node | Java | GraphQL | SALIDA |
| [28](28-rmi-tours/README.md) | **RMI + todo**: tours (examen del 1er parcial del Inge + final) | Migración (C#) | Laravel + JWT | Node | Java · ABORDAR + RMI/TCP/UDP | GraphQL | ABORDAR |
| [29](29-rmi-pasajes-aereos/README.md) | **RMI + todo**: pasajes aéreos (tercera edad 20%) | SEGIP (C#) | Laravel + JWT | Node | Java · EMBARCAR + RMI/TCP/UDP | GraphQL | EMBARCAR |
| [30](30-rmi-entradas/README.md) | **RMI + todo**: entradas a concierto (solo mayores) | SEGIP (C#) | Laravel + JWT | Node | Java · INGRESAR + RMI/TCP/UDP | GraphQL | INGRESAR |

## Orden sugerido para estudiar

1. **01-pasajes** (el modelo del examen) → **04-gasolinera** (la variante que dio el Inge, Laravel REST + Node GraphQL).
2. **02** y **03** bibliotecas (la práctica, primero todo en Node y luego repartido).
3. **05-gasolinera-node** (lo mismo que 04 pero al revés: REST en Node, GraphQL en Laravel).
4. **06-multas** y **07-recetas** (exámenes de semestres anteriores).
5. **08-central-pagos** (SOAP como orquestador).
6. **09 a 12**: variantes con todo en un solo Node o un solo Laravel, precio calculado, límites por día, etc.
7. **23 a 27**: **la lógica de la práctica de bibliotecas** con otros temas (catálogo por GraphQL, préstamo y devolución por REST, control de salida por socket con `SALIDA|codigo|ci`, web con vencidos). Es lo más parecido a lo que puede tomar en el examen.
8. **28 a 30**: **RMI + todo el final**: compra en línea con cliente RMI → servidor RMI → TCP (validar) + Banco RMI → UDP (antifraude), que registra en la Central por REST + JWT y **anula** si el banco rechaza; además ventanilla Forms + SOAP, control por GraphQL + socket y web.
9. **13 a 22**: más variantes intercalando Node y Laravel (REST en Node + GraphQL en Laravel, Laravel sin JWT, Kardex y SIN como SOAP, reglas de 4 campos, tasas en %).

## Cómo usar un ejercicio

Cada carpeta tiene:
- `ENUNCIADO.pdf`: el examen, para leerlo primero.
- `README.md`: cómo levantarlo, datos de prueba, pruebas y qué decir en la defensa.
- `NN-nombre.zip`: el ejercicio **completo y listo para correr** (Laravel con `vendor` y `.env`, Node con `node_modules`, NetBeans con `nbproject` y el jar de MySQL, C# con su `.sln` y la referencia de servicio ya agregada).

1. Clic derecho en el zip → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\NN-nombre`.
2. Crear la base en phpMyAdmin (el nombre está en el README).
3. VS Code → *Open Folder* → `C:\examen\NN-nombre` → *Terminal → New Terminal* y seguir los comandos del README (`php artisan migrate:fresh --seed`, `php artisan serve`, `npm run dev`).
4. NetBeans → *Open Project* para los de Java; Visual Studio para el SOAP (`.sln`, `Ctrl + F5`) y el Forms (`.sln`, `F5`).

Van en zip porque `vendor` y `node_modules` son miles de archivos; comprimido cada ejercicio pesa entre 10 y 25 MB.

## En el examen: agregar la referencia de servicio (como en el repo del Inge)

Todos los Forms consumen el SOAP con una **referencia de servicio** (`srSegip`, `srKardex`, …), igual que `srOperaciones` en `tema7/10-05 SOAP/ClienteOperaciones`. En el examen la tienes que agregar tú:

1. Primero levanta el SOAP (Visual Studio `Ctrl + F5`, o NetBeans *Run* si es Java) y abre su URL en el navegador para ver que responde.
2. En el proyecto del Forms: clic derecho en **References** (o en el proyecto) → **Agregar** → **Referencia de servicio…**
3. **Dirección**: `http://localhost:51305/Segip.asmx` (C#) o `http://localhost:8086/Kardex?wsdl` (Java) → **Ir**.
4. **Espacio de nombres**: `srSegip` → **Aceptar**. Se crea la carpeta *Connected Services* y se llena el `App.config`.
5. En el código:

```csharp
srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();
bool existe = cliente.verificarCI(txtCi.Text);
string nombre = cliente.obtenerNombre(txtCi.Text);
```

En C# (ASMX) la clase se llama `<Servicio>SoapClient`; en Java (JAX-WS) se llama `<Servicio>Client`. Si cambias el puerto: clic derecho en la referencia → **Actualizar referencia de servicio**.

## Puertos que se repiten

| Servicio | Puerto |
|---|---|
| SOAP C# (Visual Studio) | 51305 |
| Laravel REST (y GraphQL de Laravel en `/api/graphql`) | 8000 (en 08: 8001 y 8002) |
| Node REST (o REST + GraphQL juntos) | 3000 |
| Node GraphQL solo | 4000 |
| Socket TCP Java | 5000 |
| SOAP Java (JAX-WS) | 8086 |
| RMI (Banco / central) | 1099 / 1100 |
| TCP / UDP en los de RMI | 5002 / 6789 |

## Reglas que se repiten (para el examen)

- **401** sin token, **404** no existe, **409** regla de negocio (repetido, límite, estado incorrecto), **422** dato inválido, **201** creado.
- El código lo genera la Central (`PREF-123456`), el estado inicial lo pone la Central, el precio/total lo calcula la Central.
- Anular = cambiar estado (no borrar); solo si está en el estado inicial.
- El socket valida todo de nuevo en el servidor (no confía en el cliente) y responde `OK|...` o `ERROR|motivo`.
- Un solo dueño de la tabla (migración de Laravel o `sync()` de Node); el otro solo la lee.
