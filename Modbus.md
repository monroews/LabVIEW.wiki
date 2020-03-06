We use Modbus (RS485) to communicate with a growing number of devices in the laboratory and pilot plants.

We always use 9600 baud and a 2 wire RS485 system. Different devices have different parity requirements and devices with different parity requirements can't be placed on the same RS485 network. We can easily handle this by connecting these devices to different USB ports.

We invented our own wiring standard to make it easy to add devices on a RS485 network.

## Parts for connecting devices to computer
|Description| part number | image | purpose |
|---|---|---|---|
|[USB to RS 485 two wire converter with 9 pin output]()|[1165-1024-ND](https://www.digikey.com/products/en?keywords=1165-1024-ND) |![](https://media.digikey.com/Photos/B&B%20Electronics/MFG_485USB9F-2W_tmb.jpg) | convert USB to RS 485 |
|[9 pin male to Ethernet](https://www.norcomp.net/rohspdfs/BackShells/RJADK/RJADK09S70808Y1.pdf)|[RJADK09P7080831](https://www.digikey.com/product-detail/en/norcomp-inc/RJADK09P7080831/RJADK09P7080831-ND/1632199) |![](https://media.digikey.com/photos/Norcomp%20Photos/RJADK09P7080831_tmb.JPG) | convert to Ethernet cable|
|[Adapter Connector D-Sub, 15 Pin Female To Modular, Female Jack, 8p8c (RJ45) Gray](https://www.norcomp.net/rohspdfs/BackShells/RJADK/RJADK15S70808Y1.pdf)| [RJADK15S7080831	](https://www.digikey.com/product-detail/en/norcomp-inc/RJADK15S7080831/RJADK15S7080831-ND/1632208)|![](https://media.digikey.com/photos/Norcomp%20Photos/RJADK15S7080831_tmb.JPG)| Golander pump to Ethernet|
|[D-Sub Contact Female Socket Gold 20-24 AWG Crimp Stamped](http://portal.fciconnect.com/Comergent//fci/drawing/c01-8656-0522.pdf)|[609-4423-1-ND](https://www.digikey.com/product-detail/en/amphenol-icc-fci/86566520064LF/609-4423-1-ND/2665621)|![](https://media.digikey.com/Photos/FCI%20Photos/86566520064LF_tmb.jpg)| jumper wires for Golander pump|
|Ethernet splitter| [ODC18 BS](https://www.amazon.com/dp/B00OPE3MH0/ref=pe_2640190_232586610_TE_dp_i1)| ![](https://images-na.ssl-images-amazon.com/images/I/61ZDNNS53eL._SL1000_.jpg)| daisy chain devices |

## Golander pump connector wiring

* jump pin 4 (External DC power input) to 10 (Positive of internal +12V power source)
* jump pin 8 (Ground of external power) to 11 (Ground of Internal power source)

## Our Ethernet cable standard
This standard works with either A or B cables.

| RS485 | RJ45 pin | Ethernet color | DB 9 and 15 wires | DB pins |
|---|---|---|---|---|
| A | 4 | Blue | Red | 2 |
| B | 5 | White with blue stripe | Green | 3 |
|ground|8| Brown | white | 4 (on DB9) |



## Device datasheets
|Device| modbus manual| parity |
|---|---|---|
|[Golander Pump](http://golanderpump.com/pub/media/updown/manuals/BT-SV2_manual.pdf)|[modbus manual](http://golanderpump.com/pub/media/updown/manuals/Peristaltic_Pump_MODBUS.pdf)| even |
|[HF turbidimeter old series](http://www.hfscientific.com/DAMP/OM-24031_MicroTOL_Online_turbidimeter_manual-rev2-7(Old-series).pdf)|page 23)|change to even parity|
|[HF UV meter](http://media.wattswater.com/OM-24031_MicroTOL_Online_turbidimeter_manual-rev2-7(Old-series).pdf)|[modbus manual]()|change to even parity|
|[ChemTrac HydroACT](https://chemtrac.com/wp-content/uploads/HydroACT-Series-Handout-062317.pdf)|[modbus manual](https://github.com/monroews/About/raw/master/ChemTrac%20HydroACT%20ModbusMap%20(2).pdf)| change to even parity|

## Golander pump pinout

|DB15 pin| description| connect to|
|---|---|---|
|2|B|red wire|
|3|A|green wire|
|4|Power input| 10|
|8|Ground of external power| 11, white wire|
|10| + 12V power supply|4|
|11| ground of power supply|8|