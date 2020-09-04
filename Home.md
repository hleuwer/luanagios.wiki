# Examples for check_weather.lua
Here a couple of examples for the module check_weather.lua.
You have to have your own APPID from openweathermap in order to run these examples.

### Get current temperature in Rome - German language
```
$ lua check_weather.lua -L de -l "Paris"   -m current  -o temp -v -P INSERT_YOUR_APPID_HERE -f hourly -f daily
Coordinates of "Paris"
  lattitude: 48,85
  longitude: 2,35
Weather:
  description: "Klarer Himmel"
  temperature: 25,39 °C
  feels like : 24,65 °C
  pressure   : 1020 hPa
  humidity   : 64 %
  wind       : 5,1 m/s at 340 deg
Times::
  date & time: Freitag 04.September 2020 20:16:52
  sunrise    : 07:12:13
  sunset     : 20:27:16
OK - Weather in Paris: Klarer Himmel, temperature 25,4 °C|temp=25,4 °C
```
### Get current weather in Rome - English language
```
lua check_weather.lua -L de -l "Paris"   -m current  -o all -v -P `cat myappid.txt` 
Coordinates of "Paris"
  lattitude: 48,85
  longitude: 2,35
Weather:
  description: "Klarer Himmel"
  temperature: 25,39 °C
  feels like : 24,65 °C
  pressure   : 1020 hPa
  humidity   : 64 %
  wind       : 5,1 m/s at 340 deg
Times::
  date & time: Freitag 04.September 2020 20:16:52
  sunrise    : 07:12:13
  sunset     : 20:27:16
OK - Weather in Paris: Klarer Himmel, temperature 25,4 °C|lat=48,85|lon=2,35|temp=25,4 °C|feels like=24,6 °C|pressure=1020 hPa|humidity=64 %|wind=5,1 m/s at 340 deg
```
### Get a daily forecast for Rom and return temperature forecast for 2nd day (sample) - English language
```
ua check_weather.lua -L en -l "Paris"   -m forecast  -o all -v -P `cat myappid.txt` -f daily -s 2
Coordinates of "Paris"
  lattitude: 48.85
  longitude: 2.35
Daily forecast
  05.09.2020: sun rise: 07:13 set: 20:25 temp day: 19.7 night: 14.7 humidity: 53 % wind: 3.6 m/s at 316 deg broken clouds
  06.09.2020: sun rise: 07:15 set: 20:23 temp day: 19.2 night: 14.6 humidity: 42 % wind: 2.3 m/s at 325 deg light rain
  07.09.2020: sun rise: 07:16 set: 20:20 temp day: 21.7 night: 16.4 humidity: 35 % wind: 1.8 m/s at 16 deg scattered clouds
  08.09.2020: sun rise: 07:17 set: 20:18 temp day: 23.9 night: 17.6 humidity: 34 % wind: 1.3 m/s at 320 deg clear sky
  09.09.2020: sun rise: 07:19 set: 20:16 temp day: 21.9 night: 16.7 humidity: 63 % wind: 2.3 m/s at 313 deg light rain
  10.09.2020: sun rise: 07:20 set: 20:14 temp day: 18.1 night: 12.9 humidity: 43 % wind: 3.4 m/s at 347 deg broken clouds
  11.09.2020: sun rise: 07:22 set: 20:12 temp day: 20.7 night: 16.4 humidity: 28 % wind: 1.7 m/s at 95 deg clear sky
OK - Weather daily forecast in Paris: light rain|temp=19.2 °C|date=06.09.2020
```
### Get a hourly history for Rom and return temperature for 2nd sample - Entlish language
```
lua check_weather.lua -L en -l "Paris"   -m history  -o all -v -P `cat myappid.txt` -f hourly  -s 2
Coordinates of "Paris"
  lattitude: 48.85
  longitude: 2.35
Hourly history
  04.09.2020 03:00: temperature: 19.3 feels like: 19.1 wind: 2.1 m/s at 270 deg scattered clouds
  04.09.2020 04:00: temperature: 18.4 feels like: 17.9 wind: 2.1 m/s at 260 deg scattered clouds
  04.09.2020 05:00: temperature: 17.6 feels like: 16.9 wind: 2.6 m/s at 250 deg scattered clouds
  04.09.2020 06:00: temperature: 17.2 feels like: 17.1 wind: 1.5 m/s at 280 deg few clouds
  04.09.2020 07:00: temperature: 16.9 feels like: 16.6 wind: 2.1 m/s at 260 deg few clouds
  04.09.2020 08:00: temperature: 17.0 feels like: 17.2 wind: 1.5 m/s at 260 deg few clouds
  04.09.2020 09:00: temperature: 18.4 feels like: 18.2 wind: 2.1 m/s at 260 deg broken clouds
  04.09.2020 10:00: temperature: 20.9 feels like: 21.7 wind: 1.0 m/s at 0 deg scattered clouds
  04.09.2020 11:00: temperature: 23.0 feels like: 23.4 wind: 2.1 m/s at 230 deg scattered clouds
  04.09.2020 12:00: temperature: 24.4 feels like: 23.7 wind: 2.6 m/s at 250 deg scattered clouds
  04.09.2020 13:00: temperature: 25.8 feels like: 24.1 wind: 3.1 m/s at 210 deg few clouds
  04.09.2020 14:00: temperature: 26.9 feels like: 26.0 wind: 2.1 m/s at 220 deg scattered clouds
  04.09.2020 15:00: temperature: 27.9 feels like: 25.4 wind: 3.6 m/s at 260 deg clear sky
  04.09.2020 16:00: temperature: 28.9 feels like: 25.9 wind: 4.1 m/s at 260 deg clear sky
  04.09.2020 17:00: temperature: 28.9 feels like: 25.8 wind: 3.6 m/s at 270 deg clear sky
  04.09.2020 18:00: temperature: 28.6 feels like: 25.4 wind: 3.6 m/s at 260 deg clear sky
  04.09.2020 19:00: temperature: 27.1 feels like: 25.5 wind: 3.6 m/s at 310 deg clear sky
  04.09.2020 20:00: temperature: 24.6 feels like: 23.5 wind: 5.1 m/s at 340 deg clear sky
OK - Weather hourly history in Paris: scattered clouds|temp=18.4 °C|date=04.09.2020 04:00
```

