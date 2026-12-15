# Presence Simulation Plugin

This plugin makes it easy to simulate a credible presence in the home when you're away (with random times and durations for events)

You can find [here](https://blog.jeedom.com/4266-simulation-de-presence/) an article showing an example of how to configure the plugin

# Plugin Configuration

Nothing special here—just install and activate the plugin

# Configuring Simulations

In the first tab, you'll find all the settings for your equipment:

- Device name: Name of your Simulation device,
- Parent object: specifies the parent object to which the device belongs,
- Activate: turns your device active,
- Visible: Makes your device visible on the dashboard.

Next, there are two other settings you need to configure:

- The latitude and longitude of your home, which allows the plugin to calculate sunrise and sunset times locally

In the second tab, you'll find the simulation settings:

- They have names (to make them easier to find)
- a launch condition; if the condition is false, the simulation will not run (if you leave this blank, the configuration will run automatically). This condition is evaluated when the simulation is launched (not at the time of programming)
- Input actions: occur when the simulation is launched
- Output actions (optional): are performed at the end of the simulation
- start times and durations:
  - The start time can be set within a range (for example, between 6:30 p.m. and 7:30 p.m.; the plugin will select a random time each day within that range)
  - The start time can be based on sunrise (for example, from -20, for 20 minutes before, to 30, for 30 minutes after, or 6:00 and 30 min to have something start between 6:00 and 30 minutes after sunrise)
  - The start time can be based on sunset (for example, from -10, meaning 10 minutes before, to 15, meaning 15 minutes after)
- a duration or an end time
  - If it's a duration, simply set the minimum to 20 and the maximum to 40 for a random duration between 20 and 40 minutes.
  - For a fixed end time between 7:05 p.m. and 7:35 p.m., set 7:05 p.m. as the minimum and 7:35 p.m. as the maximum.
- Repetition: Allows you to repeat the start/end action X times over the period (note that the period must be longer than 2 minutes; for example, you cannot set 5 repetitions for a 5-minute simulation). Important: It is recommended that you do not set more than 5 repetitions; beyond that, the system may not execute them.

>**NOTE**
>
> The time format is hh:mm; for 12:30 p.m., enter 12:30

>**NOTE**
>
> You must fill in all the fields; otherwise, the plugin won't be able to calculate your simulation and will produce inaccurate results.

>**IMPORTANT**
>
> The plugin displays the estimated times from the simulation for the next period (if you have multiple periods, you'll only see the next one)

>**IMPORTANT**
>
> The plugin operates on 24-hour cycles from 12:00 a.m. to 11:59 p.m.; scheduling cannot take place during the current cycle. In short, any scheduling will therefore begin the next day.
