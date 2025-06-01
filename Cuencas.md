# Cuencas y demás datos

## Fuentes de datos

Tenemos el Boletín Hidrológico MITECO que es la oficial y se actualiza semanalmente

https://www.miteco.gob.es/es/agua/temas/evaluacion-de-los-recursos-hidricos/boletin-hidrologico.html

Para algo más actualizado tenemos que irnos a las diferentes webs de SAIH - Sistema Automático de Información Hidrológica:

https://www.miteco.gob.es/es/agua/temas/evaluacion-de-los-recursos-hidricos/saih.html

## Terminos

### ¿Qué es una cuenca hidrográfica?

Una cuenca hidrográfica es una unidad geográfica que agrupa todas las aguas que fluyen hacia un mismo río o sistema de ríos. Es decir, toda el agua que cae en esa área acaba desembocando en un mismo punto (generalmente el mar, a través de un río principal).

En España, la gestión del agua se organiza principalmente por cuencas hidrográficas, y no directamente por comunidad autónoma. Sin embargo, estas cuencas sí se solapan con varias comunidades y provincias.

### Qué cuencas tenemos

| Cuenca                                                       | Río principal | Confederación Hidrográfica                |
| ------------------------------------------------------------ | ------------- | ----------------------------------------- |
| Cuenca del Ebro                                              | Ebro          | CHE (Confederación Hidrográfica del Ebro) |
| Cuenca del Tajo                                              | Tajo          | CHT (Tajo)                                |
| Cuenca del Duero                                             | Duero         | CHD (Duero)                               |
| Cuenca del Guadalquivir                                      | Guadalquivir  | CHG (Guadalquivir)                        |
| Cuenca del Júcar                                             | Júcar         | CHJ                                       |
| Cuenca del Segura                                            | Segura        | CHS                                       |
| Cuencas internas de Cataluña, Galicia, País Vasco, Andalucía | Varios        | Gestionadas por las comunidades autónomas |

# Scraping

De cara a scraping por cada cuenca

## 🟡 Cantabrico

Su sitio oficial

https://www.chcantabrico.es/sai-sistema-automatico-de-informacion

La info de embalses

https://visor.saichcantabrico.es/

**A tener en cuenta**

Este hay que hacerlo con playwright o puppeteer y aque si entramos en la info y pinchamos en embalses y elegimos "tabla" no cambia la url de navegación.

Lo unico positivo esa tabla está en HTML

## 🟢 Miño Sil

Su sitio oficial

https://saih.chminosil.es/index.php?url=/datos/mapas/mapa:H1/area:HID/acc:

La info de embalses

https://saih.chminosil.es/index.php?url=/datos/mapas/mapa:H1/area:HID/acc:1

Este se puede hacer con cheerio, hay que buscar las entradas que pongan "embalse"

## 🟢 Duero

La info de embalses

https://www.saihduero.es/situacion-embalses

## 🟡 Tajo

Su sitio oficial

https://saihtajo.chtajo.es/

Info embalse (ojo durete)

https://saihtajo.chtajo.es/#nav

Con playwright

Hay que navegar a "tiempo real", de ahí sale un mapa, pero arriba pinchas en subcuencas y expandir, por cada una hay embalse y pinchando sale un modal con la info de cada embalse

... otra experiencia religiosa

## 🔴 Guadiana

Su sitio oficial

http://www.saihguadiana.com/

Caído cuando lo probé

## 🟢 Guadalquivir

Su sitio oficial

https://www.chguadalquivir.es/saih/

La info de embalses

https://www.chguadalquivir.es/saih/

Segur si, pero madre mía (tabla chusquera a la izquierda)

## 🔴 Segura

Su sitio oficial

https://www.chsegura.es/es/cuenca/redes-de-control/saih/

No he sido capaz de encontrar nada

## 🟡 Jucar

Su sitio oficial

https://saih.chj.es/chj/saih/

La info de embalses

https://saih.chj.es/chj/saih/resumenEmbalses

ojo hay que elegir embalses, despues resumen y ya sale una tabla

Hay que hacerlo con playwright

## 🟢 Ebro

Su sitio oficial

https://www.saihebro.com/homepage/estado-cuenca-ebro

La info embalses

https://www.saihebro.com/tiempo-real/mapa-embalses-HG-toda-la-cuenca

Si (tabla abajo)

## 🔴 Vasca

Su sitio oficial

https://www.uragentzia.euskadi.eus/inicio/

Lo que he encontrado es un PDF de 2018, si alguien se anima a investigar a ver si hay forma de encontrarlo

## 🔴 Catalana

Su sitio oficial

https://aplicacions.aca.gencat.cat/aetr/vishid/

No he encontrado, es un mapa, sacarlo del mapa creo que sería una "experiencia religiosa" con playwright

## Andalucía

http://www.redhidrosurmedioambiente.es/saih/

# Comunidad autonoma

Y el mapeo de embalses por comunidad autónoma y provincia

#### Andalucia

TODO: Comprobar si la lista esta completa

| ID Embalse | Embalse                 | Provincia | Comunidad Autónoma | Cuenca Hidrográfica    | Capacidad |
| ---------- | ----------------------- | --------- | ------------------ | ---------------------- | --------- |
| 51         | Benínar                 | Almería   | Andalucía          | Mediterránea Andaluza  | 63        |
| 118        | Cuevas de Almanzora     | Almería   | Andalucía          | Mediterránea Andaluza  | 161       |
|            | Isabel II - Nijar       | Almería   | Andalucía          |                        |           |
| 21         | Almodóvar               | Cádiz     | Andalucía          | Guadalete-Barbate      | 6         |
| 152        | Guadalcacín             | Cádiz     | Andalucía          | Guadalete-Barbate      | 800       |
| 350        | Zahara-El Gastor        | Cádiz     | Andalucía          | Guadalete-Barbate      | 223       |
| 21         | Los Hurones             | Cádiz     | Andalucía          | Guadalete-Barbate      | 135       |
| 58         | Bornos                  | Cádiz     | Andalucía          | Guadalete-Barbate      | 200       |
| 171        | Iznájar                 | Córdoba   | Andalucía          | Guadalquivir           | 920       |
| 376        | La Breña II             | Córdoba   | Andalucía          | Guadalquivir           | 823       |
| 242        | Puente Nuevo            | Córdoba   | Andalucía          | Guadalquivir           | 281       |
| 267        | San Rafael de Navallana | Córdoba   | Andalucía          | Guadalquivir           | 156       |
| 211        | Negratín                | Granada   | Andalucía          | Guadalquivir           | 571       |
| 115        | Cubillas                | Granada   | Andalucía          | Guadalquivir           | 14        |
| 247        | Quéntar                 | Granada   | Andalucía          | Guadalquivir           | 14        |
| 379        | Rules                   | Granada   | Andalucía          | Mediterránea Andaluza  | 111       |
| 100        | Chanza                  | Huelva    | Andalucía          | Guadiana               | 338       |
| 229        | Piedras                 | Huelva    | Andalucía          | Tinto, Odiel y Piedras | 60        |
| 113        | Corumbel Bajo           | Huelva    | Andalucía          | Tinto, Odiel y Piedras | 19        |
| 355        | Andévalo                | Huelva    | Andalucía          | Guadiana               | 634       |
| 4          | Aguascebas              | Jaén      | Andalucía          | Guadalquivir           | 6         |
| 316        | Tranco de Beas          | Jaén      | Andalucía          | Guadalquivir           | 506       |
| 148        | Giribaile               | Jaén      | Andalucía          | Guadalquivir           | 491       |
| 156        | Guadalmena              | Jaén      | Andalucía          | Guadalquivir           | 345       |
| 248        | Quiebrajano             | Jaén      | Andalucía          | Guadalquivir           | 33        |
| 347        | La Viñuela              | Málaga    | Andalucía          | Mediterránea Andaluza  | 165       |
| 154        | Guadalhorce-Guadalteba  | Málaga    | Andalucía          | Mediterránea Andaluza  | 279       |
| 108        | Conde de Guadalhorce    | Málaga    | Andalucía          | Mediterránea Andaluza  | 66        |
| 380        | Casasola                | Málaga    | Andalucía          | Mediterránea Andaluza  | 22        |
| 231        | El Pintado              | Sevilla   | Andalucía          | Guadalquivir           | 215       |
| 253        | Retortillo              | Sevilla   | Andalucía          | Guadalquivir           | 61        |
| 312        | Torre del Águila        | Sevilla   | Andalucía          | Guadalquivir           | 48        |
| 382        | Melonares               | Sevilla   | Andalucía          | Guadalquivir           | 186       |
||| Abrevadero | Almería | Andalucía | Mediterránea Andaluza | 1 |
||| Benínar | Almería | Andalucía | Mediterránea Andaluza | 63 |
||| Cuevas de Almanzora | Almería | Andalucía | Mediterránea Andaluza | 161 |
||| Isabel II (Níjar) | Almería | Andalucía | Mediterránea Andaluza | 14 |
||| Santisteban del Puerto | Almería | Andalucía | Mediterránea Andaluza | 0 |
||| Almodóvar | Cádiz | Andalucía | Guadalete-Barbate | 6 |
||| Barbate | Cádiz | Andalucía | Guadalete-Barbate | 230 |
||| Bornos | Cádiz | Andalucía | Guadalete-Barbate | 200 |
||| Celemín | Cádiz | Andalucía | Guadalete-Barbate | 24 |
||| Fresneda | Cádiz | Andalucía | Guadalete-Barbate | 0 |
||| Guadalcacín | Cádiz | Andalucía | Guadalete-Barbate | 800 |
||| Guadarranque | Cádiz | Andalucía | Mediterránea Andaluza | 79 |
||| Los Hurones | Cádiz | Andalucía | Guadalete-Barbate | 135 |
||| Melonares | Cádiz | Andalucía | Guadalquivir | 0 |
||| Montejaque | Cádiz | Andalucía | Guadalete-Barbate | 4 |
||| Zahara-El Gastor | Cádiz | Andalucía | Guadalete-Barbate | 223 |
||| Bembézar | Córdoba | Andalucía | Guadalquivir | 0 |
||| Cordobilla | Córdoba | Andalucía | Guadalquivir | 1 |
||| Guadalmellato | Córdoba | Andalucía | Guadalquivir | 147 |
||| Guadanuño | Córdoba | Andalucía | Guadalquivir | 1 |
||| Guadiato | Córdoba | Andalucía | Guadalquivir | 1 |
||| Iznájar | Córdoba | Andalucía | Guadalquivir | 920 |
||| La Breña II | Córdoba | Andalucía | Guadalquivir | 823 |
||| Martín Gonzalo | Córdoba | Andalucía | Guadalquivir | 1 |
||| Puente Nuevo | Córdoba | Andalucía | Guadalquivir | 281 |
||| San Rafael de Navallana | Córdoba | Andalucía | Guadalquivir | 156 |
||| Sierra Boyera | Córdoba | Andalucía | Guadalquivir | 41 |
||| Vadomojón | Córdoba | Andalucía | Guadalquivir | 164 |
||| Yeguas | Córdoba | Andalucía | Guadalquivir | 0 |
||| Alhama de Granada | Granada | Andalucía | Guadalquivir | 0 |
||| Béznar | Granada | Andalucía | Guadalquivir | 69 |
||| Canales | Granada | Andalucía | Guadalquivir | 72 |
||| Colomera | Granada | Andalucía | Guadalquivir | 40 |
||| Cubillas | Granada | Andalucía | Guadalquivir | 14 |
||| Francisco Abellán | Granada | Andalucía | Guadalquivir | 11 |
||| Los Bermejales | Granada | Andalucía | Guadalquivir | 106 |
||| Negratín | Granada | Andalucía | Guadalquivir | 571 |
||| Portillo | Granada | Andalucía | Guadalquivir | 0 |
||| Quéntar | Granada | Andalucía | Guadalquivir | 14 |
||| Rules | Granada | Andalucía | Mediterránea Andaluza | 111 |
||| San Clemente | Granada | Andalucía | Guadalquivir | 20 |
||| Alcalá del Río | Huelva | Andalucía | Guadalquivir | 0 |
||| Andévalo | Huelva | Andalucía | Guadiana | 634 |
||| Chanza | Huelva | Andalucía | Guadiana | 338 |
||| Corumbel Bajo | Huelva | Andalucía | Tinto, Odiel y Piedras | 19 |
||| Piedras | Huelva | Andalucía | Tinto, Odiel y Piedras | 60 |
||| Tinto, Odiel y Piedras | Huelva | Andalucía | Tinto, Odiel y Piedras | 0 |
||| Aguascebas | Jaén | Andalucía | Guadalquivir | 6 |
||| Anchuricas | Jaén | Andalucía | Guadalquivir | 21 |
||| Doña Aldonza | Jaén | Andalucía | Guadalquivir | 8 |
||| Fernandina | Jaén | Andalucía | Guadalquivir | 165 |
||| Giribaile | Jaén | Andalucía | Guadalquivir | 491 |
||| Guadalén | Jaén | Andalucía | Guadalquivir | 159 |
||| Guadalmena | Jaén | Andalucía | Guadalquivir | 345 |
||| Jándula | Jaén | Andalucía | Guadalquivir | 322 |
||| La Bolera | Jaén | Andalucía | Guadalquivir | 8 |
||| La Fernandina | Jaén | Andalucía | Guadalquivir | 165 |
||| Lancha del Genil | Jaén | Andalucía | Guadalquivir | 0 |
||| Los Moros | Jaén | Andalucía | Guadalquivir | 3 |
||| María Cristina | Jaén | Andalucía | Guadalquivir | 0 |
||| Montillana | Jaén | Andalucía | Guadalquivir | 0 |
||| Pedrera | Jaén | Andalucía | Guadalquivir | 0 |
||| Pedro Marín | Jaén | Andalucía | Guadalquivir | 80 |
||| Quiebrajano | Jaén | Andalucía | Guadalquivir | 33 |
||| Rumblar | Jaén | Andalucía | Guadalquivir | 88 |
||| Tranco de Beas | Jaén | Andalucía | Guadalquivir | 506 |
||| Vadocañas | Jaén | Andalucía | Guadalquivir | 168 |
||| Víboras | Jaén | Andalucía | Guadalquivir | 11 |
||| Yeguas | Jaén | Andalucía | Guadalquivir | 0 |
||| Zocueca | Jaén | Andalucía | Guadalquivir | 0 |
||| Casasola | Málaga | Andalucía | Mediterránea Andaluza | 22 |
||| Conde de Guadalhorce | Málaga | Andalucía | Mediterránea Andaluza | 66 |
||| Guadalhorce-Guadalteba | Málaga | Andalucía | Mediterránea Andaluza | 279 |
||| Guadalteba | Málaga | Andalucía | Mediterránea Andaluza | 0 |
||| La Concepción | Málaga | Andalucía | Mediterránea Andaluza | 62 |
||| La Viñuela | Málaga | Andalucía | Mediterránea Andaluza | 165 |
||| Limonero | Málaga | Andalucía | Mediterránea Andaluza | 22 |
||| Nuevo | Málaga | Andalucía | Mediterránea Andaluza | 0 |
||| San Juan de la Niña | Málaga | Andalucía | Mediterránea Andaluza | 0 |
||| Cabezas de Arjona | Sevilla | Andalucía | Guadalquivir | 0 |
||| Cala | Sevilla | Andalucía | Guadalquivir | 56 |
||| El Pintado | Sevilla | Andalucía | Guadalquivir | 215 |
||| El Retortillo | Sevilla | Andalucía | Guadalquivir | 61 |
||| Gergal | Sevilla | Andalucía | Guadalquivir | 35 |
||| Huesna | Sevilla | Andalucía | Guadalquivir | 19 |
||| José Torán | Sevilla | Andalucía | Guadalquivir | 0 |
||| La Minilla | Sevilla | Andalucía | Guadalquivir | 63 |
||| Melonares | Sevilla | Andalucía | Guadalquivir | 186 |
||| Rivera de Huelva | Sevilla | Andalucía | Guadalquivir | 24 |
||| Torrevieja | Sevilla | Andalucía | Guadalquivir | 0 |
||| Torre del Águila | Sevilla | Andalucía | Guadalquivir | 48 |
||| Zufre | Sevilla | Andalucía | Tinto, Odiel y Piedras | 0 |

#### Extremadura

| Embalse         | Provincia | Comunidad Autónoma |
| --------------- | --------- | ------------------ |
| La Serena       | Badajoz   | Extremadura        |
| Cíjara          | Badajoz   | Extremadura        |
| Orellana        | Badajoz   | Extremadura        |
| García de Sola  | Badajoz   | Extremadura        |
| Zújar           | Badajoz   | Extremadura        |
| Alange          | Badajoz   | Extremadura        |
| Los Canchales   | Badajoz   | Extremadura        |
| Proserpina      | Badajoz   | Extremadura        |
| Cornalvo        | Badajoz   | Extremadura        |
| Tentudía        | Badajoz   | Extremadura        |
| Alcántara       | Cáceres   | Extremadura        |
| Gabriel y Galán | Cáceres   | Extremadura        |
| Valdecañas      | Cáceres   | Extremadura        |
| Cedillo         | Cáceres   | Extremadura        |
| Borbollón       | Cáceres   | Extremadura        |
| Portaje         | Cáceres   | Extremadura        |
| Rivera de Gata  | Cáceres   | Extremadura        |
| Guadiloba       | Cáceres   | Extremadura        |
| Jerte-Plasencia | Cáceres   | Extremadura        |
| Valdeobispo     | Cáceres   | Extremadura        |

#### Murcia

| Embalse          | Ubicación    | Comunidad Autónoma |
| ---------------- | ------------ | ------------------ |
| Alfonso XIII     | Calasparra   | Región de Murcia   |
| Algeciras        | Lorca        | Región de Murcia   |
| Argos            | Cehegín      | Región de Murcia   |
| La Cierva        | Mula         | Región de Murcia   |
| Puentes          | Lorca        | Región de Murcia   |
| Santomera        | Santomera    | Región de Murcia   |
| Valdeinfierno    | Lorca        | Región de Murcia   |
| Carcabo          | Moratalla    | Región de Murcia   |
| Doña Ana         | Fuente Álamo | Región de Murcia   |
| El Morrón        | Moratalla    | Región de Murcia   |
| José Bautista    | Moratalla    | Región de Murcia   |
| La Risca         | Moratalla    | Región de Murcia   |
| Los Rodeos       | Moratalla    | Región de Murcia   |
| Mayés            | Moratalla    | Región de Murcia   |
| Menjú            | Moratalla    | Región de Murcia   |
| Moratalla        | Moratalla    | Región de Murcia   |
| Ojos             | Murcia       | Región de Murcia   |
| Pliego           | Pliego       | Región de Murcia   |
| Rambla del Judío | Murcia       | Región de Murcia   |
| Rambla del Moro  | Murcia       | Región de Murcia   |

#### Castilla la mancha

| Embalse              | Provincia   | Comunidad Autónoma |
| -------------------- | ----------- | ------------------ |
| Almansa              | Albacete    | Castilla-La Mancha |
| Talave               | Albacete    | Castilla-La Mancha |
| Fuensanta            | Albacete    | Castilla-La Mancha |
| Camarillas           | Albacete    | Castilla-La Mancha |
| El Cenajo            | Albacete    | Castilla-La Mancha |
| Turillas             | Albacete    | Castilla-La Mancha |
| Laguna de Pétrola    | Albacete    | Castilla-La Mancha |
| Laguna del Salobral  | Albacete    | Castilla-La Mancha |
| Laguna de Navalcudia | Albacete    | Castilla-La Mancha |
| Lagunas de Ruidera   | Albacete    | Castilla-La Mancha |
| Peñarroya            | Ciudad Real | Castilla-La Mancha |
| La Cabezuela         | Ciudad Real | Castilla-La Mancha |
| Gasset               | Ciudad Real | Castilla-La Mancha |
| El Vicario           | Ciudad Real | Castilla-La Mancha |
| Montoro              | Ciudad Real | Castilla-La Mancha |
| Torre de Abraham     | Ciudad Real | Castilla-La Mancha |
| Los Muleros          | Ciudad Real | Castilla-La Mancha |
| Guadalmena           | Ciudad Real | Castilla-La Mancha |
| Cíjara               | Ciudad Real | Castilla-La Mancha |
| Molino de la Chincha | Cuenca      | Castilla-La Mancha |
| Buendía              | Cuenca      | Castilla-La Mancha |
| La Toba              | Cuenca      | Castilla-La Mancha |
| Alarcón              | Cuenca      | Castilla-La Mancha |
| Contreras            | Cuenca      | Castilla-La Mancha |
| Los Muleros          | Cuenca      | Castilla-La Mancha |
| Laguna del Hito      | Cuenca      | Castilla-La Mancha |
| Mar de Castilla      | Cuenca      | Castilla-La Mancha |
| Entrepeñas           | Guadalajara | Castilla-La Mancha |
| Buendía              | Guadalajara | Castilla-La Mancha |
| La Tajera            | Guadalajara | Castilla-La Mancha |
| Pálmaces             | Guadalajara | Castilla-La Mancha |
| Alcorlo              | Guadalajara | Castilla-La Mancha |
| El Vado              | Guadalajara | Castilla-La Mancha |
| Beleña               | Guadalajara | Castilla-La Mancha |
| La Portiña           | Toledo      | Castilla-La Mancha |
| Rosarito             | Toledo      | Castilla-La Mancha |
| Navalcán             | Toledo      | Castilla-La Mancha |
| Azután               | Toledo      | Castilla-La Mancha |
| Cazalegas            | Toledo      | Castilla-La Mancha |
| Castrejón            | Toledo      | Castilla-La Mancha |
| La Vega del Jabalón  | Toledo      | Castilla-La Mancha |
| El Torcón            | Toledo      | Castilla-La Mancha |
| Peñarroya            | Toledo      | Castilla-La Mancha |
| Valdecañas           | Toledo      | Castilla-La Mancha |
| Laguna de Taray      | Toledo      | Castilla-La Mancha |

#### Comunidad Valenciana

| Embalse          | Provincia | Comunidad Autónoma   |
| ---------------- | --------- | -------------------- |
| Amadorio         | Alicante  | Comunidad Valenciana |
| Beniarrés        | Alicante  | Comunidad Valenciana |
| La Pedrera       | Alicante  | Comunidad Valenciana |
| Guadalest        | Alicante  | Comunidad Valenciana |
| Crevillente      | Alicante  | Comunidad Valenciana |
| Tibi             | Alicante  | Comunidad Valenciana |
| Ulldecona        | Castellón | Comunidad Valenciana |
| María Cristina   | Castellón | Comunidad Valenciana |
| Sichar           | Castellón | Comunidad Valenciana |
| Arenós           | Castellón | Comunidad Valenciana |
| Regajo           | Castellón | Comunidad Valenciana |
| Alcora           | Castellón | Comunidad Valenciana |
| Benagéber        | Valencia  | Comunidad Valenciana |
| Bellús           | Valencia  | Comunidad Valenciana |
| Forata           | Valencia  | Comunidad Valenciana |
| Buseo            | Valencia  | Comunidad Valenciana |
| Contreras        | Valencia  | Comunidad Valenciana |
| Cortes II        | Valencia  | Comunidad Valenciana |
| El Naranjero     | Valencia  | Comunidad Valenciana |
| Escalona         | Valencia  | Comunidad Valenciana |
| Loriguilla       | Valencia  | Comunidad Valenciana |
| Tous - La Ribera | Valencia  | Comunidad Valenciana |
| Embarcaderos     | Valencia  | Comunidad Valenciana |

## Castilla y León

| Embalse               | Provincia  | Comunidad Autónoma |
| --------------------- | ---------- | ------------------ |
| Barrios de Luna       | León       | Castilla y León    |
| Riaño                 | León       | Castilla y León    |
| Porma                 | León       | Castilla y León    |
| Villameca             | León       | Castilla y León    |
| Bárcena               | León       | Castilla y León    |
| Camporredondo         | Palencia   | Castilla y León    |
| Compuerto             | Palencia   | Castilla y León    |
| Cervera-Ruesga        | Palencia   | Castilla y León    |
| La Requejada          | Palencia   | Castilla y León    |
| Aguilar de Campoo     | Palencia   | Castilla y León    |
| Santa Teresa          | Salamanca  | Castilla y León    |
| Irueña                | Salamanca  | Castilla y León    |
| Águeda                | Salamanca  | Castilla y León    |
| Castro de las Cogotas | Ávila      | Castilla y León    |
| Linares del Arroyo    | Segovia    | Castilla y León    |
| El Pontón Alto        | Segovia    | Castilla y León    |
| Cuerda del Pozo       | Soria      | Castilla y León    |
| Arlanzón              | Burgos     | Castilla y León    |
| Úzquiza               | Burgos     | Castilla y León    |
| San José              | Valladolid | Castilla y León    |
| Ricobayo              | Zamora     | Castilla y León    |
| Villalcampo           | Zamora     | Castilla y León    |
| Almendra              | Salamanca  | Castilla y León    |
| Saucelle              | Salamanca  | Castilla y León    |
| Aldeadávila           | Salamanca  | Castilla y León    |
| Castro                | Zamora     | Castilla y León    |

#### Madrid

| Embalse            | Provincia | Comunidad Autónoma  |
| ------------------ | --------- | ------------------- |
| El Atazar          | Madrid    | Comunidad de Madrid |
| Santillana         | Madrid    | Comunidad de Madrid |
| Valmayor           | Madrid    | Comunidad de Madrid |
| El Vado            | Madrid    | Comunidad de Madrid |
| Pinilla            | Madrid    | Comunidad de Madrid |
| Navacerrada        | Madrid    | Comunidad de Madrid |
| La Jarosa          | Madrid    | Comunidad de Madrid |
| Pedrezuela         | Madrid    | Comunidad de Madrid |
| Navalegas          | Madrid    | Comunidad de Madrid |
| Puentes Viejas     | Madrid    | Comunidad de Madrid |
| Riosequillo        | Madrid    | Comunidad de Madrid |
| El Villar          | Madrid    | Comunidad de Madrid |
| Manzanares el Real | Madrid    | Comunidad de Madrid |
| Navalmedio         | Madrid    | Comunidad de Madrid |

#### Aragón

| Embalse        | Provincia | Comunidad Autónoma |
| -------------- | --------- | ------------------ |
| Mequinenza     | Zaragoza  | Aragón             |
| Mediano        | Huesca    | Aragón             |
| El Grado       | Huesca    | Aragón             |
| La Tranquera   | Zaragoza  | Aragón             |
| La Sotonera    | Huesca    | Aragón             |
| Canelles       | Huesca    | Aragón             |
| Barasona       | Huesca    | Aragón             |
| Vadiello       | Huesca    | Aragón             |
| La Peña        | Huesca    | Aragón             |
| Llauset        | Huesca    | Aragón             |
| Escales        | Huesca    | Aragón             |
| Calanda        | Teruel    | Aragón             |
| Santolea       | Teruel    | Aragón             |
| Cueva Foradada | Teruel    | Aragón             |
| Lechago        | Teruel    | Aragón             |
| Maidevera      | Zaragoza  | Aragón             |
| Moneva         | Zaragoza  | Aragón             |
| La Loteta      | Zaragoza  | Aragón             |
| Mezalocha      | Zaragoza  | Aragón             |
| Ardisa         | Zaragoza  | Aragón             |
| El Val         | Zaragoza  | Aragón             |
| Aliaga         | Teruel    | Aragón             |
| Almochuel      | Zaragoza  | Aragón             |
| Arguis         | Huesca    | Aragón             |
| Montearagón    | Huesca    | Aragón             |
| San Salvador   | Huesca    | Aragón             |
| Santa Ana      | Huesca    | Aragón             |
| Lanuza         | Huesca    | Aragón             |
| Baserca        | Huesca    | Aragón             |
| Las Torcas     | Zaragoza  | Aragón             |
| Las Parras     | Teruel    | Aragón             |
| Las Fitas      | Zaragoza  | Aragón             |
| El Vado        | Zaragoza  | Aragón             |

#### Cataluña

| Embalse              | Provincia | Comunidad Autónoma |
| -------------------- | --------- | ------------------ |
| Sau                  | Barcelona | Cataluña           |
| La Baells            | Barcelona | Cataluña           |
| La Llosa del Cavall  | Lleida    | Cataluña           |
| Sant Ponç            | Lleida    | Cataluña           |
| Talarn (Sant Antoni) | Lleida    | Cataluña           |
| Camarasa             | Lleida    | Cataluña           |
| Rialb                | Lleida    | Cataluña           |
| Oliana               | Lleida    | Cataluña           |
| Santa Anna           | Lleida    | Cataluña           |
| Escales              | Lleida    | Cataluña           |
| Cavallers            | Lleida    | Cataluña           |
| Susqueda             | Girona    | Cataluña           |
| Boadella             | Girona    | Cataluña           |
| Darnius              | Girona    | Cataluña           |

#### La Rioja

| Embalse                               | Provincia | Comunidad Autónoma |
| ------------------------------------- | --------- | ------------------ |
| González Lacasa (Ortigosa de Cameros) | La Rioja  | La Rioja           |
| Pajares                               | La Rioja  | La Rioja           |
| Mansilla                              | La Rioja  | La Rioja           |
| Enciso                                | La Rioja  | La Rioja           |
| Terroba                               | La Rioja  | La Rioja           |

#### Galicia

| Embalse          | Provincia    | Comunidad Autónoma |
| ---------------- | ------------ | ------------------ |
| Belesar          | Lugo         | Galicia            |
| Peares           | Lugo/Ourense | Galicia            |
| Portodemouros    | A Coruña     | Galicia            |
| Castrelo de Miño | Ourense      | Galicia            |
| As Conchas       | Ourense      | Galicia            |
| Salas            | Lugo         | Galicia            |
| Vilasouto        | Lugo         | Galicia            |
| Prada            | Ourense      | Galicia            |
| Santo Estevo     | Ourense      | Galicia            |
| San Martiño      | Ourense      | Galicia            |
| Bao              | Lugo         | Galicia            |
| A Baxe           | Pontevedra   | Galicia            |
| Eiras            | Pontevedra   | Galicia            |
| Zamáns           | Pontevedra   | Galicia            |
| Cecebre          | A Coruña     | Galicia            |
| Fervenza         | A Coruña     | Galicia            |
| Santa Uxía       | A Coruña     | Galicia            |

#### Asturias

| Embalse                   | Provincia | Comunidad Autónoma |
| ------------------------- | --------- | ------------------ |
| Tanes                     | Asturias  | Asturias           |
| Rioseco                   | Asturias  | Asturias           |
| San Andrés de los Tacones | Asturias  | Asturias           |
| Arbón                     | Asturias  | Asturias           |
| La Barca                  | Asturias  | Asturias           |
| Salime                    | Asturias  | Asturias           |
| Doiras                    | Asturias  | Asturias           |

#### Cantabria

| Embalse        | Provincia | Comunidad Autónoma |
| -------------- | --------- | ------------------ |
| Ebro (Reinosa) | Cantabria | Cantabria          |
| Alsa           | Cantabria | Cantabria          |
| Mediajo Frío   | Cantabria | Cantabria          |
| La Cohilla     | Cantabria | Cantabria          |

#### Pais vasco

| Embalse          | Provincia | Comunidad Autónoma |
| ---------------- | --------- | ------------------ |
| Ullibarri-Gamboa | Álava     | País Vasco         |
| Urrunaga         | Álava     | País Vasco         |
| Albina           | Álava     | País Vasco         |
| San Pedro        | Álava     | País Vasco         |
| Artiba           | Vizcaya   | País Vasco         |
| Oiola            | Vizcaya   | País Vasco         |
| Nocedal          | Vizcaya   | País Vasco         |
| Aixola           | Gipuzkoa  | País Vasco         |
| Urkulu           | Gipuzkoa  | País Vasco         |
| Barrendiola      | Gipuzkoa  | País Vasco         |
| Ibai-Eder        | Gipuzkoa  | País Vasco         |

#### Navarra

| Embalse     | Provincia | Comunidad Autónoma |
| ----------- | --------- | ------------------ |
| Yesa        | Navarra   | Navarra            |
| Itoiz       | Navarra   | Navarra            |
| Eugui       | Navarra   | Navarra            |
| Alloz       | Navarra   | Navarra            |
| Mendillorri | Navarra   | Navarra            |
| Irabia      | Navarra   | Navarra            |

#### Islas Canarias

| Embalse                 | Isla         | Comunidad Autónoma |
| ----------------------- | ------------ | ------------------ |
| Soria                   | Gran Canaria | Islas Canarias     |
| Chira                   | Gran Canaria | Islas Canarias     |
| Cueva de las Niñas      | Gran Canaria | Islas Canarias     |
| Ayagaures               | Gran Canaria | Islas Canarias     |
| Fataga                  | Gran Canaria | Islas Canarias     |
| El Mulato               | Gran Canaria | Islas Canarias     |
| El Palmar               | Tenerife     | Islas Canarias     |
| Valle Molina            | Tenerife     | Islas Canarias     |
| San Antonio             | Tenerife     | Islas Canarias     |
| Montaña de Taco         | Tenerife     | Islas Canarias     |
| Dos Pinos               | La Palma     | Islas Canarias     |
| La Laguna de Barlovento | La Palma     | Islas Canarias     |
| Las Lomadas             | La Palma     | Islas Canarias     |
| El Paso                 | La Palma     | Islas Canarias     |

#### Baleares

| Embalse   | Isla     | Comunidad Autónoma |
| --------- | -------- | ------------------ |
| Cúber     | Mallorca | Islas Baleares     |
| Gorg Blau | Mallorca | Islas Baleares     |

#### Ceuta y Melilla

| Embalse                | Ciudad Autónoma | Comunidad Autónoma |
| ---------------------- | --------------- | ------------------ |
| Embalse del Infierno   | Ceuta           | Ceuta              |
| Embalse de Renegado    | Ceuta           | Ceuta              |
| Embalse de las Adelfas | Melilla         | Melilla            |
