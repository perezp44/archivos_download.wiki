## Homework

Para afianzar los conocimientos impartidos en el curso puede estar bien utilizar los datos sobre premios Nobel del proyecto [TidyTuesday](https://github.com/rfordatascience/tidytuesday).

- Los datos están [aquí](https://github.com/rfordatascience/tidytuesday/tree/master/data/2019/2019-05-14)


### Ayuda

Si necesitas ayuda/inspiración, mucha gente twitea su trabajo bajo el hastag [#tidytuesday](https://twitter.com/hashtag/tidytuesday). En concreto, puedes usar alguno de estos tweets:   
- https://twitter.com/hashtag/tidytuesday  
- https://twitter.com/PBecciu/status/1128345721634197505  
- https://twitter.com/CapandChange/status/1128380077690032128  
- https://twitter.com/jon_cole/status/1128326024792383488  
- https://twitter.com/FiskerBang/status/1128198912827895808  
- https://twitter.com/IamMRWani/status/1128190807620481024  
- https://twitter.com/dataknut/status/1128164352308072449  
- https://twitter.com/geokaramanis/status/1128391346597847040  
- https://twitter.com/oranwutan/status/1128643059116322817/photo/1   
- https://twitter.com/srini_meen/status/1129571132582060033/photo/1
   

Aqui teneis 2 análisis en un formato que os sonará:    
- https://nbviewer.jupyter.org/github/shantel-martinez/shantel-martinez.github.io/blob/master/Rmd%20Protocols/TidyTuesdayWk20.html     
- https://dataknut.github.io/tidytuesday/2019-05-14.html    



Generalmente [David Robinson](http://varianceexplained.org/) hace un screencast. [Aquí](https://www.youtube.com/channel/UCeiiqmVK07qhY-wvg3IZiZQ) está su canal de youtube. El screencast sobre los premios Nobel está [aquí](https://www.youtube.com/watch?v=yWSpLfmES7w).


Además, en Kaggle ya hubo una competición con estos datos: https://www.kaggle.com/nobelfoundation/nobel-laureates   . Hay 30 kernels o trabajos entregados, algunos hechos en R, otros en phyton. Aqui puedes verlos: https://www.kaggle.com/nobelfoundation/nobel-laureates/kernels


Pero si os habeis dado cuenta los datos van hasta 2016. ¿Cómo buscamos los datos de los Nobel de 2017 y 2018? **[Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page) is the answer** . Concretamente [aqui](https://query.wikidata.org/#SELECT%20DISTINCT%20%3Fperson%20%3FpersonLabel%20%3FawardLabel%20%3Fyear%20%3Ffecha_de_nacimiento%20%3Ffecha_de_fallecimiento%20%3F_image%20%3Focupaci_n%20%3Focupaci_nLabel%20WHERE%20%7B%0A%20%20%20%20%3Fperson%20p%3AP166%20%3Fstatement.%0A%20%20%20%20%3Fstatement%20ps%3AP166%20%3Faward.%0A%20%20%20%20%3Faward%20wdt%3AP31%20wd%3AQ7191.%0A%20%20%20%20OPTIONAL%20%7B%0A%20%20%20%20%20%20%20%20%3Fstatement%20pq%3AP585%20%3Fdate.%0A%20%20%20%20%20%20%20%20BIND%28YEAR%28%3Fdate%29%20AS%20%3Fyear%29%0A%20%20%20%20%7D%0A%20%20%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22.%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3Fperson%20wdt%3AP569%20%3Ffecha_de_nacimiento.%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3Fperson%20wdt%3AP570%20%3Ffecha_de_fallecimiento.%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3Fperson%20wdt%3AP18%20%3F_image.%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3Fperson%20wdt%3AP101%20%3Focupaci_n.%20%7D%0A%7D%0AORDER%20BY%20DESC%20%28%3Fyear%29%20%28%3FawardLabel%29) esta la respuesta, bueno en realidad para obtener la respuesta hay que ejecutar la consulta dándole al "Play".

Además, hablando de premmios Nobel, seguro que en unos añitos NV, al igual que Dylan, consigue uno, aunque sea el de Física.




