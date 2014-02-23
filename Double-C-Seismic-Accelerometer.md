Since 10.0 released it is possible to preform impactor type experiments

1.Attach accelerometer(a little yellow stock science thing) on the probe.
2.Land it (gently) on the surface
3.Click  on accelerometer - "Record Seismic data". It will say "Surface will be monitored for impact events"
4.Smash some spacecraft into the ground FOR THE SCIENCE!
Impactors needn't even be within physics range of an active science instrument.
Just crash a ship into the ground, it doesn't need anything special on it.
You will see message "Impact recorded, blablabla"
5.Go to accelerometer probe, click on it - "Collect Impact Data"
6.Transmit data(You need a lot of Electricity) or land probe on Kerbin and recover it to get science.

The amount of science you get depends on the number of detectors you have and their position (more detectors will give you a bit more science beyond what one will give you).
It's infinitely repeatable but the gains will get smaller with each impact, the result of that is on low science worlds, like Kerbin, only a few experiments are neccessary to get almost all the science that is practically available but distant, high science worlds, will be viable for a larger number of experiments.

Here is Impactor Science Multipliers:

DUNA EVE IKE GILLY multiplier = 7.5;
MUN MINMUS         multiplier = 5;
JOOL TYLO POL BOP  multiplier = 12.5;
LAYTHE VALL        multiplier = 15;
EELOO MOHO         multiplier = 25;
DRES               multiplier = 9.25;
KERBIN             multiplier = 0.5;

Max science for first impact with one detector is 50*multiplier
Max science for first impact with multiple detectors is 3.5*50*multiplier

For example, on Duna you can get 375 science for first impact, if you use one detector;
Or 1312.5 science if you use six detectors(two on poles, four on equator on 0 90 180 270 longtitudes)

-Speed of impactor does not matter to science amount. It must be more than 40m/s.
-Information about preformed impactor experimets is stored in WarpPlugin.cfg (not in save file). If you preform experiment and load savegame- science will be lost;
-If you dislike your result or you lost it in quickload you can go to saves\savename\WarpPlugin.cfg and delete SEISMIC_SCIENCE_CELESTIALBODYNAME{--many lines--} and preform experiment on CELESTIALBODYNAME again. Backup this file and quicksave before you make changes;
-Sometimes it will ignore crashes. Go to the detector probe and reset it("Stop Recording"-"Record Seismic data") ;
-The runway is a model so crashing into it doesn't generate the right behaviour. You need to crash into the ground;
-If you want the stock science functionality of accelerometer back, go GameData\WarpPlugin\science.cfg and delete this:
!MODULE[ModuleScienceExperiment]
{
}