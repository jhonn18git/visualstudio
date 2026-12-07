# 14 · Envío y entrega de encomiendas

[← Índice](../README.md) · Enunciado: [`ENUNCIADO.pdf`](ENUNCIADO.pdf)

El **agencia origen** (Forms) verifica en el **SEGIP** (SOAP) y registra la **encomienda** en la **Central** (REST Laravel + JWT). El **agencia destino** consulta por **GraphQL** (Node) y registra el cambio de estado por **socket TCP** (Java). El **destinatario** consulta en la **web** (GraphQL).

## Componentes

| Carpeta | Qué es | Cómo se corre | Puerto |
|---|---|---|---|
| `Segip` | Servicio SOAP de SEGIP (C# ASMX) | Visual Studio → `Segip.sln` → `Ctrl + F5` | 51305 |
| `CentralRest` | REST `encomiendas` en Laravel + JWT | VS Code → `php artisan serve` | 8000 |
| `CentralGraphql` | GraphQL en Node (misma base) | VS Code → `npm run dev` | 4000 |
| `ServidorSocket` | Servidor de sockets TCP (Java + JDBC) que cambia el estado | NetBeans → `F6` | 5000 |
| `AgenciaDestino` | Agencia de destino: consulta la encomienda por GraphQL y registra la entrega por socket | NetBeans → `F6` (se escribe en la ventana Output) | — |
| `AgenciaOrigen` | Agencia de origen: login, verifica el CI del destinatario, registra y anula envíos | Visual Studio → `AgenciaOrigen.sln` → `F5` | — |
| `Web` | Página del destinatario (consulta por CI con GraphQL) | Doble clic en `index.html` | — |

Base de datos compartida: **`bd_encomiendas`** (MySQL de XAMPP, `root` sin clave).

## Levantar todo (en este orden)

1. XAMPP → *Start* en **MySQL** y **Apache** → `http://localhost/phpmyadmin` → *Nueva* → **`bd_encomiendas`**.
2. Descomprimir `14-encomiendas.zip`: clic derecho → *Extraer todo* → escribir `C:\examen` → *Extraer*. Queda `C:\examen\14-encomiendas` con todo listo (`vendor`, `node_modules`, `.env` y el jar de MySQL).
3. VS Code → *File → Open Folder* → `C:\examen\14-encomiendas` → *Terminal → New Terminal* (cada servidor en su propia terminal, con el botón **+**):
   - `cd CentralRest` → `php artisan migrate:fresh --seed` → `php artisan serve`
   - Otra terminal: `cd CentralGraphql` → `npm run dev`
4. Visual Studio: abrir `Segip\Segip.sln` → `Ctrl + F5` → `http://localhost:51305/Segip.asmx`
5. NetBeans: *File → Open Project* → `ServidorSocket` → `F6`.
6. NetBeans: abrir `AgenciaDestino` → `F6` → se responde en la ventana *Output*.
7. Visual Studio (otra ventana): `AgenciaOrigen\AgenciaOrigen.sln` → `F5`.
8. Navegador: doble clic en `Web\index.html`.

> Los proyectos de NetBeans ya traen `build.xml`, `nbproject` (con `build-impl.xml`) y `lib` con el jar de MySQL: solo *Open Project*. Si sale “Resolve problems”, clic en *Resolve* y elige tu JDK.

## Datos de prueba

Usuario: **agencia@copacabana.bo** / **123456** (Agencia Sucre).

Reglas: peso de 0.1 a 30 kg (422), costo = peso × tarifa (sobre 5, paquete 8, caja 10 Bs/kg).

SEGIP (`verificarCI`): `1234567` Juan Perez Mamani, `7654321` Maria Lopez Quispe, `5555555` Carlos Rojas Flores, `4433221` Ana Vargas Soto, `8888888` Luis Choque Condori.

Registros iniciales (seeder):

| codigo | ci | destinatario | destino | tipo | peso | costo | estado |
|---|---|---|---|---|---|---|---|
| ENC-000001 | 1234567 | Juan Perez Mamani | La Paz | paquete | 2.5 | 20 | en_camino |
| ENC-000002 | 7654321 | Maria Lopez Quispe | Cochabamba | caja | 10 | 100 | entregada |
| ENC-000003 | 1234567 | Juan Perez Mamani | Santa Cruz | sobre | 0.5 | 2.5 | anulada |
| ENC-000004 | 5555555 | Carlos Rojas Flores | Potosi | caja | 4 | 40 | en_camino |

## Pruebas

| Caso | Dónde | Resultado |
|---|---|---|
| Caja de 3 kg para 4433221 | Agencia origen | 201, costo 30 |
| Peso 50 kg | Agencia origen | 422 |
| ENC-000001 en agencia Potosí | Agencia destino | RECHAZADO: otra ciudad |
| ENC-000001 en La Paz | Agencia destino | Entregada |
| CI 1234567 | Web (GraphQL) | Sus encomiendas |

## Contratos

**SOAP** `http://localhost:51305/Segip.asmx`: `bool verificarCI(string ci)` y `string obtenerNombre(string ci)` (Fault si no existe).

**REST** `http://localhost:8000/api`:

| Método y ruta | Token | Respuestas |
|---|---|---|
| `POST /login` | no | 200 `{token}` · 401 |
| `GET /encomiendas?ci=` | no | 200 lista |
| `GET /encomiendas/{codigo}` | no | 200 · 404 |
| `POST /encomiendas` | sí | 201 · 409 · 422 · 401 |
| `DELETE /encomiendas/{codigo}` (anula) | sí | 200 · 409 · 404 |

**GraphQL** `http://localhost:4000/graphql`:

```graphql
{ encomienda(codigo: "ENC-000001") { codigo ci destino tipo peso costo estado } }
{ encomiendas(ci: "1234567") { codigo estado } }
```

**Socket TCP** `localhost:5000`: envía `ENTREGAR|codigo|ci|destino` → responde `OK|...` o `ERROR|motivo`. Cambia el estado de **en_camino** a **entregada**.

## Para defender

- El Forms consume el SOAP con una **referencia de servicio** (`srSegip`), igual que en el repo del Inge (`srOperaciones`): `srSegip.SegipSoapClient cliente = new srSegip.SegipSoapClient();`. Si cambia el puerto: clic derecho en *Connected Services → srSegip → Actualizar referencia de servicio*.
- El costo depende de dos campos (peso × tarifa del tipo): lo calcula la Central.
- La persona verificada es el destinatario: es quien recoge con su CI.
- GraphQL en Node lee la tabla creada por la migración de Laravel.
