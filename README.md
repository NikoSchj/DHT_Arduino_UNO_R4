# DHT_Arduino_UNO_R4

Dette program har til formål at finde temperaturen og fugtighed inde i et rum vha. en DHT 11 sensor. 
Programmet er lavet til en 32bit processer og bliver oprindeligt kørt på en Arduino UNO R4 mikrocontroller.
Det er blevet lavet med platformio men det ville også kunne køres på Arduinos egen IDE.

DHT11 sender sine målinger som 40 bits over en datapin: 8 bit heltal og 8 bit decimal for luftfugtighed, 8 bit heltal og 8 bit decimal for temperatur, samt 8 bit checksum. 
Programmet måler længden af hver HIGH-puls for at afgøre, om en bit er 0 eller 1, samler bitsene til bytes og kontrollerer checksummen. 
Til sidst omregnes dataene til temperatur (°C) og relativ luftfugtighed (%RH), som vises i Serial Monitor.

Programmet gør også brug af en interrupt, som fungere som en knap der kan trykkes på, og ændre om der vises fugtighed eller temperatur på serial monitoren

Programmet bruger et switch case statement til at fange de væsentligste fejl, og vil returnere en string af karaktere, med en fejl besked, i stedet de for korupte data eller tilfældige numre.


