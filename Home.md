Welcome to the ha-zha-new wiki!

## python tuning for HASS
I use the cset command with rasbian to use exclusive one core for the HASS program.
This has the adavantage, that no other process can use this cpu and there are no context switches to other cpus for HASS.
Also no other processes like DB's during a cleanup/compression run can take all resources. 

Preserve one core (here core 3):

`cset set -v  --cpu 3 --mem 0 --set ha --cpu_exclusive`

assign the HASS process to cset 'ha':

`cset proc --move --toset=ha --threads  --pid $(ps ax|grep hass|grep -v grep| awk '{print $1}')`

## using the topology map
run inside the .homeassistant directory 

`python3 zigbee2dot.py > topo.dot`

and copy the content of topo.dot to an[ online viewer]( http://webgraphviz.com/) or use a local version:
This is my home topology:
![](https://raw.githubusercontent.com/wiki/Yoda-x/ha-zha-new/image/topo.png)

## List of events and how to use them
TBD

## Problems installing my zigpy/bellows with pip3
see [issue](https://github.com/Yoda-x/ha-zha-new/issues/22)

## Paring INNR RB 148
no template needed, 

## Pairing Tradfri Wireless dimmer
**paring is somehow tricky and may not work on the first try**

unpair first: 4x quick clicks
 
permit join

pair: long press until paired

## Paring Xiaomi sensor
unpair: keep button pressed until light blinks 3x 

permit join

pair: 
* keep button pressed until light blinks 3x  
* click every second to keep sensor awake, until two(magnet/motion), three/four (ht/weather)  new entities show up in HASS

## Pairing lumi.sensor_86sw2
easy, just keep one switch pushed until both leds blink, then just wait

## configuration.yaml
<pre>
zha_new:
  usb_path: /dev/ttyUSB0
  database_path: /home/homeassistant/.homeassistant/zigbee.db
  device_config: 
# temp/humidity sensor        
    "00:15:8d:00:01:6f:fa:50-1":
      type: sensor
      in_cluster: [0x0000, 0x0001, 0x0003, 0x0009, 0xff01 , 0xffff]
      config_report:
        - [ 0x0405, 0, 60, 3600, 5]
        - [ 0x0402, 0, 60, 3600, 5]
</pre>
* 00:15:8d:00:01:6f:fa:50-1 -> `<ieee>-<endpoint>`
* type: can be sensor, binary_sensor, light, switch
* in_cluster: allowed clusters from list of existing clusters; as not all clusters are useful; extend existing hardcoded profile
* out_cluster: allowed clusters from list of existing clusters; as not all clusters are useful; extend existing hardcoded profile
* config_report: is a list of lists [cluster_id, attribute_id, min_time, max_time, min_changed value]
* model: overwrite/set model name (basic cluster, attribute #5)
* manufacturer: overwrite/set manufacturer name (basic cluster, attribute #4)
* template: uses a DH file to set the above options or do other device specific stuff
