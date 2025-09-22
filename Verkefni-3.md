## GPS 15%
Lesefni:
* https://www.w3schools.com/cpp/cpp_arrays.asp
* https://www.w3schools.com/cpp/cpp_list.asp
* https://www.w3schools.com/cpp/cpp_vectors.asp
* https://www.w3schools.com/cpp/cpp_deque.asp
* https://www.w3schools.com/cpp/cpp_maps.asp
* AI vision sensor 
https://kb.vex.com/hc/en-us/articles/24616769643924-Coding-with-the-AI-Vision-Sensor-in-VEXcode-V5-C
### 1.hluti 25 stig
Setja upp GPS og stilla, fylgið þessum leiðbeiningum [Leiðbeiningar](https://kb.vex.com/hc/en-us/articles/360061932711-Using-the-V5-GPS-Sensor)

Sýnið kennara að allt virkar

### 2.hluti 25 stig
Búið til array eða lista sem geymir 6 hnit sem vélmennið ekur eftir , þið ráðið hvaða hnit þið setjið inn.
Skila kóða og vídeo

### 3.hluti 50 stig
### krækja í vefútgáfu af Vex V5 til að stilla AI vision https://codev5.vex.com/
Búið til array eða lista sem geymir 6 hnit, 30 cm frá hverju hniti er teningur með ýmist rauðum, grænum eða bláum lit.
Vélmennið skynjar lit þegar hann finnur grænan á það að lyfta því og fara með á upphafs hnit aðrir litir eru prentaðir út á skjá.
Skila kóða og videó


### sýnikóði Ai vision
``` c++


#include "vex.h"

using namespace vex;


// Brain should be defined by default
brain Brain;

// generating and setting random seed
void initializeRandomSeed(){
  int systemTime = Brain.Timer.systemHighResolution();
  double batteryCurrent = Brain.Battery.current();
  double batteryVoltage = Brain.Battery.voltage(voltageUnits::mV);

  // Combine these values into a single integer
  int seed = int(batteryVoltage + batteryCurrent * 100) + systemTime;

  // Set the seed
  srand(seed);
}



void vexcodeInit() {

  //Initializing random seed.
  initializeRandomSeed(); 
}


// Helper to make playing sounds from the V5 in VEXcode easier and
// keeps the code cleaner by making it clear what is happening.
void playVexcodeSound(const char *soundName) {
  printf("VEXPlaySound:%s\n", soundName);
  wait(5, msec);
}


// Include the V5 Library
#include "vex.h"
  
// Allows for easier use of the VEX Library
using namespace vex;

// User defined function
void myblockfunction_checkBlue();
// User defined function
void myblockfunction_checkGreen();
// User defined function
void myblockfunction_checkRed();

int Screen_precision = 0, Console_precision = 0;

float myVariable;
aivision::colordesc AIVision1__BLUEBOX(1, 0, 51, 255, 37, 0.55);
aivision::colordesc AIVision1__REDBOX(2, 255, 104, 4, 37, 0.55);
aivision::colordesc AIVision1__GREENBOX(3, 10, 148, 24, 37, 0.55);
vex::aivision AIVision1(PORT11, AIVision1__BLUEBOX, AIVision1__REDBOX, AIVision1__GREENBOX);

// User defined function
void myblockfunction_checkBlue() {
  Brain.Screen.setFont(mono40);
  Brain.Screen.clearLine(1);
  Brain.Screen.setCursor(Brain.Screen.row(), 1);
  Brain.Screen.setCursor(1, 1);
  AIVision1.takeSnapshot(AIVision1__BLUEBOX);
  if (AIVision1.objectCount > 0) {
    Brain.Screen.print("Blue Object Found");
  }
  else {
    Brain.Screen.print("No Blue Object");
  }
}

// User defined function
void myblockfunction_checkGreen() {
  Brain.Screen.setFont(mono40);
  Brain.Screen.clearLine(5);
  Brain.Screen.setCursor(Brain.Screen.row(), 1);
  Brain.Screen.setCursor(5, 1);
  AIVision1.takeSnapshot(AIVision1__GREENBOX);
  if (AIVision1.objectCount > 0) {
    Brain.Screen.print("Green Object Found");
  }
  else {
    Brain.Screen.print("No Green Object");
  }
}

// User defined function
void myblockfunction_checkRed() {
  Brain.Screen.setFont(mono40);
  Brain.Screen.clearLine(3);
  Brain.Screen.setCursor(Brain.Screen.row(), 1);
  Brain.Screen.setCursor(3, 1);
  AIVision1.takeSnapshot(AIVision1__REDBOX);
  if (AIVision1.objectCount > 0) {
    Brain.Screen.print("Red Object Found");
  }
  else {
    Brain.Screen.print("No Red Object");
  }
}

// "when started" hat block
int whenStarted1() {
  while (true) {
    myblockfunction_checkBlue();
    myblockfunction_checkRed();
    myblockfunction_checkGreen();
    wait(0.1, seconds);
  wait(5, msec);
  }
  return 0;
}


int main() {
  // Initializing Robot Configuration. DO NOT REMOVE!
  vexcodeInit();

  // post event registration

  // set default print color to black
  printf("\033[30m");

  // wait for rotation sensor to fully initialize
  wait(30, msec);

  whenStarted1();
}
```
