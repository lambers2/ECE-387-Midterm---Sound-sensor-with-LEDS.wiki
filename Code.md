This section will show and explain the code that I used in the project. I was able to find the code for frequency detection online [here](http://www.instructables.com/id/Arduino-Frequency-Detection/?ALLSTEPS). I added some to this to flash different colors based on which frequency it is and altered some to have no errors or warnings when the code is compiled.

Starting at the beginning, the very first thing to do is to declare all the variables and pins that we will need. 

    //clipping indicator variables
    boolean clipping = 0;
 
    // LED pins and digital ouput for sensor
    #define rpin 5
    #define gpin 6
    #define bpin 3
    #define DIGITSENSOR 13

    //data storage variables
    double newData = 0;
    byte prevData = 0;
    unsigned int time = 0;//keeps time and sends vales to store in timer[] occasionally
    int timer[10];//sstorage for timing of events
    int slope[10];//storage for slope of events
    unsigned int totalTimer;//used to calculate period
    unsigned int period;//storage for period of wave
    byte index = 0;//current storage index
    float frequency;//storage for frequency calculations
    int maxSlope = 0;//used to calculate max slope as trigger point
    int newSlope;//storage for incoming slope data

    //variables for decided whether you have a match
    byte noMatch = 0;//counts how many non-matches you've received to reset variables if it's been too long
    byte slopeTol = 3;//slope tolerance- adjust this if you need
    int timerTol = 10;//timer tolerance- adjust this if you need

    //variables for amp detection
    unsigned int ampTimer = 0;
    byte maxAmp = 0;
    byte checkMaxAmp;
    byte ampThreshold = 30;//raise if you have a very noisy signal

This is the code used for declaring pins and variables, at the top I declare the pins for the LED strip and the sensor. The names help identify which color they go to (rpin for red and so on) with DIGITSENSOR being the pin for receiving the digital output from the sensor. The next declarations are used to help determine if the input signal is a sine wave or not, if it is a sine wave, the wave will have a period which we can then use to calculate. This calculation is done by taking the slope of the wave and subtracting it from the previous max slope and then seeing if the amount of time it took to get the data is the same. If no match then no match is increased by 1. That signals period is stored in the indexed position.  Next is the setup function.

The setup function is called at the first upload of the program to the board, it is where pins are declared as inputs or outputs and intial values are set. 

    void setup(){
  
      Serial.begin(9600);
  
      pinMode(13,OUTPUT);//led indicator pin
      pinMode(12,OUTPUT);//output pin
  
      cli();//diable interrupts
  
      //set up continuous sampling of analog pin 0 at 38.5kHz
 
      //clear ADCSRA and ADCSRB registers
      ADCSRA = 0;
      ADCSRB = 0;
  
      ADMUX |= (1 << REFS0); //set reference voltage
      ADMUX |= (1 << ADLAR); //left align the ADC value- so we can read highest 8 bits from ADCH register only
  
      ADCSRA |= (1 << ADPS2) | (1 << ADPS0); //set ADC clock with 32 prescaler- 16mHz/32=500kHz
      ADCSRA |= (1 << ADATE); //enabble auto trigger
      ADCSRA |= (1 << ADIE); //enable interrupts when measurement complete
      ADCSRA |= (1 << ADEN); //enable ADC
      ADCSRA |= (1 << ADSC); //start ADC measurements
  
      sei();//enable interrupts
    }

For this method, it is started by initializing the serial monitor at a 9600 baud rate, which is what the sensor runs at for outputting values. The next step taken is labeling the on board LED at pin 13 as an output which will be used later. Pin 12 is used as an output pin for outputting specific values if an event occurs. After this interrupts are disabled and this is to be able to enable and set initial values for the ADC. After the interrupts are turned off, registers A and B for the ADC are set to 0 to clear them. Next an a standard voltage is inputted into the mux for the ADC and is then shifted as far as left as possible so the highest 8 bits from the register can be read. Then ADC is then enabled along with auto trigger and then starting the ADC measurements. Every time a measurement is complete, an interrupt occurs and it is later seen that this is when period is determined. 

Next starts an interrupt for when a new ADC value is read from the sensor and ready to be analyzed. 

      ISR(ADC_vect) {//when new ADC value ready

      PORTB &= B11101111;//set pin 12 low
      prevData = newData;//store previous value
      newData = ADCH;//get value from A0
      if (prevData < 127 && newData >=127){//if increasing and crossing midpoint
        newSlope = newData - prevData;//calculate slope
        if (abs(newSlope-maxSlope)<slopeTol){//if slopes are ==
          //record new data and reset time
          slope[index] = newSlope;
          timer[index] = time;
          time = 0;
          if (index == 0){//new max slope just reset
            PORTB |= B00010000;//set pin 12 high
            noMatch = 0;
            index++;//increment index
          }else if (abs(timer[0]-timer[index])<timerTol && abs(slope[0]-newSlope)<slopeTol){//if timer duration and slopes match
            //sum timer values
            totalTimer = 0;
            for (byte i=0;i<index;i++){
               totalTimer+=timer[i];
            }
            period = totalTimer;//set period
            //reset new zero index values to compare with
            timer[0] = timer[index];
            slope[0] = slope[index];
            index = 1;//set index to 1
            PORTB |= B00010000;//set pin 12 high
            noMatch = 0;
          } else {//crossing midpoint but not match
            index++;//increment index
            if (index > 9){
              reset();
            }
          }
        }else if (newSlope>maxSlope){//if new slope is much larger than max slope
          maxSlope = newSlope;
          time = 0;//reset clock
          noMatch = 0;
          index = 0;//reset index
        }else{//slope not steep enough
          noMatch++;//increment no match counter
          if (noMatch>9){
             reset();
          }
        }
      }
 
