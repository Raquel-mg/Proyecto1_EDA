##### **Análisis Exploratorio de Datos - Análisis del comportamiento del consumidor**



**📌 1. Descripción**

Este proyecto tiene como objetivo realizar un análisis exploratorio de datos (EDA) sobre un conjunto de datos de ventas y del comportamiento del consumidor, con el fin de identificar patrones, tendencias y relaciones relevantes que ayuden a la toma de decisiones.



El análisis incluye la limpieza y transformación de los datos, análisis descriptivo, visualización mediante un dashboard y un informe explicativo de los resultados obtenidos.



📂 **2. Estructura del Proyecto**

├── raw/                # Datos crudos y procesados

├── EDA/                # Datos procesados, análisis descriptivo y dashboard

├── results/            # Principales conclusiones y resultados del análisis

├── README.md           # Descripción de los pasos seguidos



**🧹 3. Limpieza y transformación de datos**

\- Transformación de formato CSV a Excel

\- Comprensión general de los datos

\- Revisión de duplicados y valores nulos/vacíos

\- Conversión de tipos de datos: "Purchase Amount" a formato currency, USD

\- Normalización de los datos "Frequency of purchase" para eliminar duplicidades de frecuencia con distinto nombre (unificación de "Quarterly" y "Every 3 months, y "Bi-weekly" con "Fortnightly")

\- Normalización de nombres de columnas



**📊 4. Análisis descriptivo**

Se han considerado variables como el tipo de prenda, género, edad, estado de residencia, método de pago, tipo de envío, suscripción a la marca, tallaje, color, frecuencia de compra y puntuación de los productos. En total hay cuatro variables numéricas y 14 categóricas. Las variables de Edad, Beneficios y Total de Pedidos Anteriores presentan distribuciones simétricas y cercanas a la normalidad, sin sesgos significativos. La variable Puntuación, en cambio, muestra un 10% de valores atípicos, pero se han mantenido al considerarse plausibles dentro del comportamiento real del consumidor.



**📈 5. Dashboard**

Se ha realizado un dashboard en Excel para mostrar las principales características del comportamiento del consumidor a la hora de comprar distintas prendas de ropa. Para ello se han creado y analizado diferentes tablas dinámicas y gráficos dinámicos para poder plasmar los datos más destacables.



**📝 6. Informe de resultados**

La empresa obtiene la mayor parte de sus ventas y beneficios de la ropa normal, especialmente de blusas, camisas y vestidos, que deberían seguir siendo el foco principal del catálogo y de las campañas. En cambio, vaqueros y guantes muestran bajo rendimiento y conviene revisar su presencia en inventario.

A nivel geográfico, Montana, California, Idaho e Illinois son los estados más rentables, por lo que merece la pena mantener una fuerte presencia comercial en estas zonas. En cuanto al perfil del cliente, los grupos de 28–32, 48–52 y 53–57 años son los que más compran y más beneficio generan, lo que indica que las acciones de marketing deberían priorizar estos segmentos.

Las valoraciones de los productos son positivas en general (media de 34/50), y los artículos mejor puntuados, como camisas, vestidos o zapatos, pueden utilizarse como productos destacados para impulsar la conversión. Los métodos de pago y tipos de envío están equilibrados, aunque las tarjetas concentran un tercio de las transacciones. La frecuencia de compra más común es trimestral o quincenal, lo que permite diseñar estrategias diferenciadas de fidelización.

Solo un 27% de los clientes está suscrito, pese a que un 43% usa descuentos, lo que indica que el programa de suscripción necesita ofrecer ventajas más claras para resultar atractivo. En inventario, las tallas M y L son las más demandadas, mientras que la XL rota menos; y en colores, tonos como marrón, turquesa u oliva tienen baja demanda, variando según el tipo de prenda. la empresa debería ajustar inventario según tallas y colores de mayor rotación y diseñar incentivos personalizados para aumentar la frecuencia de compra en los clientes trimestrales, buscando desplazar parte de ese segmento hacia patrones quincenales o mensuales y, con ello, incrementar el valor de vida del cliente.

En conjunto, los datos apuntan a la necesidad de reforzar las categorías más rentables, ajustar el inventario según demanda real, segmentar mejor las campañas por edad y mejorar el programa de suscripción para aumentar la fidelización y la eficiencia operativa.

✒️ **7. Autores**

\- Raquel Muñoz González

\- \[@raquel-mg](https://github.com/Raquel-mg)



