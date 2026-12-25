<img src="img/portada.webp" width="100%" alt="El Mezquite">

# El Mezquite

Del celular del cliente a la cocina, sin perder un pedido. La página y el punto de venta de una cocina de hamburguesas norteñas en Linares, Nuevo León.

<a href="https://mezquite.getkodiak.dev"><img src="img/b-probar.png" height="46" alt="Probarlo en vivo"></a> &nbsp; <a href="https://getkodiak.dev/proyectos/el-mezquite"><img src="img/b-explicacion.png" height="46" alt="Ver pantalla por pantalla"></a>

<img src="img/en-uso.webp" width="100%" alt="Video corto de El Mezquite en uso">

## El problema

Los pedidos llegaban por varios lados, y cobrar, cocinar, repartir y cuadrar la caja eran tareas separadas.

## Lo que hicimos

Un solo sistema con dos caras: la página donde el cliente pide y el punto de venta donde el equipo cobra, prepara, entrega y cierra la caja. Un pedido hecho en el celular aparece solo en la cocina.

## Pantalla por pantalla

### Para quien pide y para el equipo

<table>
<tr>
<td valign="top" width="50%"><img src="img/menu.webp" alt="Pide desde su celular"><br><b>Pide desde su celular</b><br>Con extras y salsas. Lo agotado no se puede pedir.</td>
<td valign="top" width="50%"><img src="img/ordenes.webp" alt="Órdenes en vivo"><br><b>Órdenes en vivo</b><br>Cada pedido entra con sus datos y su pago.</td>
</tr>
<tr>
<td valign="top" width="50%"><img src="img/cocina.webp" alt="Pantalla de cocina"><br><b>Pantalla de cocina</b><br>Lo nuevo, lo que se prepara y lo que ya está.</td>
<td valign="top" width="50%"><img src="img/reparto.webp" alt="Vista del repartidor"><br><b>Vista del repartidor</b><br>La dirección, el teléfono y la ruta de cada entrega.</td>
</tr>
</table>

### Para el dueño

<table>
<tr>
<td valign="top" width="50%"><img src="img/inventario.webp" alt="Lo que se acabó"><br><b>Lo que se acabó</b><br>Apaga un platillo y deja de venderse en la página.</td>
<td valign="top" width="50%"><img src="img/reportes.webp" alt="Cómo va la venta"><br><b>Cómo va la venta</b><br>Lo vendido, lo más pedido y las horas con más gente.</td>
</tr>
</table>

Los nombres y las cantidades de las imágenes son de ejemplo.

## Arquitectura

```mermaid
flowchart LR
    C["Caja"] -- "crea pedido" --> DB[("Supabase · PostgreSQL")]
    DB -- "Realtime" --> K["Cocina (KDS)"]
    K -- "pedido listo" --> DB
    DB -- "Realtime" --> R["Repartidor"]
    R -- "entregado + efectivo" --> DB
    A["Admin menú"] --> DB
    DB --> W["Sitio público"]
```

## Tecnología

| Capa | Tecnología |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS, Framer Motion |
| Backend / Datos | Supabase (PostgreSQL, Auth, Realtime) |
| Despliegue | Vercel |
| Integraciones | Instagram feed, WhatsApp |

## Código

El código es privado por acuerdo con el cliente. Puedo enseñarlo funcionando en una llamada.

<details>
<summary><b>In English</b></summary>

<br>

Online ordering and real-time point of sale (cashier, kitchen, delivery) for a burger kitchen in northern Mexico. [Try it live](https://mezquite.getkodiak.dev). The source code is private under client agreement.

</details>

---

Hecho por [Alfonso Méndez](https://github.com/meyern01) en [Kodiak](https://getkodiak.dev). ¿Quieres algo así para tu negocio? Escribe a [contacto@getkodiak.dev](mailto:contacto@getkodiak.dev).
