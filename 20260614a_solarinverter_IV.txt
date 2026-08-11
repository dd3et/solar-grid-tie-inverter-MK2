// Solarwechselrichter de dd3et radio darius solingen
// mit 1111 seriellen Monitor freigeben, mit 1000 deaktivieren
// https://www.etechnophiles.com/how-to-change-the-pwm-frequency-of-arduino-nano/
// TCCR2B = TCCR2B & B11111000 | B00000001; // for PWM frequency of 31372.55 Hz on D3 & D11
#include <EEPROM.h>

const char* SKETCH_VERSION = "Sketch 202606014a"; // hier die aktuelle Version eintragen

// Widerstand
byte widerstandspin = 12;
bool widerstand;
bool widerstandvorher;

// Relais
byte relpin = 9;
byte haltepwmwert = 128; // für 50%
bool anzug;
bool anzugvorher;
bool anzugflankesteigend;
bool anzugflankefallend;
// avmonoflop Abfallverzögerungs Monoflop 
//Abschaltung muss innerhalb von 200ms erfolgen, die Umklapp braucht bis zu 60ms
bool avstartflag;
bool avstartflagvorher;
bool avstartflagflankesteigend;
unsigned long avstart;
unsigned long avact;
unsigned long avvz = 140; // 140ms Abfallverzögerung Relais zum stromlosen Abschalten
bool avmonoflop;
bool enavmonoflop;
// Monoflop  pwm nach Anzug Einschalten
unsigned long relpwmvstart;
unsigned long anzugszeit = 500; // Zeit für Anzug mit vollen 12V ohne pwm
bool enrelpwm;
bool relpwmvmonoflopvorher;
bool relpwmvmonoflop;
bool relpwmvflankefallend;

// Einspeise an
bool einspeisean;
bool einspeiseanvorher;
bool einspeiseflipflop;
bool einspeiseanfallend;
bool einspeiseansteigend;

// Umpolzerhacker
bool def; 
byte zerhackerauspin = 3;
bool zerhackeran;
bool zerhackeranvorher;
bool zerhackeranflanke;
bool zerhackeranflankesteigend;
bool zerhackeranflankefallend;

// Frequenzumschaltung
byte zerhackerfrequenzpin = 8;
bool zerhackerfrequenz; // false macht 40KHz, true 25KHz
bool zerhackerfrequenzvorher;

// Buck
byte pvspgpin = A0;
byte netzoptopin = A1;
int pvU;
int istspannung;
int sollspannung; // Ausgabe der Sollspannung im Monitor
int mppspg; // spannungseingabe für mppwert in den seriellen Moniotor
int mppwert; // Wert = mppspg * 10 
int mppsollwert;   // wird aus der Temperatur berechnet
byte buckspgpin = A2;
int buckU;
byte buckstrompin = A3;
int buckI; // Buckstrom in Deziampere;
int buckIvorher;
int buckIwertvorher;
int buckIlimit;
int buckImaxwert; // für Leistungsbegrenzung 450_140W; 500_160W; 600_190W; 700_225W; 800_255W; 900_295W; 920_300W
int sleistung;  // gespeichertes byte für die Berechnung der maximalen Leistung
int mleistung;  // sleistung + 50 = maximale Leistung
int aleistung;  // aktuelle Leistung
int fleistung;  // mleistung als Funktion der Netzfrequenz
byte tempmessen;
byte gehtemppin = A4;
int gehtemp;
bool ovtemp;
byte zerhackertemppin = A5;
int zerhackertemp;
byte modultemppin = A6;
int modultemp;
int modultempprozent;
byte bucktemppin = A7;
int bucktemp;
int tempwert;
bool tempstrombegrenzen;
bool togglemleistungmppspg;

// eeprom
int getmPwert; // aus eeprom
int getmppwert; // aus eeprom
int eingabewert;
bool eepromwriteflag;

// Nulldurchgang
// Variablen für die Einstellungen
bool nulldurchgangabwarten;
bool nulldurchgang;
bool nulldurchgangvorher;
bool nulldurchgangspuls;
bool ennulldurchgangspuls;
bool nulldurchgangsflipflop;
unsigned long whilemicros;
int flankenkorrektur = 350;       // Steigende Flanke des Scheitelmonoflops genau in den Nulldurchgang legen (Oszilloskop!)
byte nulldurchgangspin = 2; 
unsigned long startzeit;
unsigned long nulldurchgangsabstand;
unsigned long netzfrequenz;
unsigned long steuernetzfrequenz;
bool netzfrequenzgut;

// Scheitelpunkt
bool enscheitelmonoflop;
bool scheitelmonoflop;
bool scheitelmonoflopvorher;
bool scheitelpunkt;
unsigned long act;
long mod;
byte teilerwert = 0;
byte teilerzahl = 8;  // langsames heranfahren an pv- Sollspannung
bool teiler;

// Netzspannung
int netzwert;
bool netz; 
bool netzflankesteigend;
bool netzvorher;
int modulationsgrad;  // in Promille
byte modgradprozent;

// Modulation (Pin 11)
int modulationswert;
int modulationswertvorher;
int lztp = 500;            // Laufzeitkorrektur 445 TP

// ovmonoflop 
bool ocbuck; // Überstrom und zu hohe PV-Spannungs Abschaltung
unsigned long ovstart;
unsigned long ovact;
unsigned long ovvz = 6000; // 6 Sek // Mindestzeit, wartet ab bis buckUwert ENS unterschritten wird
bool ovmonoflop;
bool ovmonovorher;
bool ovmonoflankesteigend;
int ovansprechzahl;
bool ovmonoflankefallend;

// Thyristor
byte scrpin = 7;
bool scrsperrt;
bool scrflag;

// Anzeigepins
byte boardledpin = 13;
bool test;
bool testvorher;
byte blaupin = 4;
bool blau;
bool blauvorher;
byte gruenpin = 5;
bool gruen;
bool gruenvorher;
byte rotpin = 6;
bool rot;
bool rotvorher;

// Multivibrator / Taktgeber für serielle Ausgabe
unsigned long mvstart;               
unsigned long mvist;
unsigned long mvinterval = 1000;  // Alle 1 Sek eine serielle Ausgabe
bool mv;
bool mvvorher;
bool mvpuls;
bool seriellausgeben;
byte sawert;

bool seriellausgebenflipflop;
bool seriellausgebenflipflopvorher;
bool seriellausgebenpuls;
bool seriellfreigabe;

// Abgleich
bool abgleich;
byte abgleichjumperpin = 10;
bool abgleichjumper;
unsigned long jumperstart;
unsigned long jumperist;
unsigned long jumperverz = 1000; // Einverz zur Entprellung


void setup() {
  //EEPROM.put(6, 0126); // Beim ersten hochladen aktivieren um die ID zu speichern
  Serial.begin(9600);
  Serial.println(); // neue Zeile
  Serial.println(SKETCH_VERSION);
  int storedID;
  EEPROM.get(6, storedID);
  if (storedID != 0126) {
    while (true) { // Endlosschleife, um den Sketch anzuhalten
     Serial.println("Falsche Sketch-Kennung. Beende Sketch.");
     delay(1000);
    } 
  }
  TCCR2B = TCCR2B & B11111000 | B00000001; // 31KHz  // auf D3 und D11
  //31KHz PWM an Pin11 einschalten und auf HIGH stellen
  analogWrite(11, 0);   // Buck ausschalten, positivmodulation
  pinMode(relpin,OUTPUT);
  pinMode(nulldurchgangspin,INPUT);
  pinMode(boardledpin,OUTPUT);
  pinMode(rotpin,OUTPUT);
  pinMode(gruenpin,OUTPUT);
  pinMode(blaupin,OUTPUT);
  buckU = ((analogRead(buckspgpin)) * 100UL) /222; // Buckspannung in Dezivolt
  while (buckU > 30) { // wartet bis buckUwert < 3V
   digitalWrite(rotpin,HIGH);
   digitalWrite(blaupin,LOW);
   digitalWrite(gruenpin,LOW);
   digitalWrite(boardledpin,LOW);
   Serial.println("warte bis buckUwert auf < 3V ist");
   delay(1000);
   buckU = ((analogRead(buckspgpin)) * 100UL) /222; // <-- Wert neu einlesen!
  } 
// Test ob Relais klebt. Wenn es in abgefallenem Zustand einen Nulldurchgang gibt, klebt es.
  unsigned long startreltest =millis();
  nulldurchgangvorher = digitalRead(nulldurchgangspin);
  while ((millis() - startreltest) < 1000) { // Prüft eine Sekunde lang, ob ein Nulldurchgang kommt.
    nulldurchgang = digitalRead(nulldurchgangspin);
    if (nulldurchgang != nulldurchgangvorher) {
      def = true; // Sobald ein Nulldurchgang kommt, ist defekt = true und bleibt true. 
      }
  }  
  while (def) { // Bleibt in der Schleife hängen bis zum Reset.
    Serial.println("Relais klebt. Beende Sketch.");
    delay(1000);
    }   
  blau = true;
  digitalWrite(blaupin,blau);
  blauvorher = blau;
  gruen = false;
  digitalWrite(gruenpin,gruen);
  gruenvorher = gruen;
  rot = false;
  digitalWrite(rotpin,rot);
  rotvorher = rot;
  test = false;
  digitalWrite(boardledpin,test); 
  testvorher = test;
  pinMode(scrpin,INPUT_PULLUP);
  
// eeprom
  sleistung = EEPROM.read(0);
  mleistung = sleistung + 50; // weil ein byte bis 255 geht, werden 50 dazu addiert um 300Watt darzustellen
  if ((mleistung < 50) || (mleistung > 300)) { // prüfen ob der gelesene Wert außerhalb des zulässigen liegt.
  mleistung = 266; // wenn true, default Wert einsetzen 800W / 3 = 266
  }
  mppspg = EEPROM.read(2);
  if ((mppspg < 30) || (mppspg > 40)) { // prüfen ob der gelesene Wert außerhalb des zulässigen liegt.
  mppspg = 33; // wenn true, default Wert einsetzen mpp-Wert aus dem Solarmodul-Datenblatt.
  }
  mppwert = mppspg * 10;
  //leistungsbegrenzung();
  seriellfreigabe = false;

// zerhacker Frequenz
  pinMode(zerhackerfrequenzpin,OUTPUT);
  zerhackerfrequenz = false;        // Frequenz hoch, 40KHz
  zerhackerfrequenzvorher = zerhackerfrequenz;
  digitalWrite(zerhackerfrequenzpin, zerhackerfrequenz); 

// abgleich 0-Wert und Scheitelwert
  pinMode(abgleichjumperpin,INPUT_PULLUP);
  abgleich = analogRead(pvspgpin) < 30; // <3V
  /* 24V werden dafür an PV3 angelegt. Im Normalbetrieb kommt er nicht in Abgleich, weil
  der arduino bis 18V im Reset bleibt. Dann ist abgleich false. Im Abgleichmodus selbst,
  kann an den PV Eingang anschliessend <14V für Prüfzweckezwecke angelegt werden. */

// Widerstand abklemmen
  pinMode(widerstandspin,OUTPUT);
  widerstand = false;
  widerstandvorher = widerstand;
  digitalWrite(widerstandspin,widerstand);
// Zerhacker ausschalten
  pinMode(zerhackerauspin,OUTPUT);
  digitalWrite(zerhackerauspin,HIGH); 
  modulationsgrad = 0;
  sawert = 0;
  act = 4651; // 4650ms = 1/4 Periodendauer - 1/2 Amscheitelpunktlesendauer (700us) Verhindert das Auslösen des Scheitelpunkts vor dem ersten Nulldurchgang
  netzfrequenzgut = true;
  nulldurchgangvorher = true; // vermeidet Glitch-nulldurchgangspuls nach setup
  anzugvorher = true;
  // ovmonoflop startet true zur Kontrolle
}

void maptemp() {  // NTC22K 3740 mit 22K Vorwiderstand -40 Grad bis +90 Grad Celsius
  // tempwert ist der analogRead-Wert (0-1023)
  switch (tempwert) {
    case 0 ... 97:
      tempwert = 91; // Sicherheitslimit oben
      break;
    case 98 ... 215:
      tempwert = map(tempwert, 98, 216, 90, 60);
      break;
    case 216 ... 361:
      tempwert = map(tempwert, 216, 362, 60, 40);
      break;
    case 362 ... 776:
      tempwert = map(tempwert, 362, 777, 40, 0);
      break;
    case 777 ... 895:
      tempwert = map(tempwert, 777, 896, 0, -15);
      break;
    case 986 ... 990:
      tempwert = map(tempwert, 896, 991, -15, -40);
      break;
          case 991 ... 1023:
      tempwert = -41; // Unteres Limit, Sensor unterbrachen
      break;
  }
}

void amscheitelpunktlesen() { 
  tempmessen ++; 
  if(tempmessen > 3) 
   {
    tempmessen = 0;
   }
   switch(tempmessen) 
        {
          case 0:
           tempwert = analogRead(zerhackertemppin);
           maptemp();
           zerhackertemp = tempwert; 
              break;
          case 1:
           tempwert = analogRead(bucktemppin);
           maptemp();
           bucktemp = tempwert; 
              break; 
          case 2:
           tempwert = analogRead(modultemppin);
           maptemp();
           modultemp = tempwert;
              break;
          case 3:
           tempwert = analogRead(gehtemppin);
           maptemp();
           gehtemp = tempwert;
              break;       
        } 

  buckU = ((analogRead(buckspgpin)) * 100UL) / 222; // Buckspannung in Dezivolt
  buckI = ((analogRead(buckstrompin)) * 100UL) / 319; // Buckstrom in Deziampere
  if ((buckU < 130) && (buckI > 10)) { // (buckUwert < 13V) (buckI > 1Ampere)
     def = true;
    }   

// Modulspannung von der Modultemperatur abhängig machen
  if (modultemp >= -40) {  // ist so wenn der NTC vom Solarmodul mit dem Wechselrichter verbunden ist ...
    modultempprozent = map(modultemp, 80, -30, 85, 115); // vom Datenblatt des Solarmoduls abgelesen
    }
  else { // ... sonnt ist der NTC unterbrochen oder der Stecker ist ab, weil er hoffentlich nie so kalt wird.
    modultempprozent = 100;  // default 25GradC entsprechen 100%
  }  
  mppsollwert = ((long)mppwert * modultempprozent) / 100;

// 3Volt Mindestdrop Buck 
  int mppmindestwert = buckU + 30; // buckUwert + 3Volt 
  mppsollwert = constrain(mppsollwert, mppmindestwert, 460);
  int mppunterwert = mppsollwert - 5;  // 0,5V nach unten
  int mppoberwert = mppsollwert + 5;   // und nach oben

  ovtemp =  (zerhackertemp > 90) || (bucktemp > 90);  

// Strombegrenzung bei Übertemperatur
  int groesseretempa = max(zerhackertemp, bucktemp); 
  int gehtempwertkorrigiert = gehtemp + 20; // am Gehäuse soll die Begrenzung 20Kelvin früher einsetzen
  int groesseretempb = max(gehtempwertkorrigiert, groesseretempa);
  if(tempstrombegrenzen) { // wird vom Taktgeber aktiviert
   buckIlimit = map(groesseretempb, 85, 75, 160, 320); // ab 75Grad,  475==50% Strom
   tempstrombegrenzen = false;
  }
// maximal mögliche Leistung über die Netzfrequenz steuern
  steuernetzfrequenz = constrain(netzfrequenz, 502, 515);
  fleistung = map(steuernetzfrequenz, 502, 515, mleistung, 0); // frequenzabhängige Leistung

// berechnung des Stromes für die maximale Leistung
  unsigned long buckImaxwert_long = ((232UL*fleistung)/(buckU + 1)); 
  buckImaxwert = constrain(buckImaxwert_long, 0, 291); // begrenzen auf dem maximal zulässigen Strom
  buckIlimit = constrain(buckIlimit, 0, buckImaxwert); // begrenzen auf den für die Temperatur zulässigen Strom
  // buckIlimit = 320;   // Leistungsbegrenzung aus für Abgleichzwecke
  int buckItoleranz = buckIlimit / 10; // 10% Toleranz
  netzwert = analogRead(netzoptopin);
  netz = netzwert > 418;  // Teiler 68K/47K vor A1 soll bei etwa 180Veff abschalten.
// PV-Modul Spannung  22,24/V
  pvU = ((analogRead(pvspgpin)) *100UL) /222; // PVspannung in Dezivolt
  scrsperrt = digitalRead(scrpin);

// triggern des ovmonoflops   
  if((buckU > 265) || !netz || (!scrsperrt && !ovmonoflop))  // bei 26,5V
   {
    ovstart = millis();
   } 
   ocbuck = (buckI >= 320); // Überstrom Abschaltung

// Frequenzumschaltung zerhacker converter  mit Hysterese
  if(buckI > 70) 
    {
      zerhackerfrequenz = true;   // 25KHz
    }
  if(buckI < 40) 
    {
      zerhackerfrequenz = false;    // 40KHz
    } 

// Netzfrequenz prüfen mit Hysterese
   if((netzfrequenz > 515) || (netzfrequenz < 480)) { // modulation abschalten
     netzfrequenzgut = false;
   }
   else { 
    if((netzfrequenz <= 502) && (netzfrequenz >= 495)) {  // modulation wieder starten
     netzfrequenzgut = true;
    }
   }

// Moduloteiler für Takt um langsam den modulationsgrad zu ändern
  teilerwert ++; 
  if(teilerwert >= teilerzahl) // teilerzahl stellt die schnelligkeit der Runterregelung
   {                           // teilerzahl hoch --> Takt langsam
    teilerwert = 0;
    teiler = true;
   }
  else
   {
    teiler = false; 
   }

// automatische MPP Einstellung
  if(!def && !ovmonoflop && netz && netzfrequenzgut)
   {
     if(((pvU < (mppsollwert - 5)) || (buckI > (buckIlimit + buckItoleranz))) && (modulationsgrad >= 1)) // diese Bedingung mit Priorität abfragen
      {
        rot = false;
        gruen = true; // Einspeisung
        blau = true;  // pvspg wird erhöht
        if(teiler)  // mit jedem Takt den Modulationsgrad um eins verringern
         {
          modulationsgrad --;
         }
          if((pvU < (mppsollwert - 15)) ||(buckI > (buckIlimit + (2*buckItoleranz)))) // 1,5V drunter
            {
             teilerzahl = 0; // 0 ist so schnell wie möglich mit dem Modulationsgrad runter
            } 
          else
            {
              teilerzahl = 5; // normal schnell
            }  
      }
      else if((pvU > (mppsollwert + 5)) && (buckI < (buckIlimit - buckItoleranz))) // 0,5V drüber
      { 
        rot = true;   // pvspg wird verringert 
        gruen = true; // Einspeisung
        blau = false;
        if(teiler)  // mit jedem Takt den Modulationsgrad um eins erhöhen
         {
          modulationsgrad ++;
         }
          if((pvU > (mppsollwert + 15)) || (buckI < (buckIlimit - (2*buckItoleranz)))) // 1,5 Volt drüber
            {
             teilerzahl = 5; // normal schnell
            } 
          else
            {
             teilerzahl = 21; // sehr langsam
            } 
      }    
     else if(pvU < (mppsollwert - 5))
      {
        rot = true;
        gruen = false; // keine Einspeisung, modulationsgrad null
        blau = true; // trotz modulationsgrad null ist die Spannung vom Solarmodul zu klein
      }      
     else  // optimaler MPP für Einspeisung erreicht
      {
        rot = false;
        gruen = true; // Einspeisung
        blau = false; 
        teilerzahl = 0;   
      }   
   }
  else
   {
    modulationsgrad = 0;
    rot = false;
    gruen = false;
    blau = false; 
    teilerzahl = 3;
   }
  modulationsgrad = constrain(modulationsgrad, 0, 1000); // Angabe in Promille
}

void serielleAusgabe() {  // Achtung! keine zusätzlichen Werte in den Monitor Eintragen!
  sawert ++; 
  if(sawert > 14) 
   {
    sawert = 0;
   }
   if(netz)
    {     
      switch(sawert) 
        {
          case 1: // Eingabewert ohne String-Speicherleck   tnx KI
          static char inputBuffer[6]; // Feste Box für max. 5 Zeichen (z.B. "1111\0")
          static byte bufferIndex = 0;
             
          if (Serial.available() > 0) {
           char incomingChar = Serial.read(); 
            if (incomingChar != '\n' && incomingChar != '\r') { // Zeichen in die Box legen, wenn noch Platz ist
             if (bufferIndex < 5) {
              inputBuffer[bufferIndex] = incomingChar;
              bufferIndex++;
             }
            sawert = 0; 
            mvinterval = 100; 
            } 
            else {
             inputBuffer[bufferIndex] = '\0'; // Textende-Zeichen setzen
             eingabewert = atoi(inputBuffer); // Text in Ganzzahl umwandeln
             bufferIndex = 0; // Box für die nächste Eingabe leeren
                  
             mvinterval = 1000; 
             switch (eingabewert) {
              case 50 ... 300:
              if (seriellfreigabe) {
               eepromwriteflag = true;
               mleistung = int(eingabewert); 
              }
              break;
              case 30 ... 40: 
              if (seriellfreigabe) {
               eepromwriteflag = true;
               mppwert = eingabewert * 10; 
               mppspg = int(eingabewert);
              }
              break;     
              case 1111: 
              seriellfreigabe = true;
              break;
              case 1000: 
              seriellfreigabe = false;
              break;            
             } // end switch eingabewert
            } // end else
          } // end if Serial.available        
              break;
           case 2:  
            if(eepromwriteflag && seriellfreigabe) {
             switch (eingabewert) // unterscheidet die Eingaben zwischen Spannung und Leistung
                     {
                     case 50 ... 300:
                         sleistung = mleistung - 50; // -50 weil ein byte bis maximal 255 geht.
                         EEPROM.write(0, sleistung);
                           break;
                      case 30 ... 40: // mpp Eingabewert von 30V bis 40V
                          EEPROM.write(2, mppspg); 
                           break; 
                     }
             eepromwriteflag = false; // EEPROM.write deaktiviert
             sawert = 0;             
            } 
            else {
             Serial.print("IV ");
            }
              break;     
          case 3:  
            togglemleistungmppspg = !togglemleistungmppspg;
            if(togglemleistungmppspg) {
              Serial.print(mleistung); // Eingegebene maximale Leistung
              Serial.print("m ");
            }
            else {
              Serial.print(mppspg);
              Serial.print("Vm ");
            }
              break;
          case 4:
            Serial.print(gehtemp);  
            Serial.print("G ");
              break;
          case 5:
            Serial.print(zerhackertemp);  
            if(zerhackerfrequenz == true)
              {
                Serial.print("d ");   // 25KHz kleiner Buchstabe, kleine Frequenz
              }
            else 
              {
                Serial.print("D ");   // 40KHz 
              } 
              break;
           case 6:
            Serial.print(bucktemp);  
            Serial.print("B ");
              break;   
          case 7:
            if (modultemp >= -40) {
              Serial.print(modultemp);  //pvmodultemp
              Serial.print("P ");
            }
            else {
               Serial.print("--P "); // NTV nicht verbunden
            } 
              break;
          case 8:
            Serial.print(netzfrequenz);  //netzfrequenz
            Serial.print("Hz ");
              break;    
          case 9:
            Serial.print(buckI);
            Serial.print("I ");
              break;
          case 10:
            sollspannung = ((mppsollwert + 5) / 10); // kaufmännisch gerundet und von Dezivolt in Volt
            Serial.print(sollspannung);
            if (!def) {
             Serial.print("Vs ");
            }
            else {
            Serial.print("def ");
            }
              break; 
          case 11:
            istspannung = (pvU + 5) / 10; // kaufmännisch Runden und in Volt ausgeben
            Serial.print(istspannung);
            Serial.print("Vp ");
              break;
          case 12:
            modgradprozent = modulationsgrad / 10;
            Serial.print(modgradprozent);
            Serial.print("% ");
              break;             
          case 13:
            aleistung = ((long)buckU * buckI) / 210; // Richtwert 200, Calibrierwert 210
            Serial.print(aleistung);
            Serial.print("W ");
              break; 
           case 14:
            Serial.print("ov");
            Serial.println(ovansprechzahl);
            sawert = 0;  // damit startet er bei case 1
              break;                     
        } 
      seriellausgeben = false;
      if(!seriellfreigabe) 
       {
        sawert = 0; // liest nur case 1 serial.available
       } 
    }  
   else
    { 
      switch(sawert) 
        {
          case 5: 
            if (Serial.available() > 0) 
             {
              eingabewert = Serial.parseInt();
               switch (eingabewert) // unterscheidet die Eingaben zwischen Spannung und Leistung
                     {
                      case 50 ... 300:
                         mleistung = int(eingabewert);
                           break;
                      case 30 ... 40: // mpp Eingabewert von 30V bis 40
                         mppwert = eingabewert * 10; 
                         mppspg = int(eingabewert);
                           break; 
                      case 1111:
                         seriellfreigabe = true;
                           break;
                      case 1000:
                         seriellfreigabe = false;
                           break;       
                     }  
             } 
              break;
          case 6:  
            Serial.print("IV ");
              break;  
          case 7:  
            togglemleistungmppspg = !togglemleistungmppspg;
            if(togglemleistungmppspg) {
              Serial.print(mleistung);
              Serial.print("m ");
            }
            else {
              Serial.print(mppspg);
              Serial.print("Vm ");
            }
              break;
          case 8:  // ohne Netz wird amscheitelpunktlesen() nicht aufgerufen
            tempwert = analogRead(modultemppin);
            maptemp();
            modultemp = tempwert;
              break;
          case 9:
            if (modultemp >= -40) {
              Serial.print(modultemp);  //pvmodultemp
              Serial.print("P ");
            }
            else {
              Serial.print("--P "); // NTV nicht verbunden
            } 
              break;
          case 10:
            if (modultemp >= -40) {  // ist so wenn der NTC vom Solarmodul mit dem Wechselrichter verbunden ist ...
             modultempprozent = map(modultemp, 80, -30, 85, 115); // vom Datenblatt des Solarmoduls abgelesen
            }
            else { // ... sonnt ist der NTC unterbrochen oder der Stecker ist ab, weil er hoffentlich nie so kalt wird.
             modultempprozent = 100;  // default 25GradC entsprechen 100%
            }  
            mppsollwert = int(((long)mppwert * modultempprozent) / 100);
            mppsollwert = constrain(mppsollwert, 240, 460);  // 24V ... 46V
            sollspannung = ((mppsollwert + 5) / 10); // kaufmännisch gerundet und von Dezivolt in Volt
            Serial.print(sollspannung);
            if (!def) {
             Serial.print("Vs ");
            }
            else {
            Serial.print(" defekt ");
            }
              break; 
          case 11:
            istspannung = (pvU + 5) / 10; // kaufmännisch Runden und in Volt ausgeben
            Serial.print(istspannung);
            Serial.print("Vp ");
              break;
          case 12:
            if(istspannung > 22) { 
                Serial.println("kein Netz");
              }
            else if(abgleich && !digitalRead(nulldurchgangspin)) {
                Serial.println("USB");
              }  
            else if (abgleich) {
                Serial.println("Abgleich");
              }
            sawert = 4;  // damit startet er bei case 5
              break;
        }     
      seriellausgeben = false;
      if(!seriellfreigabe) 
       {
        sawert = 4; // liest nur case 5 serial.available
       }
    }
}

void modulation() {
  mod = act + lztp;
  mod = constrain(mod, 0, 10000);
  if(mod > 5000) {       // spiegelt die Kurve
    mod = 10000 - mod;
  }  
  switch (mod)
  {
    case 0 ... 1100:     // Lücke um den Nulldurchgang
      modulationswert = 0;
        break;
    case 1101 ... 1500:  // Anstieg zu bzw. Abfall von der Halbwelle
      modulationswert = map(mod, 1100, 1500, 0, 128);
        break; 
    case 1501 ... 2100:  // Sinus
      modulationswert = map(mod, 1500, 2100, 128, 173);
        break;
    case 2101 ... 2600:  // Sinus
      modulationswert = map(mod, 2100, 2600, 173, 205);
        break;
    case 2601 ... 3100:  // Sinus
      modulationswert = map(mod, 2600, 3100, 205, 233);
        break; 
    case 3101 ... 3600:  // Sinus
      modulationswert = map(mod, 3100, 3600, 233, 255);
        break;             
    case 3601 ... 5000:  // Scheitelplateau
      modulationswert = 255;
        break;
  } 
}

void modulationaus() {
    modulationsgrad = 0;
    rot = true;
    gruen = false;
    blau = false;
    zerhackerfrequenz = false;
    tempwert = analogRead(modultemppin);
    maptemp();
    modultemp = tempwert;

// Übertemperatur kontrollieren
    tempwert = analogRead(zerhackertemppin);
    maptemp();
    zerhackertemp = tempwert;
    tempwert = analogRead(bucktemppin);
    maptemp();
    bucktemp = tempwert;       
    ovtemp =  (zerhackertemp > 90) || (bucktemp > 93);  

// Begrenzung der Leerlaufspannung mit Bremschopper    
    pvU = ((analogRead(pvspgpin)) *100UL) /222; // PVspannung in Dezivolt
     if(pvU > 450)  // 45V  Leerlaufoberwert = Leerlaufoberspannung * 22,2
      {
        widerstand = true;  // Widerstand anklemmen
      }
     if(pvU < 430)  // 43V  Leerlaufunterwert = Leerlaufunterspannung * 22,2
      {
        widerstand = false;   // Widerstand abklemmen
      }
// ENS      
    buckU = ((analogRead(buckspgpin)) * 100UL) /222; // Buckspannung in Dezivolt
     if(buckU > 30)  // 3V 
      {
        ovstart = millis(); // ovmonoflop wird gesetzt bis buckUwert < 3V   
      } 
}

void thyristor() {
// Thyristor löschen, muss vor dem, Thyristor setzt ovmonoflop, Code kommen.
   ovmonoflankesteigend = ovmonoflop && !ovmonovorher;
   ovmonoflankefallend = !ovmonoflop && ovmonovorher;
   ovmonovorher = ovmonoflop;
   if (ovmonoflankesteigend) { 
      pinMode(scrpin,OUTPUT);       // Für den Löschvorgang wind der Pin als Ausgang definiert
      digitalWrite(scrpin,LOW);     // und auf 0V gesetzt
      ovansprechzahl ++;
   }
   if (ovmonoflankefallend) {
      pinMode(scrpin,INPUT); // Danach wieder als Eingang definiert. Benimmt sich wie Open Collector.
      scrflag = false;
   }

// Thyristor setzt ovmonoflop, dieser Code muss nach dem Thyristor löschen Code kommen.
   scrsperrt = digitalRead(scrpin); 
   if(!scrsperrt && !ovmonoflop) { // Retriggert das ovmonoflop solange der scr leitet, gibt aber einen Glitch! 
     ovstart = millis();
     scrflag = true;
   }
}

void relais(){
// Abfallverzögerung für Relais   
   avstartflag = !scrsperrt || ovmonoflop; // vermeidet glitch bei dauerhaft leitendem Thyristor
   avstartflagflankesteigend = avstartflag && !avstartflagvorher;
   avstartflagvorher = avstartflag;
   if (avstartflagflankesteigend) {
      avstart = millis();
      enavmonoflop = true;
     }
   avact = millis() - avstart;  
   avmonoflop = (avact <= avvz) && enavmonoflop;
   anzug = !def && (avmonoflop || (!ovmonoflop && scrsperrt));

// Relais PWM-Steuerung 
  anzugflankesteigend = anzug && !anzugvorher;
  anzugflankefallend = !anzug && anzugvorher;
  anzugvorher = anzug;
  netzflankesteigend = !netzvorher && netz && anzug;
  netzvorher = netz;  
  // 1. Einschaltphase: Relais zieht mit vollem Strom (HIGH) an
  if (anzugflankesteigend) {  
    digitalWrite(relpin, HIGH);  
    relpwmvstart = millis();  // Startzeit für die Anzugsverzögerung merken
    enrelpwm = true;          // PWM-Modus für die Haltephase scharfschalten
  }

  // 2. Haltephase: Nach Ablauf der Anzugszeit auf PWM-Wert herabsetzen
  if (enrelpwm && (millis() - relpwmvstart >= anzugszeit)) {
    analogWrite(relpin, haltepwmwert); 
    enrelpwm = false;         // Nur einmalig ausführen, nicht dauernd analogWrite aufrufen
  } 

  // 3. Ausschalten: Relais komplett abschalten
  if (anzugflankefallend) {
    digitalWrite(relpin, LOW);
    enrelpwm = false;         // Sicherheits-Reset
  }     
}

void abgleichmodus() {
    abgleichjumper = !digitalRead(abgleichjumperpin);
// Testbetrieb mit Jumper, dieser soll im Normalbetrieb entfernt werden.    
    if(abgleichjumper)  // Einschaltverzögerung zur Entprellung
     {
      jumperist = millis();
      if(jumperist - jumperstart > jumperverz)
      { 
      zerhackerfrequenz = true;  // 25KHz
      if(netz)
       {
        modulation();
        modulationswert = int(modulationswert / 2); // Hälfte weil keine Stromgegenkopplung beim Test vorhanden
        if(modulationswert != modulationswertvorher)
         {
          analogWrite(11, modulationswert);
          modulationswertvorher = modulationswert;
         }
       }
// Testbetrieb mit Jumper, 50%    
      else 
       {
        analogWrite(11, 64); 
       }      
      }
     }
// Testbetrieb ohne Jumper
    else                        
     {
      jumperstart =millis();
      analogWrite(11, 0); //  Lowsidegate an, Highsidegate aus
      zerhackerfrequenz = false;   // 40KHz
     }
}

void loop() {
  nulldurchgangabwarten = true; // damit er in der loop durch die while-Schleife läuft
  while ((nulldurchgangsflipflop && netz) || nulldurchgangabwarten) {  // pollt in der Schleife den Nulldurchgang
   whilemicros = micros();
   nulldurchgang = (PIND & (1 << PIND2)) != 0; // schnelle Version für:  nulldurchgang = digitalRead(nulldurchgangspin);
   nulldurchgangspuls = nulldurchgang && !nulldurchgangvorher && ennulldurchgangspuls; // puls auf steigender Flanke
   nulldurchgangvorher = nulldurchgang;
   nulldurchgangsabstand = whilemicros - startzeit;
   if(nulldurchgangspuls) {  // Netzfrequenz Ermittlung
    netzfrequenz = 499500 / (nulldurchgangsabstand / 10); // Kalibrierung der Frequenzmessung 495500
    startzeit = whilemicros;
    enscheitelmonoflop = true;
   }
   if (nulldurchgangsabstand > flankenkorrektur) {
    act = nulldurchgangsabstand - flankenkorrektur;
   } 
   else {
    act = 0; 
   }
  
  // Scheitelpunkt
   scheitelmonoflop = ((act > 0) && (act <= 4650) && enscheitelmonoflop); // 4650ms = 1/4 Periodendauer - 1/2 Amscheitelpunktlesendauer (700us)
   ennulldurchgangspuls = (nulldurchgangsabstand >= 9500); 
   nulldurchgangsflipflop = ennulldurchgangspuls && (nulldurchgangsabstand <= 10500);  // Zeitfenster für Nulldurchgang
  
   test = scheitelmonoflop && seriellfreigabe;  // Die Boardled wird im Monitor durch 1111 aktiviert und 1000 deaktiviert
   //test = nulldurchgangsflipflop && netz; 
   if(test != testvorher) {
    digitalWrite(boardledpin, test);
    testvorher = test;
   }
    nulldurchgangabwarten = false;  
  } //while Ende
     
// Scheitelpunkt bei fallender Flanke des Scheitel-Monoflops
  scheitelpunkt = !scheitelmonoflop && scheitelmonoflopvorher; // fallende Flanke
  scheitelmonoflopvorher = scheitelmonoflop;    

  if(scheitelpunkt) {
   enscheitelmonoflop = false; 
   amscheitelpunktlesen();
  }

// ovmonoflop retriggerbar
  ovact = millis() - ovstart; 
  ovmonoflop = (ovact <= ovvz); // braucht kein enable weil es nicht überlaufen kann (jede Nacht ein Reset durch Sonnenuntergang)

// einspeiseflipflop  
  einspeiseflipflop = (act >= 1000) && (act <= 9000);
 
// Modulation aus
  if((!netz || ovmonoflop || ocbuck || ovtemp) && !abgleich) {
   modulationaus();
  } 

  thyristor(); 

// Zerhacker an  
  einspeisean = (!def && einspeiseflipflop && netz && scrsperrt && !ovmonoflop && !ocbuck && !ovtemp) || (abgleich);
  einspeiseansteigend = einspeisean && !einspeiseanvorher;
  einspeiseanfallend = !einspeisean && einspeiseanvorher;
  einspeiseanvorher = einspeisean;
  if (einspeiseansteigend) {
      digitalWrite(zerhackerauspin,LOW);
     }
  if (einspeiseanfallend) {
      digitalWrite(zerhackerauspin,HIGH);
     }  

  relais();
   
  abgleich = pvU < 140;    //14V
  if(!abgleich && netz && !ovmonoflop && !ocbuck) {
   modulation();
   modulationswert = ((unsigned long)modulationsgrad * modulationswert) / 1000; // Modulationsgrad in Promille, keine Modulation bei 0V
   // modulationswert = int(modulationswert / (1001 / (modulationsgrad + 1)));
   if(modulationswert != modulationswertvorher) {
    analogWrite(11, modulationswert);
    modulationswertvorher = modulationswert;
   } 
  }

// Abgleich Modulationsbereich Buck (ohne Spannung am Solarmoduleingang!)
// Und Test der Frequenzumschaltung des zerhacker-converters
// mit Labornetzteil 24V an den Abgleichpunkt legen. 
  else if(abgleich && !ovmonoflop && !ocbuck) {
   abgleichmodus();
  }  // End else if(abgleich && !ovmonoflop && !ocbuck)
  else {
   analogWrite(11, 0);       
   }
  if(zerhackerfrequenz != zerhackerfrequenzvorher) {   
   digitalWrite(zerhackerfrequenzpin, zerhackerfrequenz); // true entspricht 25KHz
   zerhackerfrequenzvorher = zerhackerfrequenz; 
  } 
  if (scrflag) {  // Wenn der Thyristor anspricht, leuchten alle LEDs.
  blau = true;
  rot = true;
  gruen = true;
  }  
  if(blauvorher != blau) 
    {
      digitalWrite(blaupin,blau);
      blauvorher = blau;
    }
  if(rotvorher != rot)  
    {
      digitalWrite(rotpin,rot);
      rotvorher = rot;
    }
  if(gruenvorher != gruen)
    {  
  digitalWrite(gruenpin,gruen);
  gruenvorher = gruen;
    }  
  if(widerstandvorher != widerstand)
    {  
  digitalWrite(widerstandspin,widerstand); 
  widerstandvorher = widerstand;
    }

   // Multivibrator Taktgeber
  mvist = millis();                                    // Multivibrator für serielle Ein- und Ausgabe
  if(mvist - mvstart >= mvinterval)
     {
       mvstart = mvist;
       mv = !mv;
     }                                                 // Multivibrator Ende 
  mvpuls = (mv != mvvorher);                           // Multivibratorflanken
  mvvorher = mv;
    if(mvpuls == true)
     {
      seriellausgeben = true;
      tempstrombegrenzen = true;
     }
  seriellausgebenflipflop =  (act >= 0) && (act <= 100); // serielle Ausgabe kurz nach Nulldurchgang
  seriellausgebenpuls = !seriellausgebenflipflop && seriellausgebenflipflopvorher;
  seriellausgebenflipflopvorher = seriellausgebenflipflop;  
    if(((seriellausgebenpuls && seriellausgeben) || (!netz && seriellausgeben)) && ((pvU > 22) || abgleich))
     {
       serielleAusgabe(); // dauert etwa 200µs pro Block
     }   
}
 
 // 1111 für serielle Freigabe, 1000 serielle Freigabe ausschalten

 // rot == kein Netz oder Sicherheitsabschaltung
 // grün + rot + blau == Thyristor hat ovmonoflop getriggert
 // grün == Einspeisung im MPP
 // grün + rot == Einspeisung, Regelung zum MPP von oben
 // grün + blau == Einspeisung, Regelung zum MPP von unten
 // blau == 12V da, arduino im Reset Solarspannung zu klein
 // blau + rot == Netz da, arduino arbeitet, Solarspannung zu klein

 // modultempprozent ist die relative Abweichung der optimalen Modulspannung in Abhängigkeit zur Modultemperatur
 // für 80C == 85%; für -30C == 115% laut Datenblatt des Solar-Moduls 
 // modultempprozent = map(modultemp, 80, -30, 85, 115);  Beide Werte müssen symmetrisch zu 20Grad und 100% sein.

 // Testbetrieb der Ansteuerung des Buck
 // Für den Test werden 24V aus einem Labornetzteil mit 300mA bis 1A Strombegrenzung an PV3 gelegt.
 // Ohne Jumper ist die modulation 0.
 // Mit Jumper ist sie 50%.
 // Mit Jumper und Netz wird voll durchmoduliert.

 // Übertrager Zerhacker ETD44 3C94 6Wdg:85Wdg 

 // Belegung 6-poliger Anschluß:
 // Pin1 = GND
 // Pin2 = PV3
 // Pin5 = NTC_GND
 // Pin6 = NTC_Spg.

 // Blaue Minus Leitung 70cm lang.
 // PV-Anschlüsse 15cm lang.
 // Abstand Unterkante zu den Leiterplatten 10mm.
 
 // "Solarwechselrichter de dd3et"
// to do

 

