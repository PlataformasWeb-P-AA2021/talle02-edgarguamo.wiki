Amazon y Google son dos de las más grandes empresas que han incursionado en el mundo del almacenamiento remoto y prestación los diversos servicios que son necesarios para su mantenimiento, desarrollo y su posteriormente puesta en marcha. Para esto cada empresa genero una serie de servicios que facilitan al desarrollador emplear los recursos que están compañías ponen a disposición. 
# Amazon
![](https://sakurasky.com/images/aws-logo-blog-header.png)


La propia compañía denomina a AWS como: 
>¨una plataforma en la nube más adapta en el mundo, la cual al ofrecer más de 200 servicios integrales de centro de datos a nivel global.¨. (s.f. Amazon).

Su sistema se basa en servir un servicio adaptativo que se moldea a las necesidades del consumidor en función de que tanto tiempo, recursos y conocimiento posea. 

## Tipos de Servicios ofertados
Los servicios en la nube que oferta esta empresa son los siguientes:

### IaaS (infracstucture as a Service)
SaaS es uno de los tipos de servicio en la nube más moldeables y baratos actualmente, esto es debido a que la empresa brinda una serie de características de hardware (como pueden ser almacenamiento y memoria ram), para que el desarrollar instale solo los componentes de software necesarios para sus necesidades. Como contraparte, al solo tener un sistema operativo minimalista, es decir sin entorno grafico y todo manejado por consola, el usuario debe tener conocimientos avanzados para poder hacer un uso eficiente de este.

### PaaS (Plataform as a Service)
PaaS es un punto intermedio entre un entorno grafico con todos los complementos instalados y un sistema operativo mínimo, ya que, si bien es obligatorio el manejo de una terminal para poder desenvolverse en este ambiente, los programas básicos, elegidos por el cliente ya son instalados previamente. A partir de este punto los usuarios finales deberán configurar cada una de las herramientas (como puede ser las características del gestor de base de datos), para que estas funcionen según sus objetivos.

### SaaS (Software as a Service)
Finalmente tenemos a SaaS, el cual es un servicio que viene con todos los programas y configuración previamente instalados y preparados para su uso inmediato, además de esto, cuenta con un panel de acceso el cual permite de manera más sencilla poder realizar ajustes a su ambiente. Además de esto, AWS emplea la programación funcional con fórmulas landa que disminuye la codificación y permite que solo solo se realice operaciones cuando el entorno lo necesite, disminuyendo el consumo de recursos. Por otro lado, el costo de estos es por bastante más considerable que los anteriores.

## Servicios 
Análisis:
- Anazon Athena: Servicio de consultas interactivo cuya finalidad es facilitar el análisis de información empleando los lenguajes: _amazon s3_ y _sql estandar_. Como dato a destacar solo se debe pagar por la cantidad de información empleada (Precio base 5 USD por terabyte)
- Amazon EMR: Plataforma de Big data en la nube que permite el procesamiento de grandes volúmenes de datos mediante el uso de de los lenguajes: Apache Spark, apache Hive, Apache HBase, Apache Flink, Apache Hudi y Presto. El precio por el empleo de este servicio es por tiempo, más específicamente 0,15 USD/hora por cluster. 
- Amazon Redshift: Almacén de Información, el cual es empleado para albergar lagunas de datos e información ya esta estructurada o no. Emplea el lenguaje de consulta Amazon S3
- Amazon Kinesis Data Analytics: Herramienta de análisis en tiempo real mediante el empleo del motor de procesamiento de datos Apache Flink. Su principal ventaja frente al resto de servicios es que este no necesita de un servidor que albergue la información ya que la analice apenas se genere. Además de esto, puede adaptarse a aplicaciones desarrolladas en Java, Scala y Python. 
- Amazon Elasticsearchh Service: Servicio que permite el monitoreo de aplicaciones, puede ser adaptado a servicios externos, pero no ofrece una solución de problemas y en caliente como lo hace con otras herramientas de la compañía. 
- Amazon Glue DataBrew: Herramienta de preparación y visualización de información que permite la depuración de datos y el empleos de machine learning. Además, cuenta con más de 250 prediseños de preparación de información, haciendo que el usuario final no deba ser un conocedor del depurado de datos. 
### Migración de Datos
- Amazon Managed Streaming fo Apache Kafka (Amazon MSK): Una de las plataformas de código abierto más empleadas a día de hoy es Apache Kafka cuya finalidad es la limpieza y organización de grandes grupos de información, MSK permite el llenado y la puesta en marcha de estas aplicaciones.
- Amazon Kinesis Data Stream: Herramienta de procesamiento masivo de datos en tiempo real los cuales pueden ser de diversos entornos. Al emplear AWS lamba puede procesar gigabytes de información, además de proveer una capa de seguridad con el cifrado de información empleando KDS y restringiendo el acceso a los datos almacenándolos en Amazon Virtual Private Cloud. 
- Amazon Kinesis Data Firehose: Carga de grandes cantidades de información en caliente, para su posterior almacenamiento en lagunas de datos o servidores de análisis.
- Amazon Kinesis Video Streams: Transmisión de archivos de video a dispositivos que estén conectados a alguno servicio de AWS.
### Lago de Datos:
Los siguientes servicios se basan en el almacenamiento y organización de datos 
#### Almacenamiento de objetos: 
- AWS Lake information: Facilita el empleo y depuración de lagunas de datos 
#### Copias de seguridad y archivos 
- Amazon S3 Gacier: Clases de almacenamiento propias de Amazon.
- AWS Backup: Centralizar y automatizar protocolos de seguridad para los datos entre los diferentes servicios de AWS
#### Catálgo de Datos
- AWS Glue: Integración de datos sin servidores 
#### Datos de Terceros 
- AS Data Exchange: Acceso a lagos de datos y uso de información de terceros 
### Analisis predictivo y aprendizaje automatico
- Amazon Sage Maker

# Google 

![](https://www.gstatic.com/devrel-devsite/prod/v361636fe9adc09a35d4071cab3bc6a613653d01c6fde907d9b5c606946d81263/cloud/images/cloud-logo.svg)

## Tipos 
### IaaS
Al igual que Amazon, google oferta un servido con un sistema operativo mínimo (windows o linux) con características de hardware específicas, la cual deja completa libertad para su manipulación. Como es especificado anteriormente, esta opción solo debe ser contemplada si el equipo de desarrollo tiene conocimiento en la instalación y posterior configuración de software, además de, que las previsiones de crecimiento requieran una rápida expansión de los recursos
### PaaS
Al entregar un espacio con los programas y lenguajes necesarios para el proyecto a desarrollar, el equipo de trabajo debe dedicarse a su configuración antes de poder emplear a cabalidad este entorno. 
### SaaS
Finalmente, SaaS da un entorno más amistoso al desarrollador, puesto que además de contar con todo los programas instalados y sus debidas configuraciones, este tiene a su disposición un panel en el que puede manipular de una manera más simple las características de su entorno. 

## Servicios: 
Dentro de los servicios ofertados por la compañía, los más destacados son: 

### IA y Aprendizaje automático:
- Vision AI: Permite extraer información de imágenes en la nube o cámaras, siempre y cuando estas almacenen sus datos en los almacenes de google.
- Cloud Translation: Traduce en tiempo real párrafos de documentos o sitios web, si es necesario, estas traducciones pueden ser almacenadas en lagunas de datos o servidores. 
- Text-to-Speech: convierte en audio información ya sea de documentos o sitios webs para su posterior almacenamiento.
### AI Plataform y aceleradores:
- AI Plataform Notebooks: Almacenamiento masivo de información, este servicio emplea *Google Cloud*, para el almacenamiento de información y *Compute Engine* para su posterior procesamiento 
-  TensorFlow Enterprise: Asistente Empresarial que permite manejar de mejor manera los servicios involucrados con las tecnologias AI (Inteligencia Artificial)
Gestion de APIS: 
- Cloud Endpoints: Encargado de controlar el inicio y las terminaciones a llamadas de APIS. El servicio es gratuito hasta que las terminaciones por API sean mayores a dos millones por mes 
- Apigee: Plataforma de gestión para el ciclo de vida de APIS 
### Analíticas de Datos:
- BigQuery: Plataforma de análisis de datos sin servidor  
- Data Catalog: Almacenamiento de metadatos con facilidad para el empleo de APIS para el consumo de los mismos
