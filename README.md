FICHA TÉCNICA 
PROYECTO 2

Objetivo: Conocer los factores que influyen en el éxito de una canción.
Trabajo en parejas: Emilia Díaz Corona Centeno y Laura Karina Morales Leyva
Herramientas y tecnologías: BigQuery, Looker Studio, QuickTimePlayer.
Procesamiento y análisis:

5.1.1 🔵 Conectar/importar datos a otras herramientas
Descargué la base de datos.
Descomprimí la carpeta en mi computadora.
Abrí BigQuery
Cree un nuevo proyecto que titulé “proyecto-2-edcc”
Posteriormente seleccioné los tres punto que se encuentran a la derecha y seleccioné “Crear un conjunto de datos”.
Cree un conjunto de datos que se llama “spotify_2023”
Posteriormente seleccioné los tres puntos de la derecha al lado de “Explorador” y seleccioné “+Agregar datos”. De esta forma subí las tres tablas a BigQuery y las tres las asocié con el ID “spotify_2023” que ya había creado previamente.


5.1.2 🔵 Identificar y manejar valores nulos
No se encontraron valores nulos en ninguna columna de la tabla “canciones_spotify”
En la tabla “informacion_tecnica” se encontraron 96 valores nulos en la columna “key”
Se encontró un error para danceability_% por el signo de porcentaje.

Investigué cómo hacer un cambio de nombres de columnas, ya que no era la única columna que contenía ese signo y no quería que se repitiera este error cada vez que intentara usar un código. Descubrí como hacer una copia pero en este proceso también me di cuenta que unicamente usando ‘’ en el nombre de la columna, el programa ya detecta el símbolo %.
En la tabla “plataformas_competencia” se encontraron 50 valores nulos en la columna “in_shazam_charts”.

ETAPA
CÓDIGO UTILIZADO
OBJETIVO DEL CÓDIGO

5.1.2 🔵 
SELECT
COUNT(*)
FROM `nombre del proyecto.id del proyecto.nombre de la tabla’
WHERE nombre de la columna IS NULL
Encontrar valores nulos en columnas.
SELECT
COUNT(*)
FROM `nombre del proyecto.id del proyecto.nombre de la tabla’
WHERE ‘nombre de la columna’ IS NULL
Encontrar valores nulos en columnas con algún símbolo que no se lee (ej: %)



5.1.3 🔵 Identificar y manejar valores duplicados
Se encontraron 4 valores duplicados en la tabla de “canciones_spotify”. Fueron las siguientes canciones:

Se intentó utilizar la variable track_id para encontrar duplicados, sin embargo al utilizar este aparece como si no hubiera duplicados, por lo que no se considera entonces que pueda ser una variable confiable.
En la tabla “plataformas_competencia” se utilizaron todas las variables para encontrar la información (al no ser tantas)  y se encontraron dos datos duplicados. Uno solo una vez y otro cuatro veces. Al ser pura información numérica puede que la información se repita aunque sean canciones diferentes.Sin embargo, al usar la variable “track_id” y ejecutarlo aparece que no hay ninguna duplicada y viendo en la tabla “canciones_spotify” que esta variable no fue tan confiable, tampoco puede ser confiable en esta tabla.

En la tabla informacion_tecnica se utilizaron diversas columnas, incluyendo la única variable categórica que tiene y se encontró el siguiente duplicado:

En esta tabla se tiene el mismo dilema que en la tabla anterior sobre comparara columnas unicamente con datos númericos, sin embargo la variable de track_id no puede ser confiable y tendrá que ser así.
Después de una sesión de ayuda con los coaches, se realizó un nuevo código para conocer el resto de la información de los valores duplicados en la tabla de canciones en spotify y se llegó a la conclusión que aunque algunas sean las mismas canciones, tienen otras variables que son diferentes, lo que nos podría hablar de diferentes versiones de una misma canción (ej: versión acústica).
Después de una sesión de ayuda con los coaches, también se llegó a la conclusión que la única manera en realidad válida de conocer si hay duplicados en otras tablas que solo tienen variables numéricas es a través del track_id. Por lo que en la tabla de competencia e información técnica al final se llegó a la conclusión de que no hay valores duplicados.

ETAPA
CÓDIGO UTILIZADO
OBJETIVO DEL CÓDIGO
5.1.3 🔵
SELECT 
nombre de una columna de tu tabla,
nombre de otra columna de tu tabla,
COUNT(*) AS cantidad
 FROM `nombre del proyecto.id del proyecto.nombre de la tabla.’
 GROUP BY nombre de una columna de tu tabla, nombre de otra columna de tu tabla
HAVING COUNT(*)>1
Valores duplicados



5.1.4 🔵 Identificar y tratar valores atípicos en variables categóricas
Primero identifiqué las variables categóricas que fueron las siguientes: mode, track_namey track_artists.
Teniendolas identificadas apliqué el código REGEXP_REPLACE con el identificatorio de caracteres distintos  [^a-zA-Z0-9 ], para que reemplaza estos caracteres por un espacio. Empecé a usar también el comando LOWER con el objetivo de experimentar así como de homogenizar todo en minúsculas por si decidiera en el momento de unificar toda la información, dejarlo en minúsculas.
Cuando escribí los códigos, me aseguré de hacerlo de manera que me apareciera la escritura original a un lado de la nueva versión, para asegurarme que se había realizado de la manera en que yo esperaba la ejecución.

ETAPA
CÓDIGO UTILIZADO
OBJETIVO DEL CÓDIGO
5.1.4 🔵
SELECT
 mode,
 LOWER(REGEXP_REPLACE(mode,r'[^a-zA-Z0-9 ]', '')) AS mode_limpio,
FROM `proyecto-2-edcc.spotify_2023.informacion_tecnica`
ORDER BY mode_limpio;
Identificación información atípica variable “mode”.
CON MAYUSCULAS
SELECT
 track_name,
 REGEXP_REPLACE(track_name, r'[^a-zA-Z0-9 ]', '') AS track_name_limpio,
 artist_s__name,
 REGEXP_REPLACE(artist_s__name, r'[^a-zA-Z0-9 ]', '') AS artist_name_limpio
FROM `proyecto-2-edcc.spotify_2023.canciones_spotify`
ORDER BY track_name_limpio, artist_name_limpio;


SIN MAYUSCULAS
SELECT
 track_name,
 LOWER(REGEXP_REPLACE(track_name, r'[^a-zA-Z0-9 ]', '')) AS track_name_limpio,
 artist_s__name,
 LOWER(REGEXP_REPLACE(artist_s__name, r'[^a-zA-Z0-9 ]', '')) AS artists_name_limpio
FROM `proyecto-2-edcc.spotify_2023.canciones_spotify`
Identificación información atípica en variables “track_name” y “track_artists#.


5.1.5 🔵 Identificar y tratar valores atípicos en variables numéricas
Después de identificar las variables categóricas, el resto eran numéricas. Por lo que utilicé MAX, MIN y AVG para identificar cuáles eran las que tenían información atípica (no numéricas). Aunque el tipo de clasificación que hace SQL de manera automática ya te avisa que puede haber un error. Por ejemplo, track_id debería ser una variable meramente numérica y sin embargo en su tipo aparece STRING, lo cual nos indica que en esta hay alguna nomenclatura que no corresponde.
En cada columna con variables numéricas utilicé estas tres consultas. Supe que había un error en la columnas donde no se podía ejecutar AVG, o sea, que no se podía sacar un promedio. Se detectaron errores en las siguientes variable: track_id (en las tres tablas) y streams. 
En el caso de track_id se identificó que había un dato con formato de hora (0:00) que no correspondía.
En el caso de streams, se identificó que había un dato con información combinada entre letras y números (BPM110KeyAModeMajorDanceability53Valence75Energy69Acousticness7Instrumentalness0Liveness17Speechiness3), por lo que no da ninguna información útil y entre mi compañera y yo pensamos que sería lo mejor eliminar esa columna,
Al analizar este punto con mi compañera, ella también identificó un error dentro de de la variable de released_year, ya que al estar haciendo el minimo y el máximo, se percato que la canción que estaba etiquetada como la más antigua (en 1930), en realidad es de una banda que surgió en el 2022. Se llegó al acuerdo que se subiría a chatGPT la base de datos para que detectara los años que estuvieran mal y arrojara la información correcta. Se detectaron siete fechas con el año de lanzamiento erróneo, correspondiente a los siguientes track_id: '2475712', '8502696', '7807270','2102834','6161550', '4527090', '4117642'.
ETAPA
CÓDIGO UTILIZADO
OBJETIVO DEL CÓDIGO
5.1.5 🔵
SELECT
MAX (track_id),
MIN (track_id),
FROM `proyecto-2-edcc.spotify_2023.plataformas_competencia`

 SELECT
MAX (track_id),
MIN (track_id),
FROM `proyecto-2-edcc.spotify_2023.canciones_spotify`

SELECT
MAX (track_id),
MIN (track_id),
FROM `proyecto-2-edcc.spotify_2023.informacion_tecnica`
Identificación información atípica en variable “track_id” en las tres tablas.
SELECT
MAX (streams),
MIN (streams),
FROM `proyecto-2-edcc.spotify_2023.canciones_spotify`
Identificación información atípica en variable “streams”.


OJO: En el caso de la variable  ‘key’ no se realizó la limpieza ya que caracteres que podrían clasificarse como “distintos” son parte de su la nomenclatura de la variable.

5.1.6 🔵 Verificar y cambiar el tipo de datos
Después de pensarlo con mi compañera, decidimos que íbamos a eliminar el dato en el caso de streams o, en el futuro, hacer un promedio con la cantidad de reproducciones que tuviera ese artista si fuera el caso. Para la información de track_id decidimos otorgarle el número 9,000,000 ya que el último track_id que se tiene registrada es 8,990,379. 
En esa línea se utilizó SAFE_CAST para poder hacer el reemplazo o eliminar según correspondiera. Se utilizó el SAFE porque al solo usar CAST el código no lo detectaba por ser un formato distinto a variable numérica (estaba en formato de horario).

ETAPA
CÓDIGO UTILIZADO
OBJETIVO DEL CÓDIGO
5.1.6 🔵
SELECT
track_id,
SAFE_CAST (track_id AS INT64) AS track_id_cast,
CASE
WHEN SAFE_CAST(track_id AS INT64) IS NULL THEN 9000000
ELSE CAST (track_id AS INT64)
END AS track_id_limpio
FROM `proyecto-2-edcc.spotify_2023.plataformas_competencia`

SELECT
track_id,
SAFE_CAST (track_id AS INT64) AS track_id_cast,
CASE
WHEN SAFE_CAST(track_id AS INT64) IS NULL THEN 9000000
ELSE CAST (track_id AS INT64)
END AS track_id_limpio
FROM `proyecto-2-edcc.spotify_2023.canciones_spotify`


SELECT
track_id,
SAFE_CAST (track_id AS INT64) AS track_id_cast,
CASE
WHEN SAFE_CAST(track_id AS INT64) IS NULL THEN 9000000
ELSE CAST (track_id AS INT64)
END AS track_id_limpio
FROM `proyecto-2-edcc.spotify_2023.informacion_tecnica`
Cambiar “track_id” en las tres tablas.
SELECT
streams
FROM `proyecto-2-edcc.spotify_2023.canciones_spotify`
WHERE SAFE_CAST(streams AS INT64) IS NULL




SELECT
 streams AS streams,
 CAST(streams AS INT64) AS streams_limpio
FROM `proyecto-2-edcc.spotify_2023.canciones_spotify`
WHERE SAFE_CAST(streams AS INT64) IS NOT NULL;


Identificar y luego eliminar información atípica en variable “streams”

5.1.7 🔵 Crear nuevas variables
Primero se hizo la nueva variable nombrada “released_year”, con la ayuda de CONCAT Y CASR donde se tomó en cuenta el año, el mes y el día de lanzamiento de cada una de las canciones para concatenar la información. Sin embargo el formato que arrojaba el 0000-0-0 y el formato que se buscaba era 0000-00-00. Por ello se añadió al Query, la función de LPAD (para indicar que se integraran valores a la izquierda), además de añadir que se esperaban dos dígitos en el día y en el mes y de no hacerlo añadir un cero a la izquieda. 
De esta forma, por ejemplo, si el día o mes eran 7 pudiera cambiarse a 07 pero si el día o mes eran 12, entonces no había necesidad de añadir 0 porque ya cumplía con la función de dos dígitos.
Para la suma de la cantidad de playlists en las que está una canción en diferentes plataformas, se utilizó la función de JOIN, ya que esta información se encontraba en dos tablas distintas (spotify y competencia). aquí también se utilizó un alias  por así decirlo para nombrar de donde estaba sacando la información. Para no repetir muchas veces el nombre completo de una tabla de donde se está extrayendo una información, se tradujo la tabla de spotify como t1 (haciendo referencia a tabla 1) y la de competencia como t2 (haciendo referencia a tabla 2).
Para el Query primero se indicó las columnas que iba a mostrar y después se indicó cuáles eran las que iba a sumar y cómo se iba a llamar la columna que tuviera la suma final. Finalmente se indicó de qué tablas iban a salir y cual alias iba a corresponder para cada tabla. De igual forma, se indicó cuál iba a ser la columna (track_id) que se iba a utilizar para generar esta unión.

ETAPA
CÓDIGO UTILIZADO
OBJETIVO DEL CÓDIGO
5.1.7 🔵 
SELECT
 CONCAT(
   CAST(released_year AS STRING), '-',
   LPAD(CAST(released_month AS STRING), 2, '0'), '-',
   LPAD(CAST(released_day AS STRING), 2, '0')
 ) AS released_date
FROM `proyecto-2-edcc.spotify_2023.canciones_spotify`;
Concatenar información de las variables released (year, month and day).
SELECT
 t1.track_id,
 t1.in_spotify_playlists,
 t2.in_apple_playlists,
 t2.in_deezer_playlists,
 (t1.in_spotify_playlists + t2.in_apple_playlists + t2.in_deezer_playlists) AS suma_playlists
FROM `proyecto-2-edcc.spotify_2023.canciones_spotify` t1
JOIN `proyecto-2-edcc.spotify_2023.plataformas_competencia` t2
 ON t1.track_id = t2.track_id;
Sumar información de filas en columnas que se encuentran en tablas distintas. En este caso de playlists (spotify, apple y deezer).



🛑Aquí nos dimos cuenta, gracias a una consulta que hicimos con la coach, que no estábamos haciendo las cosas del todo bien, ya que solo estábamos aplicando las querys en las consultas. Si bien sabíamos que esto no estaba modificando la tabla, pensábamos que en el futuro íbamos a unir todas las consultas y ya. Sin embargo nos dimos cuenta que teníamos que empezar a utilizas las querys juntas para ir modificando y finalmente crear una tabla nueva de cada una y poder unirlas de manera más sencilla. Entonces mi compañera y yo tuvimos una reunión y ya nos pusimos a analizar punto por punto qué era lo que iba a cambiar en cada variable según lo que habíamos detectado. En las siguientes tablas vienen nuestras conclusiones:
canciones_spotify
Variable
Qué se tiene que hacer
track_id
Cambiar un valor atípico, de formato de hora a formato de número.
0:00 → 9,000,0000
track_name
Cambiar valores atípicos a espacios y estandarizarlo todo en minúsculas. Se utilizó r'[^\p{L}0-9 ] en vez de [^a-zA-Z0-9 ] porque este último no detecta las letras minúsculas en otro tipo de nomenclatura y, en este caso, teníamos una canción que cumplía con esta característica y se hubiera quedado la celda vacía.
Cambiar dos nombres de canciones que se quedarían con puros espacios (al estar conformado su nombre únicamente de valores atípicos)
artist_s_name
Cambiar valores atípicos a espacios y estandarizarlo en minúsculas. Ojo: aquí se tiene que tener cuidado con que no se eliminen las comas (,) porque es el valor que identifica si una canción es solista o es colaboración, por eso se usa la siguiente función: r'[^\p{L}0-9, ]. Se nota que tiene una , indicando que estas no deben ser eliminadas.
released year
Cambiar 7 datos erróneos detectados en chatGPT.
'2475712' = 2021
'8502696' = 2013
'7807270' = 2022
'2102834' = 2022
'6161550' = 2023
'4527090' = 2000
'4117642' = 2023
released_month
Eliminar
released_day
Eliminar
released_date
Concatenar los datos released_year, released_month y released_year y convertirlo a formato “fecha” para que sea más sencillo el manejo de los datos.
streams
Modificar un dato atípico. Se cambiará a null porque si se escribe s/i (sin información) el formato de la variable cambia de númerica a categórica (texto) y no queremos que el programa lo detecté así para poder manejarlo en el futuro, por lo que se decidió que se quedara sin data (null).
Código utilizado
CREATE TABLE proyecto-2-edcc.spotify_2023.canciones_spotify_clean AS
SELECT
 -- track_id: corregir valor atípico '0:00' → 9000000 y convertir a INT
 CASE
   WHEN track_id = '0:00' THEN 9000000
   ELSE SAFE_CAST(track_id AS INT64)
 END AS track_id,
  -- track_name: corregir valores atípicos
 Lower(
   REGEXP_REPLACE(
     CASE
      WHEN track_id = '5865058' THEN 'Shinunoga E-Wa'
       WHEN track_id = '6720570' THEN 'アイドル'
       ELSE track_name
   END, r'[^\p{L}0-9 ]', '')) AS track_name_clean,


 --track_artist_s: corregir valores atípicos
   LOWER(
     REGEXP_REPLACE(artist_s__name, r'[^\p{L}0-9, ]', '')) AS artist_name_clean,


 --artist_count (sin cambios)
 artist_count,


-- released_date: concatenar año/mes/día corregidos
 SAFE.DATE(
   CASE
     WHEN track_id = '2475712' THEN 2021
     WHEN track_id = '8502696' THEN 2013
     WHEN track_id = '7807270' THEN 2022
     WHEN track_id = '2102834' THEN 2022
     WHEN track_id = '6161550' THEN 2023
     WHEN track_id = '4527090' THEN 2000
     WHEN track_id = '4117642' THEN 2023
     ELSE released_year
   END,
   released_month,
   released_day
 ) AS released_date,


--in_spotify_playlists (sin cambios)
 in_spotify_playlists,


 --in_spotify_charts (sin cambios)
 in_spotify_charts,


 --streams: corregir un valor a nulo
 CASE
   WHEN track_id = '4061483' THEN NULL
   ELSE CAST(streams AS INT64)
 END AS streams


FROM `proyecto-2-edcc.spotify_2023.canciones_spotify`;



plataformas_competencia
Variable
Qué se tiene que hacer
track_id
Cambiar un valor atípico, de formato de hora a formato de número.
0:00 → 9,000,0000
shazam_charts
Corregir valores nulos. Al solo representar alrededor del 5% de los valores totales (se encontraron 50 valores nulos), se decidió cambiar por 0, ya que si se cambiaba a s/i (sin información), se iba a cambiar el tipo de valor que hay en la variable.
Código utilizado
CREATE TABLE `proyecto-2-edcc.spotify_2023.plataformas_competencia_clean`


SELECT 


-- track_id: corregir valor atípico '0:00' → 9000000 y convertir a INT
 CASE
   WHEN track_id = '0:00' THEN 9000000
   ELSE SAFE_CAST(track_id AS INT64)
 END AS track_id,


 --in_apple_playlists (sin cambios)
 in_apple_playlists,
 --in_apple_charts (sin cambios)
 in_apple_charts,
 --in_apple_charts (sin cambios)
 in_deezer_playlists,
 --in_deezer_charts (sin cambios)
 in_deezer_charts,


 --shazam_charts: corregir valores nulos, se pasan a 0 porque si se deja un "s/i" se detecta como variable no númerica
 CASE
   WHEN in_shazam_charts IS NULL THEN 0
   ELSE CAST(in_shazam_charts AS INT64)
 END AS in_shazam_charts


FROM `proyecto-2-edcc.spotify_2023.plataformas_competencia`





informacion_tecnica
Variable
Qué se tiene que hacer
track_id
Cambiar un valor atípico, de formato de hora a formato de número.
0:00 → 9,000,0000
key
Cambiar datos nulos a s/i (sin información).
mode
Estandarizar en minúsculas.
Código utilizado
CREATE TABLE proyecto-2-edcc.spotify_2023.informacion_tecnica_clean AS
SELECT
 -- track_id: corregir valor atípico '0:00' → 9000000 y convertir a INT
 CASE
   WHEN track_id = '0:00' THEN 9000000
   ELSE SAFE_CAST(track_id AS INT64)
 END AS track_id,


   --bpm (sin cambios)
   bpm,
 --key: corregir un valor nulo a s/i
 CASE
   WHEN `key` IS NULL THEN 's/i'
   ELSE CAST(`key` AS STRING)
     END AS `key_clean`,


 --mode: minusculas
   LOWER(REGEXP_REPLACE(mode,r'[^a-zA-Z0-9 ]', '')) AS mode_limpio,
  --danceability_% (sin cambios)
 `danceability_%`,
 --valence_% (sin cambios)
 `valence_%`,
 --energy_% (sin cambios)
 `energy_%`,
 --acousticness_% (sin cambios)
 `acousticness_%`,
 --instrumentalness_% (sin cambios)
 `instrumentalness_%`,
 --liveness_% (sin cambios)
 `liveness_%`,
 --speechiness_% (sin cambios)
 `speechiness_%`,


FROM `proyecto-2-edcc.spotify_2023.informacion_tecnica`;





5.1.8 🔵 Unir tablas
En la unión de tablas también contemplé unir la columna que se había creado en el punto anterior con el total de las veces que una canción estaba en playlists de diferentes plataformas. Para ello, un paso antes, generé una cuarta tabla que se llama suma_playlists a partir de las tres tablas que ya había creado (con la información correcta y limpia).
El primer código que intenté utilizar me marcó error porque no utilicé el EXCEPT y se identificaba como si quisiera hacer tres columnas de track_id en vez de usar esta columna como la variable guía.
Posteriormente ya realicé la unión de las cuatro tablas en una sola.
ETAPA
CÓDIGO UTILIZADO
OBJETIVO DEL CÓDIGO
5.1.8 🔵 
CREATE TABLE proyecto-2-edcc.spotify_2023.tabla_unida AS
SELECT
t1.*,
t2.* EXCEPT (track_id),
t3.* EXCEPT (track_id),
t4.* EXCEPT (track_id)
FROM proyecto-2-edcc.spotify_2023.canciones_spotify_clean t1
LEFT JOIN proyecto-2-edcc.spotify_2023.plataformas_competencia_clean t2 ON t1.track_id = t2.track_id
LEFT JOIN proyecto-2-edcc.spotify_2023.suma_playlists t3 ON t1.track_id = t3.track_id
LEFT JOIN proyecto-2-edcc.spotify_2023.informacion_tecnica_clean t4 ON t1.track_id = t4.track_id;
Unir las tres tablas limpias en una sola (tabla_unida).


5.1.9 🔵 Construir tablas auxiliares
La artista con más canciones es Taylor Swift (con 34) y después sigue the weeknd (22) y en tercer lugar sza (19).
Hay diversos artistas que solo tienen una canción.
ETAPA
CÓDIGO UTILIZADO
OBJETIVO DEL CÓDIGO
5.1.9 🔵 
WITH canciones_solistas AS (
SELECT
   artist_name_clean,
   COUNT(DISTINCT track_id) AS total_canciones
 FROM proyecto-2-edcc.spotify_2023.tabla_unida
 WHERE artist_count = 1  -- solo artistas solistas
 GROUP BY artist_name_clean)
SELECT *
FROM canciones_solistas
ORDER BY total_canciones DESC;
Calcular la cantidad de canciones que tiene cada uno de los artistas, como solistas.



5.2.1 🟣 Agrupar datos según variables categóricas
Aquí el looker donde se trabajó (página 1)
Mi compañera y yo nos dividimos las variables númericas que íbamos a agrupar. Ella se quedó con playlists y yo con charts.
Al revisar los datos me di cuenta que no son los mismos artistas los que encabezan las charts en las distintas plataformas. Por ejemplo, Taylor Swift encabeza el de Spotify, Apple y Shazam, pero el de Deezer lo hace Harry Styles. 
El top 10 de los artistas con charts más altos sí varía dependiendo la plataforma:
SPOTIFY		APPLE		    DEEZER			Shazam
















5.2.2 🟣 Visualizar variables categóricas
Aquí el looker donde se trabajó (páginas 2 y 3)
En ese mismo enlace estuve haciendo pruebas para conocer más Looker studio.


5.2.3 🟣 Aplicar medidas de tendencia central
Aquí el looker donde se trabajó (página 1)
Aquí mi compañera y yo nos separamos las variables. Yo analicé a partir de streams y ella a partir de su presencia en playlists.
Utilicé una vista en SQL para poder traer los datos de media, mediana y moda a Looker estudio, ya que si bien las primeras dos se pueden sacar directamente en looker, esta última no y quería tener la información bien.
Se encontró que la moda (el número que más se repite) es de 156,338,624, mientras que la mediana (el número que está justo en medio de los datos, el que los parte), es de 290,228,626 y, finalmente, la media (el promedio) es de 514,137,424.94. Esto nos indica que el número más repetido (la moda) se encuentra por debajo tanto del promedio, como de la media. Sin embargo al revisar cuánta veces se repite este número, nos damos cuenta que únicamente dos veces, para las canciones “boys a liar” y “boys a liar pt2”. Algo que vale la pena destacar es que la media (el promedio)  sea mucho más alto que la mediana, lo cual indica que hay canciones que sí destacan de otras, es decir, que sí tienen muchas más reproducciones  y hacen que suba el promedio.
En este caso, la mediana se vuelve entonces un valor más confiable
ETAPA
CÓDIGO UTILIZADO
OBJETIVO DEL CÓDIGO
5.2.3 🟣 
WITH canciones_solistas AS (
SELECT
   artist_name_clean,
   COUNT(DISTINCT track_id) AS total_canciones
 FROM proyecto-2-edcc.spotify_2023.tabla_unida
 WHERE artist_count = 1  -- solo artistas solistas
 GROUP BY artist_name_clean)
SELECT *
FROM canciones_solistas
ORDER BY total_canciones DESC;
Generar una view con la información de media, mediana y moda de streams para poder jalar esa información a looker estudio.



5.2.4 🟣 Ver distribución
Aquí el looker donde se trabajó (página 2)
Primero saqué los cuartiles sobre la variable streams, lo hice directamente en looker studio, a través de la herramienta de “añadir un campo calculado”.
Cree un diagrama de cajas para la variable de streams utilizando como dimensión el año de lanzamiento. Utilicé únicamente la última década para que sí pudieran verse los resultados, ya que al poner todos los años no se entendía el gráfico. Así pude observar que hay años donde el número máximo de streams es mucho más alto comparado con la mediana. Por ejemplo, en el año 2019 definitivamente hay outliers ya que si bien la mediana (807,015,863) se encuentra un poco por debajo de donde están condensados  el 50% de los datos (en la caja), el máximo llega hasta 3,703,895,074. Ahora, si vemos por ejemplo el año 2013, la distribución de los datos es muy distinta, es mucho más consistente, ya que si bien si hay algunos datos que se encuentran por debajo de la mediana la caja en si se ve equilibrada, con la mediana justo en medio y sin que haya datos que se salgan mucho del máximo.
La información de este tipo de gráficos nos indica que hay años donde se lanzaron canciones que hasta la fecha siguen teniendo muchos streams (año 2017 y año 2019, por ejemplo) y tal vez valdría la pena entonces revisar cuáles son esas canciones que aunque hayan salido hace algunos años, siguen siendo vigentes.


5.2.5 🟣 Aplicar medidas de dispersión
Aquí el looker donde se trabajó (página 2)
Calculé la desviación estándar de la variable streams directamente en Looker Studio, tan solo seleccionando la variable y pidiendole que me diera su desviación estándar. Esta me dio 566,856,949.049,04 que comparada con la media de esa variable (514,137,424.94) y la mediana (290,228,626), nos damos cuenta que es muy grande y que va en aumento, lo cual nos dice que hay datos que se salen por completo de lo “típico” y que hace que se eleve tanto el promedio (como viemos en unos puntos pasados), como en la desviación estándar, al tener mucha distancia entre algunos datos de la misma variable streams.


5.2.6 🟣 Visualizar el comportamiento de los datos a lo largo del tiempo
Aquí el looker donde se trabajó (página 3)
Al realizar el gráfico de líneas utilicé de dimensión el año de lanzamiento y como métrica los streams. 
Lo que este gráfico nos está diciendo es la cantidad de streams que hay por año de lanzamiento de la canciones. Por ejemplo, nos muestra que la mayor cantidad de streams fueron de canciones que se lanzaron en el 2022, lo cual podría considerarse normal porque son las canciones “más recientes” y que, por ser “novedad”, puede que se hayan reproducido más veces. 
En esta gráfica también aparecen “picos” con años donde se lanzaron canciones que hasta la fecha siguen teniendo muchos streams, por ejemplo los picos del año 2019 y 2017 (que coinciden con los hallazgos del gráfico de cajas), así como el año 2013 y 2002 y un par de picos en años más atrás como 2000, 1984 y 1975. Esta información es sumamente relevante ya que nos dice que hay canciones que se lanzaron ese año que hasta el momento las personas siguen escuchando y valdría la pena recuperar la información específica de esas canciones para ver si tienen coincidencias.


5.2.7 🟣 Calcular correlación entre variables
Aquí el looker donde se trabajó (página 4).
Hice una consulta en SQL para conocer la correlación entre las variables streams y danceability. El resultado fue de -0.10545688369141, es decir una correlación muy débil, lo cual indica que hay canciones con muchos streams que no necesariamente son bailables y otras con pocos streams que son muy bailables.
Cuando intenté hacer el gráfico, Looker Studio no me dejaba, ya que la variable danceability utiliza el signo “%” y Looker Studio no te los identifica, por lo que tuve que realizar primero una view en SQL para importar los datos sin ese signo  y oder realizar el resto de las acciones de manera correcta.
Habiendo creado la view “correlacion” e importado los datos a Looker Studio, fue que hice el gráfico se distribución de la variable.
ETAPA
CÓDIGO UTILIZADO
OBJETIVO DEL CÓDIGO
5.2.7 🟣  
SELECT
 CORR(streams,`danceability_%`) AS correlation_value
FROM `proyecto-2-edcc.spotify_2023.tabla_unida`;
Hacer la correlación entre las variables streams y danceability.
SELECT
 track_id,
 track_name_clean,
 artist_name_clean,
 artist_count,
 released_date,
 in_spotify_playlists,
 in_spotify_charts,
 streams,
 in_apple_playlists,
 in_deezer_playlists,
 in_deezer_charts,
 in_shazam_charts,
 suma_playlists,
 bpm,
 key_clean,
 mode_limpio,
 `danceability_%` AS danceability,
 `valence_%` AS valence,
 `energy_%` AS energy,
 `acousticness_%` AS acousticness,
 `instrumentalness_%` AS instrumentalness,
 `liveness_%` AS liveness,
 `speechiness_%` AS speechiness


FROM `proyecto-2-edcc.spotify_2023.tabla_unida`
Generar una view con toda la información de la tabla unida pero sin los signos de % en las variables para que Looker Studio pudiera identificarlos correctamente.





🟥 5.3 Aplicar la técnica de análisis
Aquí el looker donde se trabajó (página 5, 6, 7, 8, 9, 10 y 11).
Antes de comenzar a responder las preguntas, mi compañera y yo decidimos que teníamos que clasificar el tipo de correlaciones que nos fueran a salir para darle información más entendible al cliente, por ello armamos esta tabla:





Se sacaron las correlaciones para todas las variables necesarias para poder responder a las preguntas del cliente. Los resultados obtenidos se encuentran en las tablas a continuación
¿Canciones con mayor BPM tienen más streams?
Observaciones
N/A
Correlación obtenida
-0.002437908138271
Correlación nula
Conclusión
Las canciones con más BPM no tienen, necesariamente, más streams. No se podría usar esta variable para demostrar que lo tienen.
Código utilizado
SELECT
CORR(bpm,streams)
FROM `proyecto-2-edcc.spotify_2023.correlacion`



¿Canciones populares en Spotify lo son también en Deezer?
Observaciones
Se tiene que definir “populares” ya que no se tiene una categoria que defina popularidad. Se podría definir popularidad a través de los streams, sin embargo en este caso, no tenemos la información se los streams en todas las plataformas entonces no nos podemos basar en esto. La información que tenemos tanto para Spotify como para Deezer es la de cantidad de veces que una canción está en playlists y charts, es así que definiremos entonces “popularidad”.
Correlación obtenida
Playlists
-0.82640379708689
Correlación negativa fuerte


Charts
0.600205403832022
Correlación positiva moderada
Conclusión
Sí, puede decirse que las canciones populares en Spotify también lo son en Deezer aunque llegan a tener sus variaciones, pero sí es una tendencia que sucede.
Código utilizado
SELECT
CORR(in_spotify_playlists,in_deezer_playlists),
FROM `proyecto-2-edcc.spotify_2023.tabla_unida`;




SELECT
CORR(in_spotify_charts,in_deezer_charts),
FROM `proyecto-2-edcc.spotify_2023.tabla_unida`;





¿Aparecer en más listas implica más streams?
Observaciones
Este cálculo se recomiena hacer punicamente con las playlists de spotify ya que en realidad el total de streams es de spotify, no de todas las plataformas. Sin embargo, se puede hacer de ambas formas con el objetivo de observar qué sucede.
Correlación obtenida
Playlists de spotify
0.789822159955062
Correlación positiva fuerte

Suma de playlists
0.7830391450575
Correlación positiva fuerte
Conclusión
Sí,hay una correlación entre que una canción aparezca en más playlists y tenga más streams.
Código utilizado
SELECT
CORR(in_spotify_playlists,streams),
FROM `proyecto-2-edcc.spotify_2023.tabla_unida`;




SELECT
CORR(suma_playlists,streams),
FROM `proyecto-2-edcc.spotify_2023.tabla_unida`;





¿Aparecer en más listas implica más streams?
Observaciones
Este cálculo se recomiena hacer punicamente con las playlists de spotify ya que en realidad el total de streams es de spotify, no de todas las plataformas. Sin embargo, se puede hacer de ambas formas con el objetivo de observar qué sucede.
Correlación obtenida
Playlists de spotify
0.789822159955062
Correlación positiva fuerte

Suma de playlists
0.7830391450575
Correlación positiva fuerte
Conclusión
Sí,hay una correlación entre que una canción aparezca en más playlists y tenga más streams.
Código utilizado
SELECT
CORR(in_spotify_playlists,streams),
FROM `proyecto-2-edcc.spotify_2023.tabla_unida`;




SELECT
CORR(suma_playlists,streams),
FROM `proyecto-2-edcc.spotify_2023.tabla_unida`;





¿Artistas con más canciones tienen más éxito?
Observaciones
Aquí es importante definir éxito. Con la información que tenemos, en este caso tomaremos éxito como artistas con más reproducciones y en más listas de spotify comparando, obviamente, con la cantidad de canciones que tienen
Correlación obtenida
No se hizo el código porque esa es información que tengo directamente en Looker Studio y no en SQL, pero con los gráficos se puede deducir que no hay una correlación relevante.
Conclusión
Los artistas que tienen más canciones no tienen más éxito. Los artistas que tienen más exito son los que tienen una canción muy popular, con muchos streams.
Código utilizado
N/A





¿Las características técnicas influyen en el éxito?
Observaciones
N/A
Correlación obtenida
acousticneess
-0.00448465270068
Correlación negativa nula

energy
-0.02605148836424
Correlación negativa nula

instrumentalness
-0.0449024731751
Correlación negativa nula

liveness
-0.04833729577983
Correlación negativa nula

mode
No pude calcular la correlación porque este es un dato que tenía en Looker Studio y no en SQL. Si bien sí podía sacarlo, decidí que con las gráficas era suficiente ya que el objetivo era avanzar en el proyecto.

key
En el caso de la variable Key no se puede hacer correlación al ser una variable no numérica. Con el diagrama de cajas se puede ver un comportamiento bastante similar para todas las tipos de notas, sin embargo, destacan las notas C#, f# Y D# que ha habido canciones con muchas escuchas que usan esa nota, pero eso no nos da una correlación directa.
Conclusión
Las siguientes variables no afectan en la cantidad de veces que una canción es escuchada (éxito): acousticneess, energy, instrumentalness y liveness

La variable danceability es la que se puede correlacionar un poco más pero igual sigue siendo muy débil esta correlación (como se vio en unos puntos anteriores).

La variable mode


Código utilizado
SELECT
 CORR(acousticness,streams)
FROM `proyecto-2-edcc.spotify_2023.correlacion`;


SELECT
 CORR(energy,streams)
FROM `proyecto-2-edcc.spotify_2023.correlacion`;


SELECT
 CORR(instrumentalness,streams)
FROM `proyecto-2-edcc.spotify_2023.correlacion`;


SELECT
 CORR(liveness,streams)
FROM `proyecto-2-edcc.spotify_2023.correlacion`;



5.4.1 🟠 Representar datos a través de tablas de resumen o tarjeta de resultados
Aquí el Looker donde se trabajó (página 3)
Mi compañera hizo su dashboard sobre información por canción y yo información por artista.
Decidimos que se incluiría en la presentación final.
5.4.2 🟠 Representar datos mediante gráficos simples
Aquí el Looker donde se trabajó
5.4.3 🟠 Representar datos utilizando gráficos o funciones visuales avanzadas
Aquí el Looker donde se trabajó
5.4.4 🟠 Aplicar opciones de filtro para la gestión y la interacción
Aquí el Looker donde se trabajó


Resultados y conclusiones
Había outliers en la base de datos, lo cual nos indica que hay canciones que se salen por completo de lo usual y tienen demasiadas reproducciones, lo cual también complejiza el análisis.
Las características técnicas de una canción no influyen realmente en el éxito de esta.
Entre más playlists esté una canción, más reproducciones tendrá, por lo que será muy importante hacer que las canciones entren en diversos tipos de playlists. Esto también podría indicar que se requieren hacer canciones más “adaptables” es decir que pudieran formar parte de varios géneros a la  vez (ej: pop y rap), para que estén en la mayor cantidad de playlists posibles.
No importa que un artista tenga varios éxitos el objetivo es que aunque tenga pocos estos estén en muchos playlists.
Hay grandes exitos que trascienden fechas e incluso después de años siguen estando en las canciones más escuchadas.
Sí hay una correlación entre las canciones que están en playlists en Spotify y en Deezer lo cual nos puede hablar de un comportamiento similar en el consumo independientemente de la plataforma que se utiliza.
Se recomienda que el artista que lancen al estrellato sea muy diverso y adaptable para que sus canciones busquen estar en la mayor cantidad de playlists posibles. Ej: Si es mujer probablemente pueda entrar a playlists con temas de “canciones para ellas”, etc…


Enlaces de interés: 
Base de datos: 
Primer Looker 
Análisis Exploratorio
Dashboard y Presentación final
Video final



