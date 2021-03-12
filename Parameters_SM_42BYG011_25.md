# MERCURY MOTOR / SM-42BYG011-25
![](http://ponoor.com/manage/wp-content/uploads/2020/10/09238-01.jpg)

## Where to get
- [Sparkfun](https://www.sparkfun.com/products/9238)
- [Strawberry Linux](http://strawberry-linux.com/catalog/items?code=12026)
- [秋月電子通商](https://akizukidenshi.com/catalog/g/gP-05372/)

## Specification
| | Datasheet | Measured |
| --- | --- | --- |
| Voltage | 12V |  | 
| Phase Current | 0.33A |   | 
| Resistance | 34ohm | 34.2ohm | 
| Inductance | 46mH | 45.0mH | 
| Holding Torque | 0.23Nm |  | 
| Ke [V/Hz] |  | 0.0763 |

### Measured waveform
<img src="https://ponoor.com/cms/wp-content/uploads/2021/03/waveform_SM-42BYG011-25.png" alt="waveform" width="800" />

## Example parameter values
| Parameter | 24V DEC | 24V HEX | 48V DEC | 48V HEX |
| --- | --- | --- | --- | ---|
| KVAL_HOLD | 54 |36| 27 |1B|
| KVAL_RUN | 169 |A9| 85 |55|
| KVAL_ACC | 169 |A9| 85 |55|
| KVAL_DEC | 169 |A9| 85 |55|
| INT_SPEED | 8070 |1F86| 8070 |1F86|
| ST_SLP | 52 |34| 26 |1A|
| FN_SLP_ACC | 142 |8E| 71 |47|
| FN_SLP_DEC | 142 |8E| 71 |47|

- Config file(24V) : [config.txt](https://github.com/kanta/STEP400_prototype/blob/master/rev4/configTool/sample-setups/SM-42BYG011_24V/config.txt)
- Config file(48V) : [config.txt]()

## BEMF compensation curve
<img src="https://ponoor.com/cms/wp-content/uploads/2021/03/SM-42BYG011-24V.png" alt="compensation curve 24V" width="400" />
<img src="https://ponoor.com/cms/wp-content/uploads/2021/03/SM-42BYG011_48V.png" alt="compensation curve 48V" width="400" />
