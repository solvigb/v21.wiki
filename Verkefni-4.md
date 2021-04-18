# Verkefni 4 - Svarblað

## 4.1 Rafþéttar og tranistorar (1%)
https://youtu.be/_y4uA-wVYzo
1. Hver er munurinn á rafhlöðu og rafþétti?
    - Svar: Rafþéttir sparar og streymir út rafmagn þegar að það þarf og rafhlaða tekur rafmagn og streymir því þegar að það getur
1. Hvað gerir transistor?
   - Svar: Transistor getur stjórnað hvert rafmagn fer
2. Hvað heita lappirnar á transistor?
   - Svar: Collector, base og emitter

---

## 4.2 Servo Motors (2%)
https://youtu.be/U_4PQL2TpAk
1. Afhverju er heppilegt að nota rafþéttir með servo motor?
    - Svar: útaf því að mótórinn tekur mikið rafmagn á stuttum tíma þá getur rafþéttirin mýkt á
2. Hvað snýst servo motor margar gráður þegar hár púls (e. pulse) varir í 1.5 millisekúndur?
    - Svar:90 gráður


## 4.3. DC Motors (1%)
https://youtu.be/5Sr0Eu5ohEM
1. Afhverju þurfum við að nota PWM pinna til að stýra DC mótor?
   - Svar: dc mótorinn notar ekki alltaf jafnt mikið rafmagn og pwn getur stjórnað magninu eftir þörfu
2. Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í _Lesson 13. DC Motors_?
   - Svar:Diodinn er notaður til þess að passa upp á það að straumurinn fer ekki í hring
          Resistorinn er notaður til þess að mótorinn snúist ekki endalaust
          transistorinn í að gefa réttan straum
3. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?
   - Svar: servo mótorinn ákveður hversu langt hann fer eftir lengd eða gráður í staðin fyrir hraða

## 4.4. H-Bridge (1%)
https://youtu.be/F7-Mu1YOUsc
1. Hvað er hægt að gera með L293D?
   - Svar:L393D er microchip driver og hefur betri stjórn fyrir mótóra, hann getur sett mótóra að 5v til 36v og streymi upp að 600 ma 
2. Hver er munurinn á L293 or L293D?
   - Svar: Munurinn á l293 og l293d er "D" í nafninu sem stendur fyrir diode, það er diode innbygður í L293D en ekki l293

## 4.5. DC motor reversing (2%)

1. Hvað gerir kóðinn?
    - Svar: Ef að takkin er niðri þá mun mótorinn snúast til hægtri en ef að takkin er uppi þá fer hann til vinstri
      "setMotor" ákveðir þessar áttir og hraða
1. L293D er með tvo +V pinna (8 and 16), útskýrðu þá.
    - Svar: pinni 8(V1) er input pinni 16(V2) er output