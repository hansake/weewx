[![Python >=3.7](https://img.shields.io/badge/python-%3E%3D3.7-blue.svg)](https://www.python.org/downloads/)
![CI workflow](https://github.com/weewx/weewx/actions/workflows/ci.yaml/badge.svg)
[![Poetry](https://img.shields.io/endpoint?url=https://python-poetry.org/badge/v0.json)](https://python-poetry.org/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)



# [WeeWX](https://www.weewx.com)
*Open source software for your weather station*

## My modifications to WeeWx

### Modifications for Cotech weather station 36-7959 from Clas Ohlson
[Trådlös väderstation med USB Cotech | Clas Ohlson](https://www.clasohlson.com/se/Tr%C3%A5dl%C3%B6s-v%C3%A4derstation-med-USB-Cotech/p/36-7959)

These modifications works also with Luxorparts weather station 49300 from Kjell & Company
[Luxorparts Trådlös Väderstation - Väderstationer med vindmätare | Kjell &amp; Company](https://www.kjell.com/se/produkter/hem-fritid/vaderstationer/vaderstationer-med-vindmatare/luxorparts-tradlos-vaderstation-p49300)

Using the WeeWx SDR integration and a RTL-SDR receiver dongle (v3) to connect the weather station to WeeWx.
[Köp RTL-SDR receiver dongle (v3) till rätt pris @ Electrokit](https://www.electrokit.com/produkt/rtl-sdr-receiver-dongle-v3/)

The driver for the  RTL-SDR receiver dongle is RTL_433 from [merbanan/rtl_433: Program to decode radio transmissions from devices on the ISM bands (and other frequencies)](https://github.com/merbanan/rtl_433)

May be installed with: sudo apt install rtl-433.

The SDR integration is from: [matthewwall/weewx-sdr: weewx driver for software-defined radio](https://github.com/matthewwall/weewx-sdr/) and modified for the Cotech weather station.

Install WeeWx as described in [WeeWX: Installation using setup.py](http://weewx.com/docs.html/latest/setup.htm)
download of the tar.gz file is not needed if this repository is cloned.

The configuration should be edited to include the values from the driver.
Note that the value .31. seems to change each time the battery is replaced in
the weather station.

```
$ sudo nano weewx.conf
...
##############################################################################

[SDR]
    # This section is for the software-defined radio driver.
    
    # The driver to use
    driver = weewx.drivers.sdr
    cmd = rtl_433 -R 153 -C si -M utc -F json
    [[sensor_map]]
        rain_total = rain_total.*.Cotech367959Packet
        windGust = wind_gust.*.Cotech367959Packet
        windSpeed = wind_speed.*.Cotech367959Packet
        windDir = wind_dir.*.Cotech367959Packet
        outHumidity = humidity.*.Cotech367959Packet
        outTemp = temperature.*.Cotech367959Packet
        outBatteryStatus = battery.*.Cotech367959Packet

##############################################################################
```
To find out the value corresponding to .31. this command may be given:
```
$ sudo PYTHONPATH=bin python3 bin/weewx/drivers/sdr.py --cmd="rtl_433 -R 153 -C si -M utc -F json"
```
### Export weather data from WeeWx to Home Assistant

Enable the Seasons skin is in weewx.conf:
```
$ cat /home/weewx/weewx.conf
...
    [[SeasonsReport]]
        # The SeasonsReport uses the 'Seasons' skin, which contains the
        # images, templates and plots for the report.
        skin = Seasons
        enable = true
...
```
Create new template for JSON report: 
```
$ sudo nano /home/weewx/skins/Seasons/current.json.tmpl
...
#encoding UTF-8
{
  "time":"$current.dateTime",
  "stats": {
    "current": {
      "outTemp":"$current.outTemp.format(add_label=False)",
      "windchill":"$current.windchill.format(add_label=False)",
      "heatIndex":"$current.heatindex.format(add_label=False)",
      "dewpoint":"$current.dewpoint.format(add_label=False)",
      "humidity":"$current.outHumidity.format(add_label=False)",
      "windSpeed":"$current.windSpeed.format(add_label=False)",
      "windDir":"$current.windDir.format(add_label=False)",
      "windDirText":"$current.windDir.ordinal_compass",
      "windGust":"$current.windGust.format(add_label=False)",
      "windGustDir":"$current.windGustDir.format(add_label=False)",
      "rainRate":"$current.rainRate.format(add_label=False)",
      "outBatteryStatus":"$current.outBatteryStatus.format(format_string="%u", add_label=False)"
    },
    "sinceMidnight": {
      "rainSum":"$day.rain.sum.format(add_label=False)"
    }
  }
}
```

Include the JSON template in "skin.conf" after the RSS template: 
```
$ sudo nano /home/weewx/skins/Seasons/skin.conf
...
        [[[RSS]]]
            template = rss.xml.tmpl

        [[[json]]]
            template = current.json.tmpl
...
```
Restart WeeWx.

### Import weather data from WeeWx to Home Assistant


Add to configuration.yaml

```
# JSON data from WeeWx Weather Station
rest:
  - resource: http://<weewx IP address>/weewx/current.json
    scan_interval: 60
    headers:
      User-Agent: WeeWx
      Content-Type: application/json
    sensor:
    - name: WeeWx outTemp
      unique_id: weewx_outtemp
      value_template: "{{ value_json.stats.current.outTemp }}"
      device_class: temperature
      unit_of_measurement: "°C"
    - name: WeeWx windchill
      unique_id: weewx_windchill
      value_template: "{{ value_json.stats.current.windchill }}"
      device_class: temperature
      unit_of_measurement: "°C"
    - name: WeeWx heatIndex
      unique_id: weewx_heatindex
      value_template: "{{ value_json.stats.current.heatIndex }}"
      device_class: temperature
      unit_of_measurement: "°C"
    - name: WeeWx dewpoint
      unique_id: weewx_dewpoint
      value_template: "{{ value_json.stats.current.dewpoint }}"
      device_class: temperature
      unit_of_measurement: "°C"
    - name: WeeWx humidity
      unique_id: weewx_humidity
      value_template: "{{ value_json.stats.current.humidity }}"
      device_class: humidity
      unit_of_measurement: "%"
    - name: WeeWx windSpeed
      unique_id: weewx_windspeed
      value_template: "{{ value_json.stats.current.windSpeed }}"
      device_class: wind_speedImport weather data from WeeWx to Home Assistant
      unit_of_measurement: "m/s"
    - name: WeeWx windDir
      unique_id: weewx_winddir
      value_template: "{{ value_json.stats.current.windDir }}"
      unit_of_measurement: "°"
    - name: WeeWx windDirText
      unique_id: weewx_winddirtext
      value_template: "{{ value_json.stats.current.windDirText }}"
    - name: WeeWx windGust
      unique_id: weewx_windgust
      value_template: "{{ value_json.stats.current.windGust }}"
      device_class: wind_speed
      unit_of_measurement: "m/s"
    - name: WeeWx windGustDir
      unique_id: weewx_windgustdir
      value_template: "{{ value_json.stats.current.windGustDir }}"
      unit_of_measurement: "°"
    - name: WeeWx rainRate
      unique_id: weewx_rainrate
      value_template: "{{ value_json.stats.current.rainRate }}"
      unit_of_measurement: "mm/h"
    - name: WeeWx rainSum
      unique_id: weewx_rainSum
      value_template: "{{ value_json.stats.sinceMidnight.rainSum }}"
      unit_of_measurement: "mm"
    binary_sensor:
    - name: WeeWx outBattery
      unique_id: weewx_outbattery
      value_template: "{{ value_json.stats.current.outBatteryStatus }}"
      device_class: battery
```

## Description

The WeeWX weather system is written in Python and runs on Linux, MacOSX,
Solaris, and *BSD.  It runs exceptionally well on a Raspberry Pi.  It collects
data from many different types of weather stations and sensors, then generates
plots, HTML pages, and monthly and yearly summary reports. It can push plots,
pages, and reports to a web server, as well as upload weather-related data to 
many online weather services.  Thousands of users worldwide!

The WeeWX website has [examples](https://weewx.com/showcase.html) of
websites generated by WeeWX, and a [map](https://weewx.com/stations.html) of
stations using WeeWX.

The [hardware list](https://www.weewx.com/hardware.html) for a complete
list of supported stations, and pictures to help identify your hardware!
The [hardware comparison](https://www.weewx.com/hwcmp.html) has specifications
for many different types of hardware, including some not yet supported by
WeeWX.

## Features

* Robust and hard-to-crash
* Designed with the enthusiast in mind
* Simple internal design that is easily extended (Python skills recommended)
* Large ecosystem of 3rd party extensions
* Internationalized language support
* Localized date/time support
* Support for US and metric units
* Support for multiple skins
* Support for sqlite and MySQL
* Extensive almanac information
* Uploads to your website via FTP, FTPS, or rsync
* Uploads to online weather services
* Requires Python 3.7 or greater

Support for many online weather services, including:

* The Weather Underground
* CWOP
* PWSweather
* WOW
* WOW-BE
* AWEKAS
* Windy
* Open Weathermap
* WeatherBug
* Weather Cloud
* Wetter
* Windfinder

Support for many data publishing and aggregation services, including:

* MQTT
* InfluxDB

Support for many types of hardware including, but not limited to:

* Davis Vantage Pro, Pro2, Vue, Envoy;
* Oregon Scientific WMR100, WMR300, WMR9x8, and other variants;
* Oregon Scientific LW300/LW301/LW302;
* Fine Offset WH10xx, WH20xx, and WH30xx series (including Ambient, Elecsa, Maplin, Tycon, Watson, and others);
* Fine Offset WH23xx, WH4000 (including Tycon TP2700, MiSol WH2310);
* Fine Offset WH2600, HP1000 (including Ambient Observer, Aercus WeatherSleuth, XC0422);
* Fine Offset GW1000, GW1100, GW2000 (including Ecowitt)
* LaCrosse WS-23XX and WS-28XX (including TFA);
* LaCrosse GW1000U bridge;
* Hideki TE923, TE831, TE838, DV928 (including TFA, Cresta, Honeywell, and others);
* PeetBros Ultimeter;
* RainWise CC3000 and MKIII;
* AcuRite 5-in-1 via USB console or bridge;
* AcuRite Atlas;
* Argent Data Systems WS1;
* KlimaLogg Pro;
* New Mountain;
* AirMar 150WX;
* Texas Weather Instruments;
* Dyacon;
* Meteostick;
* Ventus W820;
* Si1000 radio receiver;
* Software Defined Radio (SDR);
* One-wire (including Inspeed, ADS, AAG, Hobby-Boards).

## Install

[https://weewx.com/docs/quickstarts.html](https://weewx.com/docs/quickstarts.html)

## Download

For current and previous releases:

[https://weewx.com/downloads](https://weewx.com/downloads)

## Code

The code lives in a git repository:

[https://github.com/weewx/weewx](https://github.com/weewx/weewx)

If you wish to contribute to the project, please read the following:
* [Notes for WeeWX developers](https://weewx.com/docs/latest/devnotes/) - detailed programming patterns and examples
* [CONTRIBUTING.txt](CONTRIBUTING.txt) - basic information about the tools and processes for contributing code and documentation
* [PACKAGING.txt](PACKAGING.txt) - details about the process of creating packages and releases

## Documentation and Support

Guides for installation, upgrading, and customization:

[https://weewx.com/docs/](https://weewx.com/docs/)

The wiki includes user-contributed extensions and suggestions:

[https://github.com/weewx/weewx/wiki](https://github.com/weewx/weewx/wiki)

Community support can be found at:

[https://groups.google.com/group/weewx-user](https://groups.google.com/group/weewx-user)

## Licensing

WeeWX is licensed under the GNU Public License v3.

## Copyright

© 2009-2025 Thomas Keffer, Matthew Wall, and Gary Roderick
