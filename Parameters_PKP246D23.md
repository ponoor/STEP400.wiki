# Orientalmotor / PKP246D23

## Where to get
[ORIM VEXTA](https://www.orimvexta.co.jp/)

## Specification
| | Datasheet | Measured |
| --- | --- | --- |
| Voltage | 3.2V |  | 
| Phase Current | 2.3A |   | 
| Resistance | 1.4ohm | 2.0ohm | 
| Inductance | 3.3mH | 1.7mH | 
| Holding Torque | 0.99Nm |  | 
| Ke [V/Hz] |  | 0.0431|

### Measured waveform
<img src="https://ponoor.com/cms/wp-content/uploads/2021/03/waveform_pkp246d23.png" alt="waveform" width="800" />

## Example parameter values
| Parameter | 24V DEC| 24V HEX | 48V DEC | 48V HEX |
| --- | --- | --- | --- | --- |
| KVAL_HOLD |16|10|8|8|
| KVAL_RUN |49|31|24|18|
| KVAL_ACC |49|31|24|18|
| KVAL_DEC |49|31|24|18|
| INT_SPEED |4531|11B3|4531|11B3|
| ST_SLP |29|1D|15|F|
| FN_SLP_ACC |75|4B|38|26|
| FN_SLP_DEC |75|4B|38|26|

- Config file(24V) : [config.txt]()
- Config file(48V) : [config.txt]()

## BEMF compensation curve
<img src="https://ponoor.com/cms/wp-content/uploads/2021/03/pkp246d23_24v.png" alt="compensation curve 24V" width="400" />
<img src="https://ponoor.com/cms/wp-content/uploads/2021/03/pkp246d23_48v.png" alt="compensation curve 48V" width="400" />
