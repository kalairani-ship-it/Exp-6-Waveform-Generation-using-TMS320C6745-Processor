# Exp-6-Waveform-Generation-using-TMS320C6745-Processor

#          Waveform-Generation-using-TMS320C6745-Processor
# AIM: 
          
  To generate following waveforms using-TMS320C6745-Processor
  a.Triangular Waveform
  b. Sawtooth waveform
  c. Square Waveform

# Software REQUIRED: 

  PC Installed with CC V4
CCS v4
TMS320C6745 KIT
USB Cable
5V Adapter

# Procedure for build a project on wave generation using TMS320C6745 DSP
1.Hardware Setup:Power and PC Connections.Connect the 5V DC adapter to the TMS320C6745 DSP kit. Connect the JTAG/USB port of the kit to the PC using the USB cable. Connect the DAC output header/audio jack of the kit to the Oscilloscope (CRO) probe.

2.Create a CCS v4 Project:Open Code Composer Studio v4. Go to File > New > CCS C/C++ Project. Name the project (e.g., Waveform_Gen), select target device as TMS320C6745, and set project type to Executable.

3.Add Source Code:Right-click on the project in project explorer, select New > Source File. Save it as main.c. Copy and paste one of the program codes given below.

4.Build and Load:Go to Project > Build Project (Ctrl+B) to compile. Check for zero errors. Then go to Target > Connect Target and load the compiled .out executable file to the DSP target memory via Target > Load Program.

5.Execute and Observe:Run the program (F5). Observe the output waveform on the CRO channel, or use CCS View > Graph > Time/Frequency to plot memory buffer values.

# Program for Triangualar,sawtooth and square wave generation using TMS320C6745 DSP
~~~

#include <stdio.h>

// WAVE GENERATION USING TMS320C6745 DSP

#define N 128
#define PERIOD 64

float triangle[N];
float sawtooth[N];
float square[N];

int main()
{
    int i;
    int phase;

    // TRIANGULAR, SAWTOOTH AND SQUARE WAVE GENERATION

    for(i = 0; i < N; i++)
    {
        phase = i % PERIOD;

        // TRIANGULAR WAVE
        if(phase < PERIOD/2)
        {
            triangle[i] = -1.0 + 
                          (2.0 * phase / (PERIOD/2));
        }
        else
        {
            triangle[i] = 1.0 -
                          (2.0 * (phase-PERIOD/2) /
                          (PERIOD/2));
        }

        // SAWTOOTH WAVE
        sawtooth[i] = -1.0 +
                      (2.0 * phase / PERIOD);

        // SQUARE WAVE
        if(phase < PERIOD/2)
        {
            square[i] = 1.0;
        }
        else
        {
            square[i] = -1.0;
        }
    }

    printf("Wave Generation Completed Successfully\n");
    printf("Triangular Wave Samples Generated\n");
    printf("Sawtooth Wave Samples Generated\n");
    printf("Square Wave Samples Generated\n");

    return 0;
}

~~~


# OUTPUT
<img width="840" height="467" alt="image" src="https://github.com/user-attachments/assets/3343e40c-89e7-4a2b-88e8-3ceaef3d3703" />

# RESULT
The C programs for generating Triangular, Sawtooth, and Square waveforms were written, compiled using CCS v4, and loaded onto the TMS320C6745 DSP kit. The required output waveforms were successfully generated and verified on the CRO / CCS Graph window.
