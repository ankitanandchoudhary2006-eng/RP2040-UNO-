## 14th Decemnber  :- 3.25 hours
### Reserching and finilizing components for RP2040 UNO Power Supply
So as the Arduino UNO I wished to designe the same in RP2040 Chip with same features. So I need to add ossilator , flash memory and 3.3V voltage regulator for the Rp2040 chip as these are the most important components but other then that I want to add a 12 V input supply . So I would need to add a 12 V jack and 5V voltage convertor well then it would be converted down to 3.3v with diodes in between the whole connections to prevent back supply. Over to that I went and finilized all the voltage convertor that I would be going to use (and the one which fits our need) then these were my final selection 
for 5V we are using :- NCP1117-5.0_SOT223
<br><img width="400" height="400" alt="AU785X" src="https://github.com/user-attachments/assets/4072c0c9-b090-4465-bc88-3c0999add090" />
<br>
for 3.3V we will be using :- LP2985-3.3
<br><img width="709" height="679" alt="2395896-40" src="https://github.com/user-attachments/assets/bcff9c8d-7595-4c4c-b79e-04d155c2e050" />
<br>then we needed a dual power operating amplifier So for that I considered :- LMV358IDGKR .
<br><img width="600" height="600" alt="ITP_TI_VSSOP-8_DGK_t" src="https://github.com/user-attachments/assets/2038ee38-0cbf-42a0-8563-2f652a342d5b" />
<br> It's main work is to autometically switch between signal buffereing and source.

## 14th December :- 2.5 hours 
### Looking out at UNO Design and all the other components for The RP2040 UNO
So again I got this datasheet about Arduino Uno https://docs.arduino.cc/resources/datasheets/A000066-datasheet.pdf
here I did find all the configurations for the UNO board . I went through the dimentions , components , the Connectors and GPIO , Power circuit then I finilized all the RP2040 Board compoents <br><img width="1067" height="640" alt="image" src="https://github.com/user-attachments/assets/bd8f6665-4ec4-40ff-9285-77414280eb82" />
<br>

## 15th December :- 2.75 hours
###  Making the Schematics for the Board Power
So I started with the 12V Circuit . So first I added the Jack symbol and added a direction diode to it for reverse polatiry protection after that I added a dropdown voltage regulator circuit using  NCP1117-5.0_SOT223 . Which drops the voltage down to a stable 5V . I added all the  neccessery labels and caps of required rating.
<br><img width="1157" height="492" alt="Screenshot 2026-12-26 004935" src="https://github.com/user-attachments/assets/60429e63-9e70-4c36-b87a-c418809fadf0" />
<br>
then I added the USB-C input . First I added the USB-C Symbol and then I added all data,power ,gnd labels and resistors for CC1 and CC2 <br> <img width="505" height="502" alt="image" src="https://github.com/user-attachments/assets/746c6ac7-3f25-4f26-9f12-7f07032225d9" />
<br>
after that I started up with added the circuit for 3.3V . I am using LP2985-3.3 for that purpose and simentensoly I made the circuit for the dual power amplifier to switch between the power soure (USB-C / 12V jack) and this is how it looks <br> <img width="500" height="723" alt="image" src="https://github.com/user-attachments/assets/f91bb586-4f90-4186-9f9e-cff3700f04f2" />
<br>

## 15th December :- 3.0 hours 
### Making the Schematic of all RP2040 components
So I started making the schematic for all of the RP2040 components . So Fisrt I added the Flahs momory ( W25Q16JVUXIQ TR) and made it's circuit and labeled it then I added the srystal ossilator and made it's required circuit as well then I added the Rp2040 Chip and added all the important labels and labeled all of it's connections of pins (GPIO/ADC) few of them may be removed afterwards as per the connector pin configuration . I added decouping capacitors as well and I connected a LED to GPIO 18 and one to Power output of 5V . <br><img width="722" height="602" alt="image" src="https://github.com/user-attachments/assets/64e846b7-afbe-4887-afee-22d863788684" />
<br>

## 16th December :- 1.25 hours
### Added all the Connectors 

So now I added all the connector in same configuration as in Arduino UNO and then I added labels onto it <br><img width="951" height="576" alt="image" src="https://github.com/user-attachments/assets/116ebdc0-eb77-4426-bc8f-0d08ddc7e447" />

<br> then I updated the connector onto the RP2040 as well and this is the Schematics final Look <br> <img width="1007" height="587" alt="Screenshot 2026-12-26 022914" src="https://github.com/user-attachments/assets/5a1cb951-4a75-4e87-b178-e94bfa95d10b" />

<br>

## 16th December :- 4.0 
### Making PCB Layout - 1 

So Fisrt I designed the Boundry of the PCB with exact same dimention as of Arduino UNO <br> <img width="470" height="363" alt="Screenshot 2026-12-26 021846" src="https://github.com/user-attachments/assets/0db02875-f8f3-4fb8-9397-7d0c2443d477" />
<br> then after that I started placing all the Power related components in a organized order starting with the 12V power jack and the USB-C . I placed them silimar to what it is in the Arduino UNO then I started placing the Caps and 5V voltage regualtor . I had to make multiple changes onto the position of the components while doing So with that I also placed the Connectors <br><img width="897" height="476" alt="Screenshot 2026-12-26 023202" src="https://github.com/user-attachments/assets/1eaea84e-0c35-4e34-a31d-c58442187307" />
<br> continouing with that I placed filized the 5V regulator circuit then I placed the 3.3V regualtor circuit <br><img width="1166" height="596" alt="Screenshot 2026-12-26 024307" src="https://github.com/user-attachments/assets/404d5aee-3982-4dfb-acd6-9acdaa1b1982" />
<br>
and then after that I placed the circuit for the dual power orrating amplifier  as well <br><img width="1207" height="642" alt="Screenshot 2026-12-26 024652" src="https://github.com/user-attachments/assets/31091b97-9793-4562-9923-5ebc24bc2a75" />
<br>
I made sure that there is enough space for all the components that and all the components could be easily routed . 

## 17th December :- 2.5 hours
### Making the PCB layout - 2 
So Now I started placing all the RP2040 components starting the with Crystal ossilator circuit and then the flash memory . I placed them well into the SET <br> <img width="927" height="487" alt="Screenshot 2026-12-26 025436" src="https://github.com/user-attachments/assets/5a03b033-7bd1-4600-9e01-e2ed23d5393e" />
<br>
after that still there were multiple components yet to be placed . I missed the CC resistors and the data resistors to be placed as well .So I first of all placed them then I moved and placed them . I had to make changes onto the the flash layout as well because of that , then few  decoupling capacitors and LEDS were let to be placed . So I added then ot the layout as well and this is how it looks finally <br> <img width="1013" height="710" alt="Screenshot 2026-12-26 030113" src="https://github.com/user-attachments/assets/da537f06-27cd-46e3-a22f-51858897d04e" />
<br>  after this I added Text near each Pin connections as well . So that It turns out to be easy to recognize <br> <img width="597" height="437" alt="Screenshot 2026-12-26 030716" src="https://github.com/user-attachments/assets/6cf51fcc-fac2-46f8-9af9-2fe607b9c5b7" />
<br> <img width="910" height="686" alt="Screenshot 2026-12-26 030729" src="https://github.com/user-attachments/assets/873a076c-cf8f-473d-8e79-80e40a7a6703" />
<br>

## 17th Decemnber :-  3.5 hours
### Routing the PCB - 1  

So I started with routing the USB-C and it's data lines <br> <img width="895" height="655" alt="Screenshot 2026-12-26 104947" src="https://github.com/user-attachments/assets/489b4e38-ab9e-4c79-ab09-01015119fbff" /> <br>then after that I went and did routing for the 12 V jack and  5V voltagere regulator <br><img width="895" height="655" alt="Screenshot 2026-12-26 104947" src="https://github.com/user-attachments/assets/5467e572-2ad5-42be-b0b3-513b588a58d8" />
<br>
then I routed the 3.3V voltage regulator and and dual amplifier <br> <img width="1365" height="667" alt="Screenshot 2026-12-26 105520" src="https://github.com/user-attachments/assets/c9283256-166a-403b-ac95-f46e20be00ee" />
<br><img width="1101" height="662" alt="Screenshot 2026-12-26 105831" src="https://github.com/user-attachments/assets/d2b6e8d8-c338-4cc8-a697-001a261b711a" />
<br>

then I went and routed the components for the RP2040 . I routed the Flash Memory <br> <img width="1042" height="662" alt="Screenshot 2026-12-26 110232" src="https://github.com/user-attachments/assets/b07c2bb7-b936-470b-842c-ea46d7982ca0" />
<br> then I went and routed the Ossilator for it <br> <img width="653" height="570" alt="Screenshot 2026-12-26 110416" src="https://github.com/user-attachments/assets/dc2a563e-28f3-478b-8f2c-0d5f782a70df" />
<br>

Then I did more of the internal connections for the RP2040 and few remaning routs for the Power circuits  . I <br> <img width="1396" height="708" alt="Screenshot 2026-12-26 110729" src="https://github.com/user-attachments/assets/32d65aec-3ee9-4a0b-97e5-3f1409cae299" /> <br>I made sure that the routs are clean and simple , I did made few changes onto it and this is how it looks 
<br><img width="780" height="577" alt="Screenshot 2026-12-26 110846" src="https://github.com/user-attachments/assets/c456473a-85e9-4449-a4e4-4cc9cdeab7df" />

<br> NOW we will rout the Connectors and do the rest of other routing 

## 18th December :-  2.25 hours
## Routing the PCB - 2 (Connector connection and finishing the routing)

So I started with routing the Connecotrs from the Top right <br> <img width="1277" height="712" alt="Screenshot 2026-12-26 112533" src="https://github.com/user-attachments/assets/d1b47724-8d16-4d73-8113-0887a0d37e4e" />
<br> then one by one I routed the other all the top connectors , I made sure that the routs are Clean and simple and It is good enough to make a good fillzone <br><img width="1377" height="677" alt="Screenshot 2026-12-26 112924" src="https://github.com/user-attachments/assets/a996bf76-2f0f-476a-a793-9d453081cacb" />
<br> after that I moved toward the bottom connectors . First I routed the Bottom  Connectors which were connected to the RP2040 . I had to make few changes onto the previous design and again made sure that it has a clean rout  but ya this is how it looks<br><img width="1200" height="602" alt="Screenshot 2026-12-26 113619" src="https://github.com/user-attachments/assets/738dd764-0b1c-4033-a90a-d7ec6fe1c946" />
<br><img width="832" height="646" alt="Screenshot 2026-12-26 114104" src="https://github.com/user-attachments/assets/c6805389-c20c-4b71-9fe4-f9f22df1f379" />
<br>
then I routed the remaining routs . The one for the Reset buttons and others  <br> <img width="901" height="635" alt="Screenshot 2026-12-26 114513" src="https://github.com/user-attachments/assets/7b15d0df-0932-4594-b217-4048dd8e901d" />
<br><img width="1062" height="781" alt="Screenshot 2026-12-26 114539" src="https://github.com/user-attachments/assets/6b3cc5ad-af39-43dc-9ec8-6b99dc696300" />
<br> and this is the PCB Look <br> <img width="927" height="693" alt="image" src="https://github.com/user-attachments/assets/917f3960-5c60-4278-80bc-d1ac0f0fe894" />
<br> Looks More like a UNO now.

## 19th Decemnber :- 1.5 hours
### Adding the Fillzone , Solving all the disconnection and DRC the Board
So I Fisrt added GND Fillzone to both Side of the PCB , but the top side FillZone was very inconsistent  <br><img width="785" height="610" alt="Screenshot 2026-12-26 115722" src="https://github.com/user-attachments/assets/94289048-b4b4-401d-860d-4c42628906be" /> Also there were multiple disconeection onto the PCB as well <br> <img width="1168" height="652" alt="Screenshot 2026-12-26 120024" src="https://github.com/user-attachments/assets/e6c6015a-884f-4d44-96af-147788ee72f1" />
<br> <img width="332" height="715" alt="Screenshot 2026-12-26 120239" src="https://github.com/user-attachments/assets/4a084466-1f15-4261-9bed-084d9b0d99bb" />
<br> So then I started solving the FillZones and the errors and this is how the PCB looked then <br> <img width="598" height="460" alt="Screenshot 2026-12-26 120330" src="https://github.com/user-attachments/assets/b69cf564-d1ee-4609-b357-9f296f831482" />
<br>  then I DRC the board and still there were few Erros <br><img width="605" height="386" alt="Screenshot 2026-12-26 120413" src="https://github.com/user-attachments/assets/804b3695-0523-42b2-8c65-119031bab750" />
<br>  <img width="452" height="512" alt="Screenshot 2026-12-26 120554" src="https://github.com/user-attachments/assets/1b0e07eb-4077-4e67-a966-52981d44eca4" />
<br>
So I solved them and this is the final look of the PCB 

<br><img width="797" height="626" alt="Screenshot 2026-12-26 120610" src="https://github.com/user-attachments/assets/8fe5fd61-4536-4985-aa32-b9cbd67b2d23" />
<br><img width="710" height="602" alt="Screenshot 2026-12-26 120806" src="https://github.com/user-attachments/assets/d5af2c21-d8ed-49e2-81cd-f6742fa36a9e" />
<br><img width="772" height="680" alt="Screenshot 2026-12-26 120817" src="https://github.com/user-attachments/assets/fd6b6359-8091-4892-a445-a0005605c27b" />
<br><img width="795" height="677" alt="Screenshot 2026-12-26 120825" src="https://github.com/user-attachments/assets/fc3d2094-297b-4128-ab21-4c7fecae9807" />
<br>


## 26th December :- 1.25 hour
### Uploaded it on github and made the BOM
So I uploaded everthing on githib and made the BOM and a proper Readme .
<br> <img width="1312" height="873" alt="image" src="https://github.com/user-attachments/assets/af8f9e20-8ee8-49a2-a573-08aefff14c5e" />

<br>

## Total hours :- 27.75 hour
