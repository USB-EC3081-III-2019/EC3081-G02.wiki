El proyecto de curso, constituía en la realización de un invernadero autónomo, el cuál fue distribuido en tres (3) partes las cuales consistían en:

*** Riego (Grupo #1)**
*** Irradiación (Grupo #2)**
*** Temperatura (Grupo #3)**
 
Siendo nuestro grupo el Nro.3, la parte del proyecto que se debe realizar es el control automático y manual de la luz incidente dentro del invernadero, siendo la misma clasificada como:
**1. Natural**
**2. Artificial (Automático)**
**3. Artificial (Manual)**
La luz natural: Es aquella proveniente de los rayos solares. La luz es uno de los factores más importantes que regulan el crecimiento y desarrollo de las plantas. Sin embargo, el aumento de la radiación ultravioleta debido a la acción antropogénica puede tener un impacto negativo en éstas, provocando una disminución de la fotosíntesis y de la producción de biomasa. Esta radiación puede además causar daño en distintas biomoléculas, entre la cuales la más importante es el DNA. 
El control de dicha fuente de Luz será mediante persianas, las cuales podrán ser manipuladas a través de un servo motor. Dicho servo, contará con tres (3) modalidades:
**•	Cerrado (LOW): 0°**
**•	Abierto (MED): 90°**
**•	Totalmente abierto (HIG): 180°**
Dichos ángulos, tienen un tiempo o Doy Cicle el cual se podrá apreciar en los códigos que se encuentran en la WiKI.

**La luz artificial:** Ciertas plantas, necesitan de una iluminación prolongada para un mejor proceso de crecimiento (fotosíntesis), de esta manera, nos preguntamos ¿cómo podemos hacer para mantener cierto nivel de flujo luminoso dentro del invernadero?
La solución más obvia y teniendo en cuenta el punto principal del proyecto, es la implementación de una luminaria crepuscular:

**¿Qué es una luminaria crepuscular?**
Una luminaria o interruptor crepuscular, básicamente es y consiste en un sensor compuesto por una Fotorresistencia el cual como todo transductor, su principal función es convertir las variables externas en variables analógicas, en este caso, se convierte los lúmenes en una diferencia de voltaje. Dicho proceso nos ayuda a decidir automáticamente cuando encender las luces del invernadero y cuando apagarlas, teniendo en cuenta un umbral y un tiempo de espera ya que no se debe activar con el paso de cualquier objeto sobre su superficie, solo cuando el nivel de luminosidad externa desciende del umbral establecido.
De esta manera tendríamos control automático de la luminancia del ambiente.

**Artificial (Manual):** Esta es la tercera opción válida al usuario, la misma consiste en un interruptor común, el cual mediante un relé y un pulso indicado por el usuario, se pueden encender las luminarias. 

**¿Ventajas?**
La posible ventaja que esto nos puede brindar es que no es necesario la configuración para ciertas temporadas del año, principalmente antes del solsticio de verano (Primera mitad del Año).

**¿Desventajas?**
Se requiere de un operador el cual de él pulso de encendido, dicho proceso le resta autonomía al sistema del invernadero.


**Bonus:**
Adicionalmente, se hizo uso de un PIR el cual tiene como principal función la detección de movimiento. Sin embargo, no es una detección de objeto ya que detecta es la presencia de mediante el espectro electromagnético, es decir, su detección se basa en el calor. Adicionalmente, no solo detecta el calor o movimiento que tiene en frente, a través de una cúpula de reflexión la cual le otorga mayor campo de detección. Adicionalmente, se le incorporó un buzzer con su driver respectivo el cual complementa el sistema de alarma, el cual cuenta con un tono a decibeles insoportables. 
El conjunto de sensores y actuadores descritos anteriormente, aglomeran la automatización de Irradiación en un invernadero, teniendo en claro este principio y la explicación. Se procedió a realizar el código e incorporación en una interfaz la cual será explicada en próximos documentos.



