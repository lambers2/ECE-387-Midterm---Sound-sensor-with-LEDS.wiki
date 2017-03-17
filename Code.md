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
 
This section of code starts off by setting pin 12 to 0, which clears the memory for the ADC and starts with fresh values for the new measurements. We then take the new data taken in and the previous data that was stored and compare them to see if they have an increasing slope value and cross at the midpoints, meaning it can detect the frequency of the signal. if that is true, it records the slope value and if that new slope value measured is within the tolerance and equal to each other,it records that slope value in the first register for the ADC and the time is then reset. The argument checked is to see if the slope and the time are equal, if they are equal, then that means there is a constant frequency to the signal, if it is the, the amount of times it occurred and reset the timer is calculated and that value is the period. This sets the 12 pin high and gives new zero values for the registers and resets error variables. if these midpoints did not match, all values are reset and the measurements are started over again. If the new slope is significantly larger than the old slope, then the timer is reset and the index for the registers is reset as a new value must be calculated. if the slope isn't steep enough, then the noMatch counter is incremented to say there was no match and if there has been 9 no match values, all values are reset to try again. The next segment checks for clipping and resets all the necessary values.

    if (newData == 0 || newData == 1023){//if clipping
        PORTB |= B00100000;//set pin 13 high- turn on clipping indicator led
        clipping = 1;//currently clipping
      }
 
      time++;//increment timer at rate of 38.5kHz
  
      ampTimer++;//increment amplitude timer
      if (abs(127-ADCH)>maxAmp){
        maxAmp = abs(127-ADCH);
      }
      if (ampTimer==1000){
        ampTimer = 0;
        checkMaxAmp = maxAmp;
        maxAmp = 0;
     }
    }

    void reset(){//clea out some variables
      index = 0;//reset index
      noMatch = 0;//reset match couner
      maxSlope = 0;//reset slope
    }


    void checkClipping(){//manage clipping indicator LED
      if (clipping){//if currently clipping
        PORTB &= B11011111;//turn off clipping indicator led
        clipping = 0;
      }
    }

In this segment, it is checked if the new data is clipping and if it is, turns the clipping LED indicator at pin 13 on and sets a value to 1 for checking later. The timer is then increased and checks to see the timer value for detecting the amplitude of the signals. The next method is then used to reset all values to start measurements over again. After that, clipping is checked if there is clipping, it turns the LED at pin 13 off and sets the check value to 0.

This segment of code is where LED values are set based on a certain frequency.

    void loop(){

      analogWrite(rpin,0);
      analogWrite(bpin,0);
      analogWrite(gpin,0);
      int r,g,b;
       checkClipping();
     if (checkMaxAmp>ampThreshold){
        frequency = 38462/float(period);//calculate frequency timer rate/period
  
        //print results
        Serial.print(frequency);
        Serial.println(" hz");
  
      if ((frequency < 500 && frequency > 0)){
        r = 255;
        analogWrite(rpin, r);
        delay(80);
      }else if((frequency < 1500 && frequency > 800)){
        b = 255;
        analogWrite(bpin,b);
        delay(80);
      } else if ((frequency < 2500 && frequency > 1800)){
        g = 255;
        analogWrite(gpin,g);
        delay(80);
      } else if (frequency > 2800 && frequency < 3500){
       g = 100;
       analogWrite(gpin,g);
       delay(80);
      } else if (frequency > 3800 && frequency <  4500){
        r = 100;
       analogWrite(rpin,r);
       delay(80);
      } else {
        r = 0;
        g = 0;
        b = 0;
    
      }

     }
    }

The loop function for Arduino constantly loops and executes the code inside of it. To start, the pins for different color settings for the LED strip are set to a 0 value so no lights are turned on. It's then checked if the value was clipping and if not, it checks the Max amplitude to the threshold and if it's greater than that, it will calculate the frequency. The frequency is calculated by taking the period value calculated earlier and taking the constant timer rate of 38,462 divided by the period and prints the results to the serial monitor. Then is a series of if/else statements to say if the calculated frequency value is within a certain range, change the LED strip to  be a specific color via the analogWrite() function. After the value has been written, the code waits 80 milliseconds which is key, if it was any less the strip colors would not be bright due to colors changing so often, it would be impossible to differentiate between colors. If the frequency value is not within any certain range, the color values are set back to 0 and the LED doesn't flash a color, this allows a difference between beats to be differentiated with no color. 