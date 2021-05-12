# Verkefni 6 Sjálfkeyrandi bíll
***

í þessu verkefni gerði ég sjálfkeyrandi bíl með stefniljósum og hljóði

## Myndbönd
 1. Bíllin nær að lita í kringum sig með mini servo mótor og ákveða hvor leið er betri með ultrasonic sensor
>    [-- youtube link](https://youtu.be/ZGVI8uqPJlw)
2. Bíllin er með stefniljós og það kviknar á þeim með hægri eða vinstri beygju
>    [-- youtube link](https://youtu.be/BS-iiCUKDcA)
3. Bíllin er núna með buzzer tengdan og það fer 1khz í hann þegar að það kemur hindrun og bíllin þarf að stoppa
>    [-- youtube link](https://youtu.be/qCgc4mFzSK0)
## Kóði
* 1.1 [ - Ultrasonic + Servo test](https://github.com/solvigb/v21/blob/main/BillPrufa1.ino)
* 1.2 [ - Stutt skriðdreka prufa](https://github.com/solvigb/v21/blob/main/BillSkri_dreki1.ino)
## [ Verkefni 6 - Myndir](https://github.com/solvigb/v21/wiki/Verkefni-6-Myndir)



### Skriðdreka breygjur

 // Vinstri
  digitalWrite(in1, HIGH);
  digitalWrite(in2, LOW);
  digitalWrite(in3, HIGH);
  digitalWrite(in4, LOW);
  delay(2000);
  
  // Hægri
  digitalWrite(in1, LOW);
  digitalWrite(in2, HIGH);
  digitalWrite(in3, LOW);
  digitalWrite(in4, HIGH);
  delay(2000);
  