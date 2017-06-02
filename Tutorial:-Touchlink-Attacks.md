[UNDER CONSTRUCTION]

In the following, we present instructions to pentest ZigBee-certified light bulbs. We assume the usage of an USRP as radio transceiver. If you are using a KillerBee radio (e.g., connected to `/dev/ttyUSB0`), please substitute `--sdr` with `--kb /dev/ttyUSB0`.

## Setup

First of all, connect the USRP to your host computer. To check if the USRP is connected correctly, run following command:

`$ uhd_find_devices`

The output should look like this:

```
--------------------------------------------------
-- UHD Device 0
--------------------------------------------------
Device Address:
    type: b200
    name: MyB200
    serial: 30DCE93
    product: B200
```

## Scan for Bulbs in the Touchlink Range

Scan all ZigBee channels for touchlink-enabled devices:

`z3sec_touchlink --sdr -c all scan`

If you find a touchlink-enabled device, the output looks similar to the following:

TBD

Alternatively, you can scan just specific channels (e.g., channel 20) via:

`z3sec_touchlink --sdr -c 20 scan`

If you cannot find touchlink-enabled devices, try the following:
* Check if the touchlink-enabled device is supplied with power
* Move the radio transeiver closer (less than a meter) to the target
* Experiment with different TX gain and antenna settings
* Repeat the scan multiple times

## Trigger the Identify Action

To trigger the identify action of a touchlink-enabled device, please run following command:

`z3sec_touchlink --sdr -c 20 identify -d 15`

This command scans for devices on channel 20, and if a target was found, triggers the identify action for 15 seconds.

### ACK Spoofing

If the triggering of the identify action does not work, please follow these instructions. 

Some touchlink-enabled devices require an MAC-layer acknowledgment (ACK) on the reception of the scan response. If they do not receive an ACK within a specified time frame of 864 microseconds, they drop further communication. 
Z3sec is too slow in sending this ACK since the processing of the received ZigBee frames is not performed on the hardware platform but in software, and therefore delayed for a few milliseconds.
However, we can impersonate an existing ZigBee device, referred to as spoofed device, by setting the extended source address of the scan request to the extended address of the spoofed device. 
As a result, the spoofed device sends an ACK upon reception of a scan response, even if this device had never sent any scan request. This is an inherent feature of the IEEE 802.15.4 MAC layer, and we can leverage this mechanism for “providing” ACKs timely. 

An exemplary command triggering the identify action of a touchlink-device on channel 20 for a duration of 15 seconds, while spoofing another ZigBee device that is within the wireless range:

`z3sec_touchlink --sdr -c 20 --src_panid 0xABCD --src_addr_ext 00:17:88:01:00:ed:5c:30 identify -d 15`

This command spoofs another ZigBee device that does not necessarily supports touchlink commissioning. In our example, the spoofed device has the PAN ID 0xABCD and the extended address 00:17:88:01:00:ed:5c:30.

## Reset Device to Factory-New

To reset a touchlink-enabled device to factory new, please run following command:

`z3sec_touchlink --sdr -c 20 reset`

This command scans for devices on channel 20, and if a target was found, resets the device to factory-new.

## Change Channel

To change the channel of a touchlink-enabled device, use following command:

`z3sec_touchlink --sdr -c 20 update --channel_new 26`

This command scans for devices on channel 20, and if a target was found, switches the channel of the device from 20 to 26.

## Join to other network

To join a touchlink-enabled device to another network, please run following command:

`z3sec_touchlink --sdr -c 20 join --channel_new 26 --pan_id_new 0xABCD --network_key BAD1CECAFEFEED8BEEFD00DEB00BFA11`

This command scans for devices on channel 20, and if a target was found, joins the device to the network with PAN ID 0xABCD on channel 26 and sets the network key to 0xBAD1CECAFEFEED8BEEFD00DEB00BFA11.