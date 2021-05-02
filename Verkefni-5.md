### 5.1 Interrupts (2%) 
1. Forrit byrjar en ef að t.d þriðja fallið kallar á interupt þá fer interupt í gang og þegar að það er búið heldur forritið áfram til fjórða fallið

2. Skyldi maður vilja fá tilkynningu frá tölvupósti þá væri það hægt að nota interupt til þess að spila versta hljóðið í heiminum í símann sinn

3. Volatile breytur eru notaðar til þess að segja það að gildið getur breyst hvenar sem er 
### 5.2 SPI samskiptastaðallinn. (1%)

1. Allir samskiptastaðilar sem deila sömu klukku signal eru samstillt

 2.Masterinn sendir gögn með einu bit í einu í gegnum mosi línuna, slaveinn getur líka sent til baka í gegnum miso línuna
 SCLK er línan fyrir klukkuna og SS/CS er lína fyrir meistarann til þess að velja á hvaða slave gögnin fara til


 3.SPI er næstum með helmingið hraðari data transfer heldur en l2c og það eru engir start og stop bitar heldur þá geta gögn haldið áfram að 
 streyma
 en ókostanir eru þessir, SPi lefyr bara 1 master, það er ekkert error check og ekkert kerfi til þess að skoða hvort að gögn hafa komist að hinu tækinu 
### 5.4 Þráðlaus samskipti tveggja Arduino með notkun nRF24L01 (í eina átt) (3%) 
Það vantar blað með nafni og myndbandið er bara í 2 sekúndur, hafði ekki tekið fullt myndband
https://youtu.be/mRU1cKKiBiQ 
https://lastminuteengineers.com/nrf24l01-arduino-wireless-communication/
### 5.6 Inter-Integrated Circuit (I2C) Protocol (1%)
1. Masterinn sendir addressuna sem að hann vill tala við á alla
 slaveana og allir slaveanir kíkja hvort að addressan passar við
 þeirra eða ekki og ef að addressan er rétt þá sendist lá volta
 ACK biti til baka til meistarans
2. 8 bita
3. l2c styður marga mastera og marga slavea
### 5.7. I2C með tvo Arduino (3%)
1. address 0 til 7
2. Wire.onReceive(receiveEvent) keyrir þegar að gögn koma frá master
   og  Wire.onRequest(requestEvent) keyrir þegar að það er spurt um gögn frá master
### 5.8 MPU6050 (3%)
1. MPU6050 er með 6-ása motiontracking kubb sem er 3-ása gyroscope og 3-ása hröðunarmælir og "Digital Motion Processor" eða DMP í litlum 4mm x 4mm pakka, það getur mælt hornréttar hreyfingar eða snúninga við alla þrá ása, stöðuga hreyfingin vegna þingdarafls, og líka dínamíka hreyfingin frá hreyfingu stuði eða titringi
### 5.9 Að stjórna servo motor með MPU6050 (2%) 
https://youtu.be/y24gD7uSk8E 
https://maker.pro/arduino/tutorial/how-to-control-a-servo-with-an-arduino-and-mpu6050



