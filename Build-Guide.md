This wiki page contain all information about build, bom's and etc.

Please read this page with particular attention!

## PCB BOM

| Name            | Qty | Package  | Value       | Aliexpress                                                      |
| --------------- | --- | -------- | ----------- | --------------------------------------------------------------- |
| Holyiot         | 2   | SMD      | YJ-18010    | [6.58$ / 1](https://aliexpress.com/item/32868002366.html)       |
| Diode           | 58  | SOD-123  | 1N5819      | [0.99$ / 100](https://www.aliexpress.com/item/32849879904.html) |
| Resistor        | 2   | SMD 0603 | 100k        | [0.48$ / 100](https://aliexpress.com/item/32847135098.html)     |
| Resistor        | 4   | SMD 0603 | 5.1k        | [0.48$ / 100](https://aliexpress.com/item/32847135098.html)     |
| P-MOSFET        | 2   | SOT-23   | AO3407      | [1.15$ / 50](https://www.aliexpress.com/item/32491247912.html)  |
| VCC Regulator   | 2   | SOT-23-5 | XC6220      | [4.00$ / 30](https://aliexpress.ru/item/4000271612572.html)     |
| USB Connector   | 2   | SMD      | 1.6mm       | [1.17$ / 10](https://aliexpress.com/item/32998900371.html)      |
| Power Switch    | 2   | SMD      | MSK12C02    | [1.39$ / 50](https://aliexpress.com/item/32856542440.html)      |
| Reset Switch    | 2   | SMD      | 5.2x5.2x1.5 | [0.64$ / 50](https://aliexpress.ru/item/32989610390.html)       |
| Hotswap Sockets | 56  | SMD      | MX          | [3.40$ / 30](https://aliexpress.com/item/1005003166749340.html) |

* Holyiot module have several verison:
  * [Unshielded version;](https://aliexpress.ru/item/32868365660.html)
  * [Shielded version;](https://aliexpress.com/item/32868002366.html)
* Instead of XC6220 LDO you can use [AP2112K](https://aliexpress.com/item/32884059737.html), it's more cheapear, but have leaks around 55uA vs 8uA at XC6220. Using AP2112K will cause more self-discharge of the battery, although in the case of Jiran BLE Lite this is not so bad;
* Power switch also name as a PCM12, thats can help you to find them in other places;
* In current BOM i placed link for new colored Kailh hotswap sockets, they more cheaper for now moment, but you can use any Kailh footprint friendly sockets;

## Batteries

## Case

## References

* https://github.com/joric/nrfmicro/wiki/Components
