This wiki page contain all information about build, bom's and etc.

Please read this page with particular attention!

## PCB BOM

| Name            | Qty | Package  | Value       | Aliexpress                                                      |
| --------------- | --- | -------- | ----------- | --------------------------------------------------------------- |
| Holyiot         | 2   | SMD      | YJ-18010    | [6.80$ / 1](https://aliexpress.ru/item/32868365660.html)        |
| Diode           | 58  | SOD-123  | 1N5819      | [0.99$ / 100](https://www.aliexpress.com/item/32849879904.html) |
| Resistor        | 2   | SMD 0603 | 100k        | [0.48$ / 100](https://aliexpress.com/item/32847135098.html)     |
| Resistor        | 4   | SMD 0603 | 5.1k        | [0.48$ / 100](https://aliexpress.com/item/32847135098.html)     |
| P-MOSFET        | 2   | SOT-23   | AO3407      | [1.15$ / 50](https://www.aliexpress.com/item/32491247912.html)  |
| VCC Regulator   | 2   | SOT-23-5 | AP2112K     | [0.82$ / 10](https://aliexpress.com/item/32884059737.html)      |
| USB Connector   | 2   | SMD      | 1.6mm       | [1.17$ / 10](https://aliexpress.com/item/32998900371.html)      |
| Power Switch    | 2   | SMD      | MSK12C02    | [1.39$ / 50](https://aliexpress.com/item/32856542440.html)      |
| Reset Switch    | 2   | SMD      | 5.2x5.2x1.5 | [0.64$ / 50](https://aliexpress.ru/item/32989610390.html)       |
| Hotswap Sockets | 56  | SMD      | MX          | [3.40$ / 30](https://aliexpress.com/item/1005003166749340.html) |
| Battery Holder  | 4   | THT      | 18650       | [1.49$ / 10](https://aliexpress.ru/item/4001056763718.html)     |

* Holyiot module have several verison:
  * [Unshielded version;](https://aliexpress.ru/item/32868365660.html)
  * [Shielded version;](https://aliexpress.com/item/32868002366.html)
* Instead of AP2112K VCC Regulator you can use [XC6220](https://aliexpress.ru/item/4000271612572.html). It's more expensive, but have leaks around 8uA vs 55uA at AP2112K. Using XC6220 will help save battery charge, but in the case of Jiran BLE Lite this not so important;
* Power switch also name as a PCM12, thats can help you to find them in other places;
* In current BOM i placed link for new colored Kailh **MX** hotswap sockets, they more cheaper for now moment, but you can use any Kailh **MX** footprint friendly sockets;

## Batteries

Jiran BLE Lite powered by 18650 rechargeable batteries. So you can pick **18650** battery with any capacity.

ZMK firmware has a [power profiler](https://zmk.dev/power-profiler) calculator that allows you to find out the operating time on a single battery charge for both halves.

<img src="https://i.imgur.com/bkRPatA.png"/>

### Charger

Jiran BLE Lite does not have a built-in battery charger, so you will need to buy an external charger. It can be any Li-ion charger.

Using an external charger is necessary for faster charging (and for a smaller number of components in the scheme, of course). TP4054/MCP73831 built-in chargers will be able to charge a 2500mAh battery in about 5 hours, while the external charger in 2 - 3 hours.

External Charger examples:
* [XTAR VC2S](https://aliexpress.com/item/4001106789507.html)
* [XTAR VC4S](https://aliexpress.com/item/33056703734.html)
* [Nitecore UMS4/UMS2](https://aliexpress.ru/item/32966860881.html)

### Discharge protection

**Please note that regular 18650 batteries do not have over discharge protection!**

Therefore, you have two options:

* Charge a regular 18650 battery every 5 months (depends on the battery capacity, use the ZMK power profiler for calculate timing);

* Use 18650 with discharge protection. Those batteries are about 5 mm longer and have a side wire (may be hidden);
  * [LiitoKala NCR18650B](https://aliexpress.com/item/32807032859.html)

### Wrap

Also, for a more aesthetic look, you can use a special wrap for batteries.

<img src="https://i.imgur.com/Ii46mne.png"/>

* https://aliexpress.com/item/33050930752.html

## Cases

Standard assembly assumes use of FR-4 case (made of the same material used for PCB production).

But you can assemble case with any other material, examples below.

### FR-4 Case

<img src="https://github.com/Ladniy/jiran-ble-lite/blob/main/images/case_fr-4/case_fr-4_opposite.png"/>

FR-4 case, as well as the PCB, have cutoffs for breaking off pinky-key.

| Part            | Size        | Length | Qty | Aliexpress                                                      |
| --------------- | ----------- | ------ | --- | --------------------------------------------------------------- |
| Standoffs       | M2          | 8mm    | 8   | [2.46$ / 10](https://aliexpress.com/item/1005001696530309.html) |
| Screws          | M2          | 6mm    | 16  | [1.14$ / 25](https://aliexpress.com/item/1005003106313122.html) |

<details>
    <summary>Explode View (GIF)</summary>

![FR-4 Case](https://github.com/Ladniy/jiran-ble-lite/blob/main/images/case_fr-4/explode_view.gif)

</details>

### Acrylic Case

<img src="https://github.com/Ladniy/jiran-ble-lite/blob/main/images/case_acrylic/case_acrylic_opposite.png"/>

| Part            | Size        | Length | Qty | Aliexpress                                                      |
| --------------- | ----------- | ------ | --- | --------------------------------------------------------------- |
| Standoffs       | M2          | 6mm    | 8   | [2.46$ / 10](https://aliexpress.com/item/1005001696530309.html) |
| Screws          | M2          | 5mm    | 16  | [1.14$ / 25](https://aliexpress.com/item/1005003106313122.html) |

<details>
    <summary>Explode View (GIF)</summary>

![Acrylic Case](https://github.com/Ladniy/jiran-ble-lite/blob/main/images/case_acrylic/explode_view.gif)

</details>

### Acrylic Pinkyless Case

<img src="https://github.com/Ladniy/jiran-ble-lite/blob/main/images/case_pinkyless_acrylic/case_pinkyless_acrylic_opposite.png"/>

| Part            | Size        | Length | Qty | Aliexpress                                                      |
| --------------- | ----------- | ------ | --- | --------------------------------------------------------------- |
| Standoffs       | M2          | 6mm    | 8   | [2.46$ / 10](https://aliexpress.com/item/1005001696530309.html) |
| Screws          | M2          | 5mm    | 16  | [1.14$ / 25](https://aliexpress.com/item/1005003106313122.html) |

<details>
    <summary>Explode View (GIF)</summary>

![Acrylic Pinkyless Case](https://github.com/Ladniy/jiran-ble-lite/blob/main/images/case_pinkyless_acrylic/explode_view.gif)

</details>

* Additional:
  * Bumpones as legs: [black](https://aliexpress.com/item/32912066603.html) or [clear](https://aliexpress.com/item/32680543746.html)

* **Important information!**
    * Acrylic plate should be 3mm thick or more (5mm max.), otherwise there is a possibility of damage.
    * In case you decide to make a custom case, consider length of standoffs, it depends on the thickness of the plate:
      * 1,5mm -- 8mm length;
      * 3mm -- 6mm length;
      * 5mm -- 4mm length;
    * Holes in PCB for standoffs have 4.4mm diameter, consider this too.

## References

* https://github.com/joric/nrfmicro/wiki/ A lot of helpful information;
