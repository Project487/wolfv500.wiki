**# Input to AuxLS**

I made sure inputs did not exceed 5V; for analog inputs use a voltage divider and for digital inputs use a step down regulator (eg LM7805).  For my examples Oil Pressure and Fuel Level were analog while Speed was digital.

Screenshots of the Aux configuration pages follow.  The calibration table is a result of known voltages for the range of your sensors.  For example:
VDO oil pressure sensor: 0 PSI = 10 ohms, 75 PSI = 200 ohms.
Fuel sensor: Empty = 84 ohms, Full = 14 ohms.
Speed sensor: Factory reed switch build into diff output, 8 pulses/revolution. (Eight magnets in output shaft).

Speed sensor is set up in 'Sensor Config' page, where Aux pin is allocated and some factor to relate the pulse frequency and vehicle speed is defined.  The derivation of this factor is unknown.  Make sure the allocated pin is not used by any other input or output.

Voltage divider example:

12V ------R1=330-------------R2=200-------ground
                     |
                     |<----Aux pin voltage----->
                     |
                     | 
               output to Aux pin

R1 is a calculated value; for low resistance use wire wound 5W resistors
R2 is the sensor resistance

Calculate max voltage    (Aux pin voltage V) / 12 = R2 / (R1 + R2)
                                                V = 12 * R2 / (R1 + R2)
                                                  = 12 * 200 / 530
                                                  = 4.53

Calculate min voltage    (Aux pin voltage V) / 12 = R2 / (R1 + R2)
                                                V = 12 * R2 / (R1 + R2)
                                                  = 12 * 10 / 340
                                                  = 0.35