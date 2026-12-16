# Cotizador — software, video y automatización con IA

<div align="center">

![Costa Rica](https://img.shields.io/badge/Costa%20Rica-2026-blue?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![Un solo archivo](https://img.shields.io/badge/un%20solo-index.html-informational?style=for-the-badge)

**Armá cotizaciones de software, video con IA y automatizaciones paso a paso, con la renta y la CCSS estimadas con las reglas de [CRTaxes](https://crtaxes.vercel.app/).**

[Abrir el cotizador](https://fabian7593.github.io/cotizador/) • [CRTaxes](https://crtaxes.vercel.app/) • [Reportar un error](../../issues)

</div>

![Cotizador, paso de módulos](docs/captura.png)

---

## Tabla de contenidos

- [Qué hace](#qué-hace)
- [Los 7 pasos](#los-7-pasos)
- [Renta y CCSS con las reglas de CRTaxes](#renta-y-ccss-con-las-reglas-de-crtaxes)
- [Guardar, abrir y privacidad](#guardar-abrir-y-privacidad)
- [Cómo se calcula el precio](#cómo-se-calcula-el-precio)
- [Usarlo y modificarlo](#usarlo-y-modificarlo)
- [Autor](#autor)
- [Licencia](#licencia)
- [Aviso](#aviso)

---

## Qué hace

- **Tres tipos de trabajo:** software (webs, sistemas, SaaS, agentes de IA), video con IA (tutoriales, redes, generativo y 3D) y automatización con IA (flujos, integraciones y agentes).
- **Paso a paso:** siete pasos que se abren y se cierran, con el total a la derecha actualizándose mientras elegís.
- **Horas editables donde las elegís:** cada módulo marcado trae su casilla de horas; las horas fijas (análisis, pruebas, entrega) se editan en una sola fila.
- **Base propia (Tenshi):** los módulos que ya existen en la base toman un porcentaje de las horas (50 % por defecto) y elegís cuánto del ahorro cobrar: nada, la mitad o todo. El cliente nunca ve el nombre de la base.
- **Infraestructura sin marcas:** cada servicio tiene un nombre genérico que podés renombrar (servidor, base de datos, correo, IA generativa…). Para cada uno elegís si lo paga el cliente directo o si se lo cobrás vos con tu margen, que también es editable.
- **Modelos de IA como infraestructura:** el gasto mensual del modelo se calcula según el nivel y el uso, igual que cualquier otro servicio.
- **Dos cotizaciones para el cliente:** una resumida y una detallada (módulo por módulo, con cronograma), lista para imprimir o guardar como PDF, o para copiar como texto.
- **Renta, CCSS y lo que te queda,** con las reglas de CRTaxes.
- **Modo claro y oscuro, escritorio y móvil.**

## Los 7 pasos

| Paso | Qué definís |
|---|---|
| 1. Tipo de proyecto | Plantilla (landing, sitio, app, SaaS, SaaS con IA, agente, móvil…) o tipo de video / automatización |
| 2. Módulos | Qué incluye, horas de cada módulo, base propia y módulos propios |
| 3. Inteligencia artificial | Funciones de IA del proyecto y sus horas |
| 4. Infraestructura | Servicios, quién los paga, tu margen y mantenimiento mensual |
| 5. Tarifa, colchón e IVA | Tarifa por hora (con un ayudante para calcularla), colchón de imprevistos, IVA o exportación exenta |
| 6. Forma de pago | Dos pagos, porcentajes, hitos, por módulos o cuotas; medios de pago y tus datos para recibirlos |
| 7. Cotización | Tu perfil, el contacto del cliente, el mensaje y la vista previa |

## Renta y CCSS con las reglas de CRTaxes

El panel **"Lo que te queda"** usa las mismas reglas que [CRTaxes](https://crtaxes.vercel.app/), la calculadora fiscal para trabajadores independientes en Costa Rica:

- Al abrir, el cotizador descarga las reglas vigentes desde `https://crtaxes.vercel.app/fiscal.config.json` (tramos de renta, categorías y bases mínimas de la CCSS, deducción del 25 %). Si las reglas cambian en CRTaxes, el cotizador las toma solo.
- Sin internet usa la última copia guardada en el navegador o, si no hay, la copia incluida en el archivo (reglas 2026.2). El indicador del panel dice cuál está usando.
- **Solo freelance** o **también en planilla:** con planilla, el salario usa primero el tramo exento y la renta del proyecto se calcula sobre lo que sigue.
- Se calcula lo que **este proyecto agrega** a tu renta y a tu CCSS del año, tomando en cuenta tus otros ingresos freelance.
- En modo **Empresa** se usan los tramos de persona jurídica.

Cómo usar las reglas desde otra app: [CRTaxes → Usar las reglas desde otra app](https://github.com/fabian7593/CRTaxes2026#usar-las-reglas-desde-otra-app).

## Guardar, abrir y privacidad

- **Guardar** y **Abrir** están en la barra de arriba (y en la barra inferior en el celular). Guardan la cotización completa en un archivo `.json` que podés abrir después para seguir donde quedaste.
- Atajos: **Ctrl+S** guarda y **Ctrl+O** abre.
- Un punto naranja en *Guardar* avisa que hay cambios sin guardar en el archivo.
- Tu perfil, tus datos de pago, el borrador y las cotizaciones guardadas se quedan **en tu navegador** (localStorage). Nada se envía a ningún servidor; lo único que el cotizador descarga son las reglas públicas de CRTaxes.

## Cómo se calcula el precio

```
horas = (módulos + funciones de IA + horas fijas) × (1 + colchón)
trabajo = horas × tarifa                (+ parte del ahorro de la base, si la cobrás)
subtotal = trabajo + herramientas + cuentas iniciales que administrás
total = subtotal + IVA 13 %             (0 % si es exportación de servicios)
mensual = mantenimiento + servicios que administrás × (1 + margen)
```

Los precios por módulo y los pagos del plan se reparten para que sumen exactamente el total.

## Usarlo y modificarlo

- **En línea:** https://fabian7593.github.io/cotizador/
- **Sin internet:** descargá `index.html` y abrilo en el navegador.
- **Modificarlo:** es un solo archivo sin dependencias ni compilación. El motor de cálculo está en `<script id="engine">` (sin DOM, se puede probar en Node), la interfaz en `<script id="ui">` y los eventos y la cotización en `<script id="events">`.
- **Publicación:** GitHub Pages desde la rama `main`, carpeta raíz.

## Autor

**Fabián Rosales**

- 🌐 GitHub: [@fabian7593](https://github.com/fabian7593)
- 💼 LinkedIn: [frosales-softdev](https://www.linkedin.com/in/frosales-softdev/)
- 📧 Email: fabian7593@gmail.com
- 📱 WhatsApp: +506 8346 1166

## Licencia

Este proyecto está bajo la Licencia MIT. Mirá el archivo [LICENSE](LICENSE).

## Aviso

La estimación de renta y CCSS es orientativa y no es asesoría fiscal. Confirmala con tu contador antes de tomar decisiones.
