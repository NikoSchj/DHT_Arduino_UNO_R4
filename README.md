# DHT_Arduino_UNO_R4

Dette program har til formål at finde temperaturen og fugtighed inde i et rum vha. en DHT 11 sensor. 
Programmet er lavet til en 32bit processer og bliver oprindeligt kørt på en Arduino UNO R4 mikrocontroller.
Det er blevet lavet med platformio men det ville også kunne køres på Arduinos egen IDE.

DHT 11 sender dens data i 40 bits som programmet så laver om til læselige data, og displayer dem i serial monitoren.

Programmet bruger et switch case statement til at fange de væsentligste fejl, og vil returnere en string af karaktere, med en fejl besked, i stedet de for korupte data eller tilfældige numre.


