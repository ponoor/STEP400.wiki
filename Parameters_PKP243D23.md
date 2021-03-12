# Orientalmotor / PKP243D23

## Where to get
[ORIM VEXTA](https://www.orimvexta.co.jp/)

## Specification
| | Datasheet | Measured |
| --- | --- | --- |
| Voltage | 1.8V|  | 
| Phase Current | 2.3A |   | 
| Resistance | 0.78ohm| 1.6ohm | 
| Inductance | 1.4mH| 1.1mH | 
| Holding Torque | 0.35Nm |  | 
| Ke [V/Hz] |  | 0.0148|

### Measured waveform
<img src="https://ponoor.com/cms/wp-content/uploads/2021/03/waveform_pkp243d23.png" alt="waveform" width="800" />

## Example parameter values
| Parameter | 24V DEC| 24V HEX | 48V DEC | 48V HEX |
| --- | --- | --- | --- | --- |
| KVAL_HOLD |9|9|5|5|
| KVAL_RUN |27|1B|14|E|
| KVAL_ACC |27|1B|14|E|
| KVAL_DEC |27|1B|14|E|
| INT_SPEED |5951|173F|5951|173F|
| ST_SLP |10|A|5|5|
| FN_SLP_ACC |30|1E|15|F|
| FN_SLP_DEC |30|1E|15|F|

- Config file(24V) : [config.txt]()
- Config file(48V) : [config.txt]()

## BEMF compensation curve
<img src="https://ponoor.com/cms/wp-content/uploads/2021/03/pkp243d23_24v.png" alt="compensation curve 24V" width="400" />
<img src="https://ponoor.com/cms/wp-content/uploads/2021/03/pkp243d23_48v.png" alt="compensation curve 48V" width="400" />
