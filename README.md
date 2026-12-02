# Tarea 13 · ParguelaPlus

Antes de empezar dupliqué "real" como "real_antes_t13" en el gestor de bases de datos para tener copia.

## 1. Estructura y existencias

Activé el modo desarrollador y en los ajustes de Inventario marqué ubicaciones de almacenamiento, números de serie y lote, y variantes.

![Lista de almacenes](capturas/ej1_almacenes.png)

Cambié el nombre del almacén que ya estaba a Almacén central, manteniendo el código "WH" y la dirección de Rúa Venezuela. Luego añadí la dirección de entrega de Tienda Vigo en el contacto de ParguelaPlus y creé el almacén Tienda Vigo ("TIE").

![Configuración de Tienda Vigo](capturas/ej1_tienda_vigo.png)

En Tienda Vigo quité la opción de comprar para reabastecer y dejé marcado que se reabastezca desde Almacén central.

![Portátil con número de serie](capturas/ej1_portatil_serie.png)

En "HW-001" y "HW-002" puse el seguimiento por número de serie único y la facturación por cantidades entregadas.

El informe de stock estaba a 0 antes de empezar. Metí el inventario inicial en "WH/Stock" con el motivo "Inventario inicial 31/10/2026".

| Referencia | Producto | Cantidad | Números de serie |
| --- | --- | --- | --- |
| HW-001 | Portátil Pro 14" | 2 | HW001-0001, HW001-0002 |
| HW-002 | Portátil Básico 15" | 4 | HW002-0001 a HW002-0004 |
| HW-003 | Monitor 27" QHD | 2 | - |
| HW-004 | Teclado y ratón inalámbricos | 15 | - |
| HW-005 | Disco SSD 1 TB | 6 | - |
| HW-006 | Router wifi 6 profesional | 3 | - |
| ED-001 | Manual técnico "Redes para pymes" | 10 | - |

![Ajuste de inventario inicial](capturas/ej1_inventario_inicial.png)

El cable "HW-007" no se cuenta porque no lleva control de stock. Las licencias ("SW-001" y "SW-002") tampoco porque son servicios, no material físico.

## 2. Cobros y pagos

Todos los cobros y pagos de octubre van por el diario Banco de la tarea 11 con fecha 31/10/2026.

![Facturas de clientes](capturas/ej2_facturas_clientes.png)

Cobradas enteras "F2026-0101", "F2026-0102" y "F2026-0104". Las dos de noviembre ("F2026-0105" y "F2026-0106") siguen pendientes.

![Cobro parcial](capturas/ej2_cobro_parcial.png)

En "F2026-0103" (Ferretería O Castro) metí un cobro parcial de 150 € el 20/11/2026. Quedan 164,24 € sin pagar.

![Facturas de proveedores](capturas/ej2_facturas_proveedores.png)

Pagadas el 31/10/2026 las de Infodistribución, Licencias Atlántico, Telecomunicaciones Vigo y el alquiler. La de Marta Gómez ("MG-2026-041") la dejé sin pagar.

![Pago alquiler](capturas/ej2_pago_alquiler.png)

La del alquiler ("AL-2026-10") salió por 1.122 €, ya con los 209 € de retención de IRPF descontados.

## 3. Compra

![Pedido antes de facturar](capturas/ej3_pedido_antes.png)

Pedido "P00001" a Infodistribución Galicia por 3 portátiles "HW-001" a 640 € con IVA del 21 %, para Almacén central: Recepciones. Envié la solicitud y lo confirmé.

![Recepción](capturas/ej3_recepcion.png)

![Series en la recepción](capturas/ej3_recepcion_series.png)

En "WH/IN/00001" metí los números de serie "HW001-0003", "HW001-0004" y "HW001-0005" en "WH/Stock". Al validarla pasaron a quedar 5 unidades de "HW-001".

![Factura proveedor pagada](capturas/ej3_factura_proveedor_pagada.png)

Subí el PDF "factura_ID-78105.pdf" desde el pedido, comprobé la referencia "ID-78105", la fecha del 23/11/2026 y el total de 2.323,20 €. Después la confirmé y registré el pago.

![Pedido después de facturar](capturas/ej3_pedido_despues.png)

Aquí ya sale el pedido con las 3 recibidas y las 3 facturadas.

## 4. Venta y rastreabilidad

Hice el presupuesto y confirmé el pedido "S00001" para Distribuciones Atlántico con 3 unidades de "HW-001" a 899 € (3.263,37 € con IVA).

![Primera entrega](capturas/ej4_entrega_parcial_00001.png)

En "WH/OUT/00001" entregué 2 portátiles ("HW001-0001" y "HW001-0002") y creé entrega parcial para el tercero.

![Factura F2026-0107](capturas/ej4_factura_F2026-0107.png)

Al facturar desde el pedido solo cobró las 2 unidades ya entregadas: 2.175,58 € en "F2026-0107". La confirmé y marqué el cobro.

![Segunda entrega](capturas/ej4_entrega_final_00002.png)

Validé la entrega pendiente "WH/OUT/00002" con el portátil "HW001-0003".

![Factura F2026-0108](capturas/ej4_factura_F2026-0108.png)

Hice la segunda factura ("F2026-0108") por el portátil que faltaba, 1.087,79 €, y registré el cobro.

![Pedido con dos entregas](capturas/ej4_pedido_dos_entregas.png)

![Pedidos de venta](capturas/ej4_pedidos_estados.png)

El pedido ya aparece completamente entregado y facturado, con las dos entregas y las dos facturas enlazadas.

![Trazabilidad HW001-0001](capturas/ej4_trazabilidad_HW001-0001.png)

El "HW001-0001" viene del ajuste inicial y salió en "WH/OUT/00001".

![Trazabilidad HW001-0003](capturas/ej4_trazabilidad_HW001-0003.png)

El "HW001-0003" entró por compra en "WH/IN/00001" y salió en "WH/OUT/00002".

![Stock HW-001](capturas/ej4_stock_HW001_series.png)

Quedan 2 portátiles en "WH/Stock": "HW001-0004" y "HW001-0005".

## 5. Traslados

Hice un traslado interno de 8 unidades de "HW-004" desde "WH/Stock" a "TIE/Stock".

![Traslado parcial](capturas/ej5_traslado_parcial_00001.png)

En "WH/INT/00001" pasé 5 unidades y dejé entrega parcial para las otras 3.

![Traslado final](capturas/ej5_traslado_final_00002.png)

Luego validé "WH/INT/00002" con las 3 unidades que quedaban.

![Stock HW-004 por ubicación](capturas/ej5_stock_HW004_ubicaciones.png)

En el informe de stock quedan 7 en el almacén central y 8 en la tienda.

## 6. Variantes

![Atributo Tamaño](capturas/ej6_atributo_tamano.png)

Atributo Tamaño en modo Radio, creación instantánea y dos valores: 14" sin recargo y 15" con +3 €.

![Atributos Funda para portátil](capturas/ej6_producto_atributos.png)

Creé la Funda para portátil como bien almacenable en Periféricos, a 24,90 € con IVA del 21 %, proveedor Infodistribución Galicia a 14,50 € y con el atributo Tamaño. A las dos variantes les puse las referencias "FU-001-14" y "FU-001-15" con coste 14,50 € (quedan a 24,90 € y 27,90 €). También dejé el presupuesto en borrador para Academia Castelao con 6 de cada tamaño.

## 7. Copia final

"real_final_t13.zip", del 02/12/2026. Se entrega aparte en el aula virtual.

## 8. Incidencias

| Fecha | Síntoma | Causa | Solución |
| --- | --- | --- | --- |
| 02/12/2026 | La funda salió a 2.490 € y sin categoría. | Me equivoqué con la coma y no puse Periféricos al crearla. | Corregí el precio a 24,90 € y le puse la categoría Periféricos. |

## 9. Uso de IA

Usé ChatGPT como apoyo para dudas puntuales mientras iba haciendo los ejercicios: cómo enlazar el reabastecimiento de Tienda Vigo con el almacén central, cómo sacar la entrega parcial sin cerrar el albarán y cómo ajustar las referencias y costes en cada variante de la funda. También le pasé el borrador del README al final para repasar que no me dejaba ningún apartado del enunciado.
