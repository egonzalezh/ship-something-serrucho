# El serrucho por consumo

Una página web donde una mesa anota qué consumió cada persona y ve cuánto paga cada quien, con ITBIS y propina. Es una variante de El serrucho: en vez de dividir la cuenta en partes iguales, cada quien paga lo suyo.

**Enlace publicado:** https://egonzalezh.github.io/ship-something-serrucho/

Toda la aplicación está en [`index.html`](index.html): una sola página estática, sin servidor, sin base de datos y sin claves. No guarda nada; al recargar, la cuenta empieza vacía.

---

## Spec v0.1

### 1. Objetivo

Que un grupo que comió junto sepa, en menos de dos minutos, cuánto paga cada persona según lo que consumió, sin hacer cuentas a mano.

### 2. Audiencia

- **Quién:** la persona del grupo que tiene la cuenta en la mano.
- **Dónde:** en la mesa, desde su teléfono, al momento de pagar.
- **Qué sabe:** usar WhatsApp y una calculadora. No tiene que saber cómo se calcula el ITBIS.

### 3. Flujo principal

1. Abre el enlace en su teléfono.
2. Elige si los precios del menú ya incluyen ITBIS o no.
3. Escribe un consumo: qué fue, cuánto costó y quién lo consumió.
4. Toca "Agregar". El consumo aparece en la lista y el total de esa persona se actualiza.
5. Repite los pasos 3 y 4 con cada línea de la cuenta.
6. Si el restaurante cobra propina, marca "Sumar 10% de propina".
7. Lee cuánto paga cada persona y el total de la mesa.

### 4. Requisitos

#### Lo que hace

- **R1.** Agregar un consumo con tres datos: nombre del consumo, precio y persona.
- **R2.** Para la persona, elegir una que ya se escribió o escribir una nueva.
- **R3.** Cambiar la persona de un consumo ya agregado, desde la lista y sin eliminarlo: se elige otra persona o se escribe una nueva. Una persona que se queda sin consumos deja de mostrarse.
- **R4.** Elegir una vez, para toda la cuenta, cómo vienen los precios del menú: "No incluyen ITBIS" o "Ya incluyen ITBIS". Empieza en "No incluyen ITBIS".
- **R5.** Marcar o desmarcar "Sumar 10% de propina". Empieza desmarcada.
- **R6.** Mostrar una tarjeta por persona con sus consumos, el subtotal sin ITBIS, el ITBIS, la propina si está marcada y el total a pagar.
- **R7.** Mostrar el total de la mesa: la suma de lo que paga cada persona.
- **R8.** Eliminar un consumo de la lista.
- **R9.** Recalcular todos los totales al instante cuando cambia un consumo, su persona, la opción de ITBIS o la propina.

#### Reglas de cálculo

El ITBIS es 18% y la propina es 10%. Los dos se calculan sobre el subtotal sin ITBIS.

| Dato | Si los precios no incluyen ITBIS | Si los precios ya incluyen ITBIS |
|---|---|---|
| Subtotal sin ITBIS de un consumo | El precio escrito | El precio escrito ÷ 1.18 |
| ITBIS | Subtotal × 0.18 | Subtotal × 0.18 |
| Propina, si está marcada | Subtotal × 0.10 | Subtotal × 0.10 |
| Total de la persona | Subtotal + ITBIS + propina | Subtotal + ITBIS + propina |

- El total de cada persona se redondea a dos decimales, y solo al mostrarlo.
- Los montos se muestran en pesos dominicanos con separador de miles, así: RD$1,239.00.

Tasas: ITBIS de 18% según PwC Tax Summaries, revisado el 25 de agosto de 2026. Propina legal de 10% sobre el consumo sin ITBIS según Hacecuentas.

#### Datos que se validan

- El precio es un número mayor que cero. Con precio vacío, cero, negativo o con letras, el consumo no se agrega y aparece el mensaje "Escribe un precio mayor que cero".
- El nombre del consumo y la persona son obligatorios. Si falta uno, el consumo no se agrega y aparece el mensaje "Completa el consumo y la persona".
- "Ana", "ana" y " Ana " son la misma persona.

#### Cómo se ve y se usa

- Se usa con una mano en un teléfono: una sola columna, botones grandes y teclado numérico para el precio.
- Todo el texto está en español.
- Sin consumos, la pantalla muestra "Agrega el primer consumo" y el total de la mesa en RD$0.00.

#### Estilo visual

Usa los mismos estilos de El serrucho actual, para que los dos productos se vean como uno solo.

| Elemento | Estilo |
|---|---|
| Fondo de la página | #f6f4ef |
| Texto | #1b1b1f; el texto secundario, en #5d6070 |
| Color de acento | Verde #0b7a4b, en el botón principal |
| Tipografía | La del sistema: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif |
| Ancho | Una columna centrada de 420 px como máximo, con 16 px de margen a los lados |
| Título | "El serrucho" en 1.75rem, con una línea de descripción debajo en #5d6070 |
| Tarjetas | Fondo blanco, borde de 1 px en #d9d6cd, esquinas de 14 px y 16 px de relleno |
| Campos | Borde de 1 px en #d9d6cd, esquinas de 10 px, 12 px de relleno y texto de 1.25rem |
| Botón principal | Ancho completo, fondo #0b7a4b, texto blanco en negrita y esquinas de 12 px. Deshabilitado: fondo #b9c2bd |
| Total a pagar de cada persona | Recuadro con fondo #eef6f1 y esquinas de 12 px, con una etiqueta pequeña en #5d6070 y el monto en 2rem y negrita |

#### Restricciones

- **Entregable:** página web estática, en un solo archivo index.html.
- **Acceso:** enlace público. Se abre sin cuenta y sin instalar nada.
- **Memoria:** no guarda nada. Al recargar la página, la cuenta empieza vacía.
- **Conexiones:** ninguna. No usa servidor, base de datos ni claves.

### 5. No entra en la v0.1

- Un consumo compartido entre varias personas. Por ahora se anota dividido a mano: media pizza a cada quien.
- Editar el nombre o el precio de un consumo ya agregado. Se elimina y se agrega de nuevo.
- Guardar la cuenta o recuperarla después.
- Enviar el resultado por WhatsApp.
- Pagos, cuentas de usuario, otras monedas y otros porcentajes de impuesto o de propina.
- Se simula en la v0.1: nada. Todo lo que muestra es un cálculo real.

### 6. Definition of Done

La v0.1 está lista cuando los cinco casos dan el resultado esperado. Los montos están en pesos dominicanos.

| Caso | Precios del menú | Propina | Consumos | Resultado esperado |
|---|---|---|---|---|
| 1 | No incluyen ITBIS | No | Ana: pizza 500. Luis: hamburguesa 450 y refresco 100 | Ana paga 590.00, Luis paga 649.00, la mesa paga 1,239.00 |
| 2 | No incluyen ITBIS | Sí | Los del caso 1 | Ana 640.00, Luis 704.00, mesa 1,344.00 |
| 3 | Ya incluyen ITBIS | No | Ana: pizza 590. Luis: hamburguesa 531 y refresco 118 | Ana 590.00, Luis 649.00, mesa 1,239.00 |
| 4 | Ya incluyen ITBIS | Sí | Los del caso 3 | Ana 640.00, Luis 704.00, mesa 1,344.00 |
| 5 | Ya incluyen ITBIS | Sí | Ana: café 100 | Ana 108.47 |

Casos borde y condiciones de uso:

- [ ] Con precio vacío, 0, -50 o "abc", el consumo no se agrega y aparece el mensaje.
- [ ] Sin nombre del consumo o sin persona, el consumo no se agrega y aparece el mensaje.
- [ ] Al escribir "ana" después de "Ana", el consumo se suma a la misma tarjeta.
- [ ] En el caso 1, al cambiar el refresco de Luis a Ana sin eliminarlo, Ana pasa a pagar 708.00 y Luis 531.00. La mesa sigue en 1,239.00.
- [ ] En el caso 1, al eliminar el refresco, Luis pasa a pagar 531.00 y la mesa 1,121.00.
- [ ] En el caso 1, al cambiar a "Ya incluyen ITBIS", Ana pasa a pagar 500.00, Luis 550.00 y la mesa 1,050.00.
- [ ] Se ve con los colores, las tarjetas y el botón de El serrucho actual.
- [ ] Se usa en un teléfono sin hacer zoom.
- [ ] El enlace público abre en un teléfono que no es el tuyo.

### 7. Repositorio de Git y GitHub

El producto vive en un repositorio de Git que se sube a GitHub.

- **Repositorio:** ship-something-serrucho, público (la spec lo llamaba serrucho-por-consumo).
- **Archivos:** index.html en la raíz, con toda la aplicación, y README.md con qué es el producto, el enlace publicado y esta spec.
- **Nunca se sube:** claves, contraseñas ni datos personales. Esta versión no usa ninguno.
- **Publicación:** desde la rama main, con GitHub Pages.

El historial tiene al menos cuatro puntos de guardado, cada uno con una nota que dice qué cambió:

| Punto | Qué contiene | Nota |
|---|---|---|
| 1 | El README con la spec | Agrega el README con la spec |
| 2 | Agregar consumos y ver el total por persona, sin impuestos | Primera versión: consumos y total por persona |
| 3 | La opción de ITBIS incluido o no incluido | Agrega el ITBIS incluido o no incluido |
| 4 | La propina del 10% | Agrega la propina del 10% |

La práctica está completa cuando:

- [ ] El repositorio es público y su historial muestra los cuatro puntos con sus notas.
- [ ] El enlace publicado abre la aplicación en un teléfono.
- [ ] El README tiene el enlace publicado.
