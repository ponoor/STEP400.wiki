**The documentation of STEP400 is [here](https://ponoor.com/en/docs/step400/).**

***

# Example parameters for STEP400

The file name should be `config.txt` for a microSD card, but file names are different here to identify.  Please rename them when you copy to your microSD, or copy the content of the Json files to your config.txt file.

We are currently testing the following motors:

### MERCURY MOTOR
| MPN | Size | Resistance | Inductance | Phase Current | Voltage | Holding Torque | Ke | Config Files |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [SM-42BYG011-25](https://github.com/ponoor/STEP400/wiki/Parameters_SM_42BYG011_25) | NEMA17 | 34ohm | 46mH | 0.33A | 12V | 0.23Nm |0.0763| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/SM-42BYG011-25_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/SM-42BYG011-25_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/SM-42BYG011-25_72V.json) |
| ST-42BYH1004-5013 | NEMA17 | 5.0ohm | 11.5mH | 1.0A | 5V | 4.4Kgf.cm |-|-|
| [ST-42BYH1684-1612](https://github.com/ponoor/STEP400/wiki/Parameters_ST_42BYH1684_1612) | NEMA17 | 1.65ohm | 4.1mh | 1.68A | 2.8V | 4.4Kgf.cm |0.0151| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/ST-42BYH1684-1612_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/ST-42BYH1684-1612_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/ST-42BYH1684-1612_72V.json) |
| ST-57BYG076-0604 | NEMA23 | 20ohm | 55mH | 0.6A | 12V | 13Kgf.cm |0.248| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/ST-57BYG076-0604_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/ST-57BYG076-0604_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/ST-57BYG076-0604_72V.json) |
| [ST-57BYG076-3004D](https://github.com/ponoor/STEP400/wiki/Parameters_ST_57BYG076_3004D) | NEMA23 | 1ohm | 3.5mH | 3A | 3V | 18Kgf.cm |0.2985| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/ST-57BYG076-3004D_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/ST-57BYG076-3004D_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/ST-57BYG076-3004D_72V.json) |

### Orientalmotor
| MPN | Size | Resistance | Inductance | Phase Current | Voltage | Holding Torque | Ke | Config Files|
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PKP213D05 | NEMA8 | 8.5ohm | 4.1mH | 0.5A | 4.25V | 0.02Nm |0.0049| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/PKP213D05_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/PKP213D05_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/PKP213D05_72V.json) |
| PKP223D15 | NEMA11 | 1.18ohm | 0.96mH | 1.5A | 1.77V | 0.095Nm |0.0067| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/PKP223D15_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/PKP223D15_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/PKP223D15_72V.json) |
| PKP243D23 | NEMA17 | 0.78ohm | 1.4mH | 2.3A | 1.8V | 0.35Nm |0.0148| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/PKP243D23_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/PKP243D23_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/PKP243D23_72V.json) |
| PKP246D23 | NEMA17 | 1.4ohm | 3.3mH | 2.3A | 3.2V | 0.99Nm |0.0431| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/PKP246D23_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/PKP246D23_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/PKP246D23_72V.json) |

### Usongshine
| MPN | Size | Resistance | Inductance | Phase Current | Voltage | Holding Torque |Ke|Config Files|
| --- | --- | --- | --- | --- | --- | --- |---|---|
| 17HS2408S| NEMA17 | 8.0ohm | 10mH | 0.6A | 4.8V | 12N.cm |0.0405| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS2408S_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS2408S_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS2408S_72V.json) |
| 17HS3401S| NEMA17 | 2.4ohm | 2.8mH | 1.3A |  | 28N.cm |0.02753| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS3401S_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS3401S_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS3401S_72V.json) |
| 17HS4023| NEMA17 | 4.0ohm | 3.2mH | 0.7A | 12V | 14N.cm |0.00981| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS4023_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS4023_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS4023_72V.json) |
| 17HS4401S| NEMA17 | 1.5ohm | 2.8mH | 1.7A |  | 40N.cm |0.02753| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS4401S_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS4401S_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS4401S_72V.json) |
|23HS5628|NEMA23|0.9ohm|2.5mH|2.8A|-|126N.cm|0.0473| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/23HS5628_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/23HS5628_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/23HS5628_72V.json)|

### STEPPER ONLINE
| MPN | Size | Resistance | Inductance | Phase Current | Voltage | Holding Torque |Ke|Config Files|
| --- | --- | --- | --- | --- | --- | --- |---|---|
| [17HS08-1004S](https://www.omc-stepperonline.com/nema-17-bipolar-1-8deg-16ncm-22-6oz-in-1a-3-7v-42x42x20mm-4-wires.html)|NEMA17|3.7ohm|4.5mH|1.0A|3.7V|16N.cm|0.01645| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS08-1004S_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS08-1004S_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/17HS08-1004S_72V.json) |

### 多摩川精機 / Tamagawa
| MPN | Size | Resistance | Inductance | Phase Current | Voltage | Holding Torque |Ke|Config Files|
| --- | --- | --- | --- | --- | --- | --- |---|---|
| [TS3692N65](https://wakamatsu.co.jp/biz/products/detail.php?product_id=62020023)|NEMA8|8.5ohm|3.4mH|0.35A|3.0V|0.017Nm|0.00495| [24V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/TS3692N65_24V.json) [48V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/TS3692N65_48V.json) [72V](https://github.com/ponoor/STEP400/blob/develop/configTool/sample-setups/TS3692N65_72V.json) |
