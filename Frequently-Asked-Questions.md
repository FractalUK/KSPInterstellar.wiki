1. [[Will the science lab generate research when my ship isn't the active vessel?|Frequently-Asked-Questions#Will-the-science-lab-generate-research-when-my-ship-isnt-the-active-vessel]]
1. [[Will my ship continue collect/produce antimatter while my collector/science lab isn't on the active vessel?|Frequently-Asked-Questions#Will-my-ship-continue-collect/produce-antimatter-while-my-collector/science-lab-isnt-on-the-active-vessel?]]
1. [[I can't seem to connect the side node of the ISRU refinery to anything in the VAB even with part clipping enabled. Am I doing something wrong?|Frequently-Asked-Questions#I-cant-seem-to-connect-the-side-node-of-the-ISRU-refinery-to-anything-in-the-VAB-even-with-part-clipping-enabled-Am-I-doing something wrong]]
1. [[I'd like to test out some ships without worrying about dissipating WasteHeat, how do I do this?|Frequently-Asked-Questions#Id-like-to-test-out-some-ships-without-worrying-about-dissipating-WasteHeat-how-do-I-do-this]]
1. [[My fusion reactors won't start, what do I do?|Frequently-Asked-Questions#My-fusion-reactors-wont-start-what-do-I-do]]
1. [[I have a refinery on the Mun and I'm trying to refuel my Aluminium Hybrid Rocket but I'm not getting any Oxidiser, why is this?|Frequently-Asked-Questions#I-have-a-refinery-on-the-Mun-and-Im-trying-to-refuel-my-Aluminium-Hybrid-Rocket-but-Im-not-getting-any-Oxidiser-why-is-this]]
1. [[I've built a thermal rocket with a reactor on the launchpad but I'm not getting anywhere near the thrust it says in the table, why is this?|Frequently-Asked-Questions#Ive-built-a-thermal-rocket-with-a-reactor-on-the-launchpad-but-Im-not-getting-anywhere-near-the-thrust-it-says-in-the-table-why-is-this]]
1. [[How do I upgrade components?|Frequently-Asked-Questions#How-do-I-upgrade-components]]
1. [[How do you switch fuels in the nuclear reactor?|Frequently-Asked-Questions#!How-do-you-switch-fuels-in-the-nuclear-reactor]]

## Will the science lab generate research when my ship isn't the active vessel?

Yes it will.  In order to receive the science from your labs, you will need to switch back to the science lab after you have been using other vessels, at this point you will see a message on screen which will tell you how much science has been added to the R&D centre.

## Will my ship continue collect/produce antimatter while my collector/science lab isn't on the active vessel?

Yes it will.

## I can't seem to connect the side node of the ISRU refinery to anything in the VAB even with part clipping enabled.  Am I doing something wrong?

No, unfortunately this is a problem with the base game.  It is the same issue that prevents the stock 6-way hub part from being attached in certain orientations.  In both cases it is only possible to attach the part to another part along one axis, e.g. top-bottom, rather than, for example, top and right.

It is, however, possible once you have placed the part to attach other things to it via the side node.

You can swap which node is available by swapping the order of the "node_stack_right = " and "node_stack_bottom =" lines in the part.cfg file found in GameData/WarpPlugin/Parts/Utility/Refinery

## I'd like to test out some ships without worrying about dissipating WasteHeat, how do I do this?

In the GameData/WarpPlugin folder you will find a file called WarpPluginSettings.cfg, in this file you will see the line "ThermalMechanicsDisabled = False" change this to "ThermalMechanicsDisabled = True", save the file and reload KSP.

## My fusion reactors won't start, what do I do?

Fusion reactors require a continuous supply of electricity in order to contiue to function, this is required to heat the plasma to the high temperatures needed for initiation of a fusion reaction.  Adding a microwave transceiver or a small fission reactor to your ship is a good way of getting the power.

## I have a refinery on the Mun and I'm trying to refuel my Aluminium Hybrid Rocket but I'm not getting any Oxidiser, why is this?

Oxidiser requires fuel crossfeed capable components or fuel lines in order to be transferred between parts.  Fuel lines from refineries need to go in the opposite direction to what you expect - i.e. from the hybrid rocket to the refinery.

## I've built a thermal rocket with a reactor on the launchpad but I'm not getting anywhere near the thrust it says in the table, why is this?

In the base KSP game, rockets have specific impulses that vary between a sea level and vacuum rating, however the thrust of base game KSP engines is fixed.  That means fuel needs to be pumped into the engine faster on the ground compared to in space.  That isn't terribly realistic, real rocket engines pump fuel at the same rate, they simply have to deal with lower thrust on the ground and that is the way that the thermal rocket works as well.

Once in space and even in the upper atmosphere, you will see much improved thrust.

## How do I upgrade components?

When you research the appropriate technology in the R&D center (see [[Home#technology]]), any parts that you construct are automatically upgraded. Any upgradable parts that are on craft already in flight are not automatically upgraded; you can right click on them and upgrade them individually.

## How do you switch fuels in the nuclear reactor?

See [[the reactor page||Reactors]] for all the details, but basically you eva and do a manual shutdown, then wait for the most dangerous daughter products to themselves decay away (a 9hr half-life), then you can refuel or swap fuels. Make sure you have enough room to put the uranium after it comes out of the reactor; the larger reactors need more than one tank's worth of space.