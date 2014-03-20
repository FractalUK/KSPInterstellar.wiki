* **62.5 cm Nozzle:** 0.11 t
* **1.25 m Nozzle:** 0.4 t
* **2.5 m Nozzle:** 1.5 t
* **3.75 m Nozzle:** 3 t
* **1.25 m Turbojet:** 0.4 t
* **2.5 m Turbojet:** 1.5 t

## Overview
Chemical-fueled rockets derive their thrust from a chemical reaction that produces heat and pressure inside the rocket nozzle. Instead of pumping fuel into the rocket nozzle like a typical chemical rocket, these rocket nozzles simply include a heat exchanger connected to a [[reactor|Reactors]]; they derive their thrust from the high temperature of the reactor.

As such, these rocket nozzles may produce almost innumerable combinations of thrust and specific impulse depending upon the reactor that they are connected to and the reaction mass you're using.  All sizes of thermal nozzle and turbojet function exactly the same, but they will suffer a large penalty if attached to the wrong-sized reactor.

**This part must be connected directly to a [[reactor|Reactors]] or Thermal Receiver in order to function**

### Thermal Rocket Nozzles
The ISP of a thermal rocket is dependent on the temperature of the reactor.  The hotter the reactor, the higher the ISP becomes.  The amount of thrust a nozzle provides is dependant on both the thermal power of the reactor / thermal receiver and the ISP.  The higher the thermal power, the more thrust it produces.  The higher the ISP, the less thrust it produces.  The exact relation is given by the equation `P=1/2 * F * ISP * G0`, where P is the power of the reactor/ thermal receiver, F is the thrust it provides, ISP is it's ISP, and G0 is the force of gravity at Earth's or Kerbin's surface (9.81 m/s^2).

The thermal rocket nozzle can switch between different propellants on the fly.  Each option provides different multipliers of thrust and ISP.  They all obey the same formula given above, with one exception.  The thrust of the LFO reaction is higher than normal due to the additional chemical reaction between the liquid fuel and oxidizer.
The available options are:
* Liquid fuel:  Baseline
* LFO: Much higher thrust due to the chemical reaction at the expense of a somewhat lower ISP.
* Kethane:  Higher thrust than liquid fuel, but less ISP.  Less thrust and ISP compared to LFO.
* [[LqdMethane]]:  Same as Kethane.
* [[Water]]: Higher thrust and lower ISP compared to Kethane or [[LqdMethane]].
* [[Ammonia]]: Slightly lower thrust and higher ISP compared to Kethane or [[LqdMethane]].

### Thermal Turbojets
The thermal turbojet operates on a similar principle to the thermal rocket.  However, instead of using an onboard reaction mass, it uses the atmosphere as propellant.  Since they do not combust anything, they will function on any planetary body that has an atmosphere, regardless of whether it has oxygen.  Thus, the thermal turbojet requires no fuel of it's own and can fly as long as the attached reactor has fuel, which can be several years in the case of a nuclear reactor.  They will automatically throttle themselves based on the amount of intake air you are getting, so unlike regular turbojets they will not flame out under most conditions.

Thermal turbojets use integrated turbomachinery in order to compress the incoming atmosphere.  This has the practical result of reducing the ISP but increasing the thrust.  This means that even though a nuclear thermal rocket has very low thrust, a nuclear thermal turbojet will have enough thrust to comfortably fly in-atmosphere.  The low ISP also means that the thermal turbojets do not function well at high altitudes, and thrust will drop off sharply as you run low on intake air.

The thermal turbojet can also be upgraded to a hybrid thermal rocket, at which point it is capable of toggling to an internal fuel source.  In this mode, it functions identically to a thermal rocket nozzle.  This makes it the thermal equivalent of a RAPIER engine and is ideal for spaceplanes.

## Chart
![Thermal Rocket Thrust/Isp](http://i.imgur.com/Sk6JrMS.png)

_To modify for LFO - multiply thrust by 3.7 and multiply Isp by 0.6_

_To modify for Kethane or [[LqdMethane]] - multiply thrust by 1.79 and multiply Isp by 0.56_

_To modify for [[Water]] - multiply thrust by 2.13 and multiply Isp by 0.47_

_To modify for [[Ammonia]] - multiply thrust by 1.59 and multiply Isp by 0.63_