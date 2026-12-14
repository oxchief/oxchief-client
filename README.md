![OxChief Experimental Image](docs/images/oxchief-experimental.png "OxChief Experimental")

Robot client for [OxChief](https://oxchief.com/) experimental autopilot platform for mowers.

Supports Bad Boy Rambler, Maverick and Maverick HD (model year 2023+). Hardware: [Alpha servo kit](https://shop.oxchief.com/products/oxchief-alpha-bolt-on-servo-assembly) · Just want remote control? [RC kit](https://shop.oxchief.com/products/oxchief-rc)

> :warning: **WARNING**: OxChief hardware and software are experimental retrofit controls for heavy mowers with spinning blades, and any radio, autopilot or software you use with them is experimental too. Used with a mower, they can seriously injure or kill people and animals and damage or destroy property, and nothing in them can be relied on to prevent that. Before the first run you must fit a way to shut off the engine and blades from a distance that does not depend on any OxChief hardware or software. None is included. Test it before every run, and do not run if it fails. You must keep the mower in your direct sight and within range of that shut-off for as long as the engine runs, stay out of its path, and never leave it unattended or run it from indoors or by camera alone. Keep everyone but the operator, and all pets and livestock, at least 30 m (100 ft) from the running mower, and stop the mower before anyone comes near. Nobody rides while it is under remote or autopilot control. Read the full [Safety Notice and Conditions of Use](https://shop.oxchief.com/pages/safety-notice) before you buy or install.

## Motivation
Everyone should own at least one autonomous zero-turn mower. OxChief's mission is to make your mower autonomous with 10x less effort.

## Overview -- 50,000 feet

In 2015 when we began working on the autonomous mowing problem, when you mentioned that one day every mower would have autopilot, you were usually met with skepticism. A decade later, little skepticism remains, but often an opposite reaction: "what has taken so long?"

In 2019 we [gave an overview](https://deepsouthrobotics.com/2019/08/23/anatomy-of-a-huge-self-driving-mower/) of how to install an autopilot on a commercial zero-turn mower. After writing the article, it was clear that there were still too many hurdles to quickly get autopilot on a mower. These include:
1. Intuitive mowing control
2. Simple path planning
3. Legit servo solution
4. Robust obstacle detection
5. Clear detailed instructions

OxChief is the product of a decade's work to solve this problem. We define a specific set of [hardware](https://shop.oxchief.com)/[software](https://oxchief.com) components for a limited set of mowers (i.e. Bad Boy [Maverick HD](https://badboycountry.com/mowers/maverick-hd) and [Maverick](https://badboycountry.com/mowers/maverick)) so that anyone running OxChief will have repeatable results.

Follow this guide to build an experimental autopilot for your zero-turn mower. Fit your independent remote shut-off before the first run, and test it before every run.

## Overview -- 5,000 feet

### Intuitive Mowing Control
Autonomous mowing should be absurdly simple. The goal is this: you click Start and your mower drives the whole pattern while you watch it from where you can see it, with your independent shut-off in hand. Of course, it takes a fair bit of engineering to get to that utopia. OxChief provides intuitive software that makes autonomus mowing this simple.

### Simple Path Planing
We should be able to easily define our mowing mission. We want to plan a large field as one route instead of many small ones. OxChief makes defining (and updating) your mower's path super easy.

### Legit Servo Solution
We strongly believe that the factory control levers on an autonomous zero-turn mower should retain their original function. In other words, the left and right control arms should continue to control the left and right wheels as you would expect. With servo power on, the servos can move and hold the levers with force, and you may not be able to overpower them. Shut off the engine and turn servo power off before you walk up to the mower or work on it, and leave servo power off while you drive by hand. This means that the servos used to control the robot should actuate the control arms back and forth. These servos should be robust and easily adjustable to get the steering precisely right. We're happy to offer an in-house designed & fabricated [servo assembly](https://shop.oxchief.com/products/oxchief-alpha-bolt-on-servo-assembly) that's engineered specifically for your Bad Boy Maverick HD mower running OxChief.

### Obstacle Sensing (optional)
OxChief kits include no obstacle sensor; the depth camera is a separate, experimental add-on, and you must not rely on it to see or stop for a person, an animal or an object. An optional depth camera lets the autopilot slow and stop for some obstacles it sees. It is an aid only: it can miss people, animals, wires, holes and other objects, and it does not make the mower safe to leave or to run near people. OxChief offers an in-house designed & fabricated [obstacle sensor enclosure](https://shop.oxchief.com/products/oxchief-realsense-mount-for-bad-boy-maverick-hd) built for the Intel RealSense D435f camera that's designed to mount on the front of your Maverick HD in less than 15 minutes. On the software side we provide everything you need to set the RealSense camera up as an obstacle sensor for your robot.

### Clear Detailed Instructions
Since your mower was not shipped with autopilot, we'll need to grab a few tools and connect a few wires to get it properly equipped. OxChief is obsessed with making the process of equipping your mower with autopilot as clear and straightforward as possible. 

## Getting Started
OxChief supports 1 mower platform: the Bad Boy [Maverick HD](https://badboycountry.com/mowers/maverick-hd) and [Maverick](https://badboycountry.com/mowers/maverick).

More than once I've wondered if some prescient engineer at Bad Boy built the Maverick HD with a notion of creating an ideal autopilot mower platform. The Maverick HD's autopilot friendly features include:

- ample conspicuous dead space beneath the seat platform allowing seamless install of autopilot electronics and servo linkage assembly
- 13 US gallon (about 49 L) fuel tank, so long jobs need fewer refuel stops
- ideal installation point up front for obstacle sensor

Additonally, the Bad Boy Maverick HD is priced so aggressively relative to other commercial mowers, that you can effectively purchase the mower, equip it with OxChief autopilot, and you still haven't spent the cash you'd have to lay down from a comparable commercial mower from several of the legacy zero-turn manufacturers.

Don't take our word for it -- find your local Bad Boy dealer and check out their mowers. 

Pay attention to the following, in particular:

- they're equipped with Hydro-Gear hydros (and Parker motors in the split systems)
- they've got all the familiar brand engines
- the mowing deck steel is absurdly thick 
- they roll Donaldson canister filters
- the suspension seat is first-class
- they're built like a tank

We've cut thousands of acres with other brands -- the Maverick HD's cut meets or exceeds most we've seen.

Once you've secured your mower, simply follow the installation guides below to equip your mower with OxChief autopilot:

1. Follow the [Electronics Box Setup](docs/ELECTRONICS_BOX_SETUP.md) guide to build your main autopilot electronics box.
2. Follow the [Mower Hardware Setup](docs/MOWER_HARDWARE_SETUP.md) to prep/wire up your mower for autopilot.
3. Follow the [Obstacle Detection Setup](docs/OBSTACLE_DETECTION_SETUP.md) guide to add obstacle detection to your mower.
4. Follow the [OxChief Mower Client Setup](docs/OXCHIEF_MOWER_CLIENT_SETUP.md) guide to set up the OxChief client on your mower.
5. Follow the [OxChief Base Station Setup](docs/OXCHIEF_BASE_STATION_SETUP.md) guide to set up your GNSS base station.
6. Follow the [OxChief Mowing Planner](docs/OXCHIEF_MOWING_PLANNER.md) guide to set up your first mowing plan.

Review the [OxChief Features](docs/OXCHIEF_FEATURES.md) guide for an overview of the OxChief UI's features.

Robot not showing up as **online**? See the [Troubleshooting guide](docs/TROUBLESHOOTING.md) -- it's almost always one small thing.

A dedicated OxChief community forum is coming soon. In the meantime, feel free to email us at [support@oxchief.com](mailto:support@oxchief.com) with any questions.
