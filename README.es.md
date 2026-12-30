<div align="center">

<img src="images/logo.svg" width="96" alt="Logo de Folio">

# Folio

**¿El ERP dice lo mismo que ARCA?**

Folio lee las facturas de proveedores, las controla contra ARCA<br>y muestra con exactitud en qué difiere el sistema contable.

[Demo](#demo) · [Funciones](#funciones) · [Cómo funciona](#cómo-funciona) · [Arquitectura](#arquitectura) · [Decisiones técnicas](#decisiones-técnicas)

<img src="https://img.shields.io/badge/estado-en_producción-2ea44f" alt="estado: en producción"> <img src="https://img.shields.io/badge/acceso_al_ERP-solo_lectura-c62a3a" alt="acceso al ERP: solo lectura"> <img src="https://img.shields.io/badge/código-privado-555555" alt="código: privado">

<img src="https://img.shields.io/badge/React-TypeScript-a3142d?logo=react&logoColor=white" alt="React: TypeScript"> <img src="https://img.shields.io/badge/Node.js-Express-a3142d?logo=nodedotjs&logoColor=white" alt="Node.js: Express"> <img src="https://img.shields.io/badge/PostgreSQL-Drizzle_ORM-a3142d?logo=postgresql&logoColor=white" alt="PostgreSQL: Drizzle ORM"> <img src="https://img.shields.io/badge/Python-PDF_worker-a3142d?logo=python&logoColor=white" alt="Python: PDF worker">

[English](README.md) | **Español**

</div>

## Demo

https://github.com/user-attachments/assets/9e753f75-f946-41a2-8bd8-11d1719b051f

> [!NOTE]
> Este repositorio es una vitrina: el código fuente es privado. Las pantallas son del sistema real con datos ficticios: todas las empresas, proveedores, CUIT y facturas son inventados, y los registros de ARCA y del ERP se cargaron para la demo. Algunas esperas están acortadas.

## Por qué Folio

Una factura de proveedor vive en tres lugares: el PDF que llega, los registros de ARCA y el ERP donde alguien la carga. Cuando no coinciden, la diferencia suele aparecer tarde, y encontrarla obliga a comparar planillas renglón por renglón.

Folio pone los tres lado a lado y responde lo que contabilidad necesita saber: **qué falta, qué está mal y por qué.**

## Funciones

- **Del PDF al dato.** Se suben varias facturas juntas. Folio reconoce al proveedor por el QR de ARCA y extrae los importes.
- **Controlada antes de aprobarse.** Número, fecha, total y CAE se comparan con el QR y con los registros de ARCA.
- **Conciliación en un clic.** ARCA y las compras del ERP se cruzan factura por factura, y las diferencias se ordenan por prioridad.
- **La causa, no solo la diferencia.** «Cargaron el importe del IVA en la percepción» sirve más que «el total difiere en $60.657,51».
- **Proveedores nuevos con IA.** Para un proveedor con formato propio, la IA propone un lector a partir de PDF de muestra. Esta parte no está en el video.
- **Listo para el ERP.** Las facturas aprobadas forman un lote y un Excel para importar.

| La factura junto a su original | Conciliación |
|:---:|:---:|
| ![Datos extraídos junto al PDF original](images/invoice.jpg) | ![Diferencias ordenadas por prioridad](images/reconciliation.jpg) |
| **El error y su causa** | **Lote para el ERP** |
| ![Una diferencia explicada](images/difference.jpg) | ![Lote de facturas aprobadas](images/batch.jpg) |

## Cómo funciona

1. **Recepción.** Las facturas llegan como PDF o por mail.
2. **Lectura.** El worker decodifica el QR y extrae los importes.
3. **Control.** Cada factura se compara con los registros de ARCA. Una persona la aprueba.
4. **Conciliación.** Se cruzan ARCA, el ERP y Folio, y cada diferencia recibe un tipo, una prioridad y una explicación.
5. **Carga.** Las facturas aprobadas se exportan en un lote. Después, Folio confirma en el ERP que estén realmente cargadas.

## Arquitectura

```mermaid
flowchart LR
  U["Navegador<br/>React"] --> A["API<br/>Node.js + Express"]
  A --> D[("PostgreSQL<br/>datos · cola")]
  W["Worker<br/>Python"] --> D
  E["ERP"] -- solo lectura --> A
  T["Registros de ARCA"] --> W
```

La API es dueña de las reglas de negocio, los permisos, la auditoría y el esquema de la base. El worker lee los documentos. Solo se comunican por la base de datos.

## Decisiones técnicas

| Decisión | Por qué |
|---|---|
| **La IA escribe el lector, no la lectura** | Se usa una vez por proveedor, para proponer una plantilla. Desde ahí, cada factura la lee código determinístico: mismo PDF, mismo resultado y sin costo por documento. |
| **Decide la cuenta** | Una plantilla se acepta solo si neto + IVA + exento + percepciones da el total en todas las muestras, con un mínimo de tres. Si no cierra, el diagnóstico vuelve a la IA para que la corrija. |
| **La conciliación es una función pura** | Sin base de datos ni reloj adentro, y con los importes comparados en centavos. La misma entrada da siempre el mismo resultado, y se prueba contra casos de referencia. |
| **Folio nunca escribe en el ERP** | Lee con un usuario de solo lectura y entrega un archivo. El sistema contable queda bajo el control de su equipo. |
| **La cola de trabajos vive en PostgreSQL** | `FOR UPDATE SKIP LOCKED` sobre una tabla común que entienden Node.js y Python, con reintentos e historial y sin otro servicio que mantener. |

## Autor

Diseñado y desarrollado por **Jesús Verdini**, Technical Product Manager y Product Engineer. También: [Talento](https://github.com/pipo508/talento-showcase/blob/main/README.es.md), plataforma de reclutamiento con IA.

[Perfil de GitHub](https://github.com/pipo508)

<sub>© 2026. Todos los derechos reservados. No se otorga licencia para copiar ni reutilizar el contenido de este repositorio. Folio no está afiliado a ARCA.</sub>
