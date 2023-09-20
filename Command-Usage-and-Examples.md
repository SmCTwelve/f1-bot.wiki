# Commands

All commands are implemented as Discord slash commands. Once the commands have synced with your Guild, they can be accessed with `/command-name`.

### **Parameters**

Some commands take parameters to refine the results, such as to filter to a specific driver. All `year` and `round` parameters are optional and if not specified will default to the most recent race. Commands which include lap data will not work for seasons before 2018.

- **`round`**: This can be the location, Grand Prix name or the round number in the season. A partial name will attempt to search for a matching event. E.g. "Silverstone", "British".

  > 🔧 _Try to be specific to prevent false matches; using the shorthand name "Spa" instead of "Spa-Francorchamps" will return a match for "Spain", so it's better to use the country name "Belgium" instead._

- **`driver`**: Can be the driver surname, 3-letter abbreviation or number.

- **`session`**: Choose an option from the Discord menu. For Sprint Weekends before 2023, "Sprint Shootout" is the equivalent of "Sprint Qualifying".

- **`lap`**: Lap number; omit this option to use fastest lap instead. 

E.g.

`/results` - defaults to latest race results

`/results 2023 Spain Qualifying` - specify all parameters

`/results FP1` - year and round default to latest

### **Result Availability**

Data is sourced from [Ergast API](https://ergast.com/mrd/) and official F1 timing data (through [FastF1](https://github.com/theOehrly/Fast-F1)) and is typically updated within a few hours of a session.

Ergast considers the _"last"_ round to be the last **complete** race weekend. Therefore, when using commands with the default `round` in the middle of a race weekend - e.g. to view qualifying results on a Saturday - the results will refer to the previous round. However, you can still specify the name or number of the `round` in question to get results for the current race weekend if they are available.

## Season

Championship and event schedule related commands.

> ### `/wdc [year]` 

View Driver Championship standings. 

> ### `/wcc [year]`

View Constructors Championship standings.

> ### `/grid [year]`

View all drivers and teams participating in the season.

> ### `/schedule`

Get the current season calendar from F1Calendar.

> ### `/next`

Info and countdown to the next race weekend.

> ### `/career <driver>`

Driver information and bio including total wins, poles, championships, teams driven, years active.

## Stats

Driver and session data.

> ### `/results [year] [round] [session]`

View results classification for the session. Defaults to latest race results with no parameters.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/results_Race_2023_11.png" height=300>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/results_Race_2023_11.png)

&nbsp;

> ### `/pitstops [year] [round] [filter] [driver]`

View pitstop data. By default this shows the fastest pitstop for each driver. Results can be refined by specifying a driver and/or filter. Data unavailable for seasons before 2018.

Filters:

- Ranked (default): Each driver's fastest stop, sorted by duration
- Best: Show only the fastest stop of the race or from the specified driver's stops
- Worst: As above, but for the slowest stop.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/pitstops_2023_11.png" height=300>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/pitstops_2023_11.png)

&nbsp;

> ### `/laptimes [year] [round] [tyre]`

View the fastest lap times for each driver in the race. Based on valid PB laps for each driver. Only seasons >=2018.

Select a `tyre` from the available choices to get the fastest laps on a specific compound.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/laptimes_2023_10.png" height=300>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/laptimes_2023_10.png)

&nbsp;

> ### `/sectors [year] [round] [tyre]`

View the fastest sector times and speed trap for each driver. Based on valid quick laps. Optionally filter by `tyre` compound using the menu selection if there is data available.

Only season >= 2018.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/sectors_tyre_2023_11.png" width=400>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/sectors_tyre_2023_11.png)

&nbsp;

> ### `/stints [year] [round] [driver]`

View race tyre stints and laps driven. Optionally refine results to a specific driver.

Only seasons >=2018.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/stints.png" width=300>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/stints.png)

&nbsp;

## Visualisations

Commands in this group are prefixed by `/plot <command>` and will output a Discord image file.

🔧 Telemetry data may take some time to process if results have not been cached.

> ### `/plot position [year] [round]`

Show a line plot of driver position changes during the race.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plot_pos-2023-11.png" height=300>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plot_pos-2023-11.png)

&nbsp;

> ### `/plot stints [year] [round]`

Show the tyre stints for each driver as a stacked bar chart.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plot_stints-2023-10.png" height=300>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plot_stints-2023-10.png)

&nbsp;

> ### `/plot fastestlaps [year] [round] [session]`

Compare the delta of each driver's fastest lap as a bar chart.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_fastlap-Race-2023-12.png" height=300>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_fastlap-Race-2023-12.png)

&nbsp;

> ### `/plot track-speed <driver> [year] [round]`

A circuit outline mapped to the driver speed over the lap. Driver is _required_.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plot_trackspeed-ALO-2023-12.png" height=300>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plot_trackspeed-ALO-2023-12.png)

&nbsp;

> ### `/plot track-sectors <first> <second> [year] [round] [session] [lap]`

Compare minisector times between two drivers plotted on track.

Use the `lap` option to filter to a specific lap, or leave omitted to use the fastest lap (default). 

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_trksectors_2023_12.png" height=300>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_trksectors_2023_12.png)

&nbsp;

> ### `/plot telemetry <driver1> [driver2] [year] [round] [session] [lap]`

View telemetry graphs for Speed, Throttle, Brake, Gears, RPM and DRS for up to 2 drivers.

Use the `lap` option to filter to a specific lap, or leave omitted to use the fastest lap (default). 

At least 1 driver is required.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_telemetry_2023_12_LEC-PER.png" height=300>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_telemetry_2023_12_LEC-PER.png)

&nbsp;

> ### `/plot gains [year] [round]`

Show the number of positions gained or lost per driver during the race.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plot_poschange-2023-10.png" width=400>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plot_poschange-2023-10.png)

&nbsp;

> ### `/plot tyre-choice [year] [round] [session]`

View a pie chart showing distribution of tyre compounds in the session.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_tyrechoice-10-2023.png" height=300>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_tyrechoice-10-2023.png)

&nbsp;

> ### `/plot lap-compare <driver1> <driver2> [year] [round]`

Plot the lap time difference between two drivers accross all laps, excluding pitstops and slow laps.
Both `first` and `second` must be provided as a driver surname, code or number.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_comparelaps-LECHAM-2023-12.png" height=300>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_comparelaps-LECHAM-2023-12.png)

&nbsp;

> ### `/plot gap <driver1> <driver2> [year] [round] [session] [lap]`

Plot the `driver1` delta to `driver2` over a single lap in the session. 

Use the `lap` option to filter to a specific lap, or leave omitted to use the fastest lap (default). 

[<img src="https://i.imgur.com/upLPmJZ.png" width=500>](https://i.imgur.com/upLPmJZ.png)

&nbsp;

> ### `/plot avg-lap-delta [year] [round]`

View lap time difference for each driver to the overall session average time.

[<img src="https://i.imgur.com/paKdmlc.png" height=300>](https://i.imgur.com/paKdmlc.png)

&nbsp;

> ### `/plot lap-distribution [year] [round]`

Plot a violin plot and swarm plot showing the distributions of lap times and tyre compound.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_lapdist-2023-8.png" width=400>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_lapdist-2023-8.png)

&nbsp;

> ### `/plot tyre-performance [year] [round]`

View a line graph comparing the average performance of each tyre compound over the life of the tyre.

Data is based on quick laps with a threshold of 105%. This means that some compounds may not appear on the graph even if they were used in the race because the times were too slow. Additionally, track conditions, incidents and weather will influence the accuracy of the tyre life metrics.

[<img src="https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_tyreperf-2023-12.png" width=400>](https://raw.githubusercontent.com/SmCTwelve/f1-bot/d756fc5305a81d2d3c2616647169124479f0a10e/assets/docs/examples/plt_tyreperf-2023-12.png)

&nbsp;

## Admin and Info

> ### `/info`

Bot status information including API connection health and latency.

> ### `/admin disable-cache [minutes]`

Admin-restricted. 

Temporarily bypass the bot cache for X minutes (default 5). This should rarely be neccessary, the cache is configured such that frequently changing data is refreshed more often. The cache will be automatically re-enabled after the timeout. 

> ### `/admin stop`

Owner-restricted. Shuts down the bot. 