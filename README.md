# 💶 Control de gastos

Subes los movimientos de tu banco y te dice **en qué se te va el dinero**: los clasifica solos por categorías, hace gráficos y te avisa cuando te pasas del presupuesto. Es un solo archivo HTML y **tus datos no salen de tu ordenador**.

## Qué hace

- **Importa el CSV de cualquier banco**: detecta solo el separador, las columnas de fecha, concepto e importe, y si el archivo viene en UTF-8 o en ANSI (como lo exportan muchos bancos españoles). Antes de importar te enseña cómo quedará.
- **No duplica**: si importas el mismo archivo dos veces, se salta los movimientos repetidos.
- **Clasifica sola** con reglas para comercios españoles (Mercadona, Glovo, Renfe, Spotify, Iberdrola, Bizum…).
- **Aprende**: si cambias la categoría de un movimiento, crea una regla y los movimientos parecidos se clasifican igual.
- **Resumen del mes**: ingresos, gastos, ahorro, gastos por categoría y gráfico de los últimos 6 meses.
- **Presupuesto por categoría**: avisa en amarillo al llegar al 80 % y en rojo al pasarte.
- Puedes añadir gastos a mano (por ejemplo, los que pagas en efectivo), exportar a Excel y hacer copias de seguridad.

## Uso

1. Descarga `index.html` y ábrelo en el navegador.
2. En la web o la app de tu banco, descarga los movimientos en **CSV**. Si solo te deja descargarlos en Excel, ábrelo y usa *Guardar como → CSV*.
3. En **Importar**, arrastra el archivo, comprueba las columnas y pulsa **Importar**.
4. En **Categorías y presupuesto**, pon cuánto quieres gastar como máximo en cada categoría.

Los Bizum y las transferencias no cuentan como gasto ni como ingreso, para que no se cuenten dos veces cuando pasas dinero entre tus cuentas.

## Licencia

MIT
