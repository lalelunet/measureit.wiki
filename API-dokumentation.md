# Api Documentation

To use the data from measureit in other applications there is a option to make requests that delivers data in JSON format. Some older options that are not ported to JSON already delivers a javascript object that is used in the graphs. They include a timestamp in JS milliseconds ( timestamp+000 ) and the data. DO NOT use them anymore. They are marked with (deprecated) and will be removed soon.

This documentation shows currently only the option to receive data. Currently I do not see a sense to describe the options to change / save settings.

The request URL is always http://YOUR-MEASUREIT-IP/php/measureit_functions.php

You had to send the parameter do with the wanted action. The action name is mostly practical. 

Format: measureit_functions.php?do=do_something

The sensors with ID > 10 are the clamps. Sensor 21 is Sensor 2 Clamp 1.

To receive settings data like usernames, passwords or api keys from a sensor the demo parameter at the beginning of the measureit_functions.php had to be false. Otherwise the values are always empty.

$demo = false; 

Changeable parameters are always marked. If you change a time period parameter to a higher value you had to make sure that there is no timeout from php. In the measureit Pi images the timeout is set to 30 seconds. 

## Available options

### Get usage data

  
**?do=sensor_history_week**

Parameter: 
   * &sensor=1 ( Changeable. Format numeric )
   * &timeframe=static
   * &unit=day
   * &unit_return=timeframe
   * &unit_value=8 ( Changeable. Format numeric )
   * &table=measure_watt_hourly
   * &arrange=false

Delivers hourly usage data sorted after the number of the last days defined in the unit_value parameter

**?do=sensor_history_year**

Parameter: 
   * &sensor=1 ( Changeable. Format numeric )
   * &timeframe=static
   * &unit=day
   * &unit_return=timeframe
   * &unit_value=365 ( Changeable. Format numeric )
   * &table=measure_watt_daily
   * &arrange=month

Delivers daily usage data grouped by year-month independent from the unit_return parameter that defined the number of days.


**?do=sensor_statistic**

Parameter:
   * &sensor_position=3 ( Changeable. Format numeric. There are many queries that delivers position settings )
   * &sensor=1 ( Changeable. Format numeric )
   * &table=measure_watt_hourly
   * &timeframe=position
   * &range_from=2012-08-26 ( Changeable. Format string [ YYYY-MM-DD ] )
   * &order=hour_id
   * &turn=desc ( Changeable. Format string [ desc | asc ]  )

Delivers usage and costs data from a defined position sort by year, month, day. The rage can be defined with the range_from parameter.

**?do=sensor_detail_statistic**

Parameter:
   * &sensor=1 ( Changeable. Format numeric )

Delivers usage data from the last 12 months based on day and hour usage. The usage data is delivered in 4 parts. Usage per day. Usage per day separated per month. Usage data per hour. Usage data per hour separated by month

**?do=summary_sensor (deprecated)**

Parameter:
   * &sensor=2 ( Changeable. Format numeric )
   * &timeframe=select ( Changeable. Format string [ select | range ] )
   * &unit=DAY
   * &unit_return=timeframe
   * &table=measure_watt_hourly ( Changeable. Format string [ measure_watt_daily | measure_watt_hourly | measure_tmpr_hourly ] )
   * &select=2014-2-21 ( Changeable. Format string [ YYYY-MM-DD | time ] )
   * &range_from=false ( Changeable. Format string [ YYYY-MM-DD_0 | false ] )
   * &range_to=false ( Changeable. Format string [ YYYY-MM-DD_0 | false ] )

Delivers a JS object  with the usage from the selected day in hours defined by the select parameter.

**?do=summary_sensor (deprecated)**

Parameter:
   * &sensor=2 ( Changeable. Format numeric )
   * &timeframe=select ( Changeable. Format string [ select | range ] )
   * &unit=DAY
   * &unit_return=timeframe
   * &table=measure_watt_daily ( Changeable. Format string [ measure_watt_daily | measure_watt_hourly | measure_tmpr_hourly ] )
   * &select=time ( Changeable. Format string [ YYYY-MM-DD | time ] )
   * &range_from=false ( Changeable. Format string [ YYYY-MM-DD_0 | false ] )
   * &range_to=2014-01-31_0 ( Changeable. Format string [ YYYY-MM-DD_0 | false ] )

Delivers a JS object  with the usage from the selected range in days defined by the range_from and the range_to parameter.

**?do=summary_sensor (deprecated)**

Parameter:
   * &sensor=2 ( Changeable. Format numeric )
   * &timeframe=select ( Changeable. Format string [ select | range ] )
   * &unit=DAY
   * &unit_return=timeframe
   * &table=measure_tmpr_hourly ( Changeable. Format string [ measure_watt_daily | measure_watt_hourly | measure_tmpr_hourly ] )
   * &select=2014-2-21 ( Changeable. Format string [ YYYY-MM-DD | time ] )
   * &range_from=false ( Changeable. Format string [ YYYY-MM-DD_0 | false ] )
   * &range_to=false ( Changeable. Format string [ YYYY-MM-DD_0 | false ] )

Delivers a JS object  with the temperature data from the selected day in hours defined by the select parameter.


### Get settings data

**?do=global_settings_get**

Delivers the global system settings for all sensors

**?do=summary_start**

Delivers sensor data like id, description, current usage, usage from predefined time ranges. 

**?do=sensor_prices_get**

Parameter:
   * &sensor=2 ( Changeable. Format numeric )

Delivers the defined prices with defined price ranges from the chosen sensor

**?do=sensor_notifications_get**

Parameter:
   * &sensor=2 ( Changeable. Format numeric )

Delivers the existing notifications from the selected sensor. 