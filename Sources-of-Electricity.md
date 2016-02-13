# <a name="Potential Difference" href="https://en.wikipedia.org/wiki/Voltage">Potential Difference</a>
[Potential Difference](https://en.wikipedia.org/wiki/Voltage">Potential Difference) (or Voltage) can be caused by an [electrostatic field](https://en.wikipedia.org/wiki/Electrostatics), by an [electric current](https://en.wikipedia.org/wiki/Electric_current) flowing through a [magnetic field](https://en.wikipedia.org/wiki/Magnetic_field), by time-varying a [magnetic field](https://en.wikipedia.org/wiki/Magnetic_field), or by some combination of these three.
Don't worry, we'll explain each of these in more detail as we go along.

+ It is often easier for people to visualize the physics of electrons by comparing them to moving water in a hose/pipe as an analogy :

![ElectricityasWater](https://upload.wikimedia.org/wikipedia/commons/thumb/1/19/ResistanceHydraulicAnalogy2.svg/400px-ResistanceHydraulicAnalogy2.svg.png)

+ So, the first electronics terms we will cover are the basic parameters of voltage, current, and resistance. By analogy to water they would be :  
  
  * Voltage 		      - analogous to the water pressure  

  * Current 		      - analogous to the volume of water  
  
  * Resistance   - analogous to the effective diameter of the pipe  

See, you already have an intrinsic understanding of these physical concepts:
+ a bigger pipe can carry more water, just as a bigger wire can carry more electric current
+ a clogged pipe has more resistance to the flow of water, just as an imperfect wire has more resistance to the flow of electric current
+ a broken pipe delivers no water, just as a broken wire (an "open" circuit) delivers no electric current

The [electrical resistance](https://en.wikipedia.org/wiki/Electrical_resistance_and_conductance) of an electrical conductor is a measure of the difficulty to pass an electric current through that conductor.

![ResistanceAsWater](http://users.wpi.edu/~rbe1001book/Circuit_Pictures/WaterResistance.png)

Just as a larger diameter pipe can carry more water than a smaller one,
a larger diameter wire can carry more [electrical current](https://en.wikipedia.org/wiki/Electric_current) than a smaller one.
 
![CurrentasWater](https://cdn.sparkfun.com/assets/6/f/b/5/3/5113d1c3ce395fcc7d000000.png)

Now you just need to learn the terms and symbols to “speak” electronics properly. 

#  <a name="Chemical Action" href="">Chemical Action</a>

If you have ever used a [lemon, or grapefruit to generate electricity](https://en.wikipedia.org/wiki/Lemon_battery) as a battery, then you have made a chemical reaction generate electricity. Two dissimilar metals (copper and zinc - find them on the periodic table...) interact with the acid in the lemon, the copper looses electrons and becomes positively charged, while the zinc accepts electrons and becomes negatively charged. Enough electrons (i.e. current) flows to provide a small amount of electricity. This is the basis of how all batteries work.

![Lemon Battery](https://upload.wikimedia.org/wikipedia/commons/thumb/0/05/Lemon_Battery_With_LED.svg/220px-Lemon_Battery_With_LED.svg.png)

##  <a name="Batteries" href="https://en.wikipedia.org/wiki/List_of_battery_types">Batteries</a>

There are many different chemical reactions possible that will generate electricity, as this [list of battery types](https://en.wikipedia.org/wiki/List_of_battery_types) shows. The most common is the [Lead Acid Battery](https://en.wikipedia.org/wiki/Lead%E2%80%93acid_battery) found in almost all cars and trucks, accounting for almost half of all batteries worldwide. Newer battery types such as [Lithium-Ion](https://en.wikipedia.org/wiki/Lithium-ion_battery) have a greater [power density](https://en.wikipedia.org/wiki/Power_density), and are the fastest growing [battery type](https://en.wikipedia.org/wiki/List_of_battery_types).

Below is a basic schematic symbol for a battery, you'll see the long side is the positive(+) side.
We typically use the same schematic symbol for all battery types, and specifiy the type as a parameter of the symbol.

![BatterySymbol](https://upload.wikimedia.org/wikipedia/commons/thumb/2/28/Battery_symbol2.svg/110px-Battery_symbol2.svg.png)

I've worked with a great variety of batteries, mostly for my electric vehicles, and we have [DIY Instructions for building your own High Performance Battery System](http://www.moxon.com/2010/diy_battery/) , suitable for a large robot or an electric bicycle, or other electric vehicle.
 
##  <a name="Fuel Cells" href="https://en.wikipedia.org/wiki/Fuel_cell">Fuel Cells</a>  

A fuel cell is a device that converts the chemical energy from a fuel into electricity through a chemical reaction of positively charged hydrogen ions with oxygen or some other oxidizing agent. Fuel cells are different from batteries in that they require a continuous source of fuel and oxygen or air to sustain the chemical reaction. Fuel cells can produce electricity continuously only for as long as these fuel inputs are supplied. 

Early on, fuel cells were only used by NASA, and other high-end, space missions, however now they are becoming [commercially available](http://www.doosanfuelcell.com/en/main.do), and system that "cracks" Propane, or Natural Gas into Hydrogen and Oxygen that fuels the cell. It converts Propane directly to Electricity and Hot Water.

![FuelCell](https://upload.wikimedia.org/wikipedia/commons/thumb/9/90/Solid_oxide_fuel_cell_protonic.svg/220px-Solid_oxide_fuel_cell_protonic.svg.png)

The schematic symbol for a fuel cell is shown below:

![FuelCell](http://faculty.washington.edu/stuve/figs2/fc_pem.gif)

#  <a name="Thermal Action" href="https://en.wikipedia.org/wiki/Thermal_power_station">Thermal Action</a>  

[Thermal action](https://en.wikipedia.org/wiki/Thermal_power_station) can also be used to generate electricity,
typically through the use of a [steam turbine](https://en.wikipedia.org/wiki/Steam_turbine). The [BioLite](http://www.biolitestove.com/products/biolite-campstove) series is an excellent example of what can be done on a small scale for thermal electricity generation.

![BioLite](http://cdn.shopify.com/s/files/1/0666/9741/products/CampStove_1_5c9df380-f957-4ae9-bd55-059fc974f6d1_large.jpeg)

The schematic symbol for a power generator (general) is as follows:

![Gen](http://www.simbologia-electronica.com/imagenes/simbolos-electronicos/generadores-electricos/generador_1.png)
  
#  <a name="Mechanical Action" href="https://www.howtosmile.org/resource/smile-000-000-002-823">Mechanical Action</a>

Anything that has physical motion can be harnessed to provide electricity in number of ways, using magnets and electrical wires, or by creating pressure on certain materials, such as crystals.
 
##  <a name="Piezoelectric" href="https://en.wikipedia.org/wiki/Energy_harvesting#Piezoelectric">Piezoelectric</a>  

The [piezoelectric](https://en.wikipedia.org/wiki/Energy_harvesting#Piezoelectric) effect converts mechanical strain into electric current or voltage. This strain can come from many different sources. Human motion, low-frequency seismic vibrations, and acoustic noise are typical examples.

![Piezo](https://upload.wikimedia.org/wikipedia/commons/c/c4/SchemaPiezo.gif)

Most [piezoelectric](https://en.wikipedia.org/wiki/Energy_harvesting#Piezoelectric) electricity sources produce power on the order of milli-Watts (one-thousandth of a Watt), too small for powering any large system applications; but enough for some small hand-held devices, such as a self-winding wrist-watches or exercise monitor, or charging a battery over time. 

The schematic symbol for the [Piezoelectric](https://en.wikipedia.org/wiki/Energy_harvesting#Piezoelectric) source is the same as that of a [Crystal](https://en.wikipedia.org/wiki/Crystal_oscillator), as they are similarly constructed.

![PiezoSymbol](https://upload.wikimedia.org/wikipedia/commons/thumb/c/cb/Crystal-oscillator-IEC-Symbol.svg/150px-Crystal-oscillator-IEC-Symbol.svg.png)

#  <a name="Solar Power" href="https://en.wikipedia.org/wiki/Solar_power">Solar Power</a>  

Solar power is the conversion of sunlight into electricity, either directly using [photovoltaics](https://en.wikipedia.org/wiki/Photovoltaics), or indirectly using [concentrated solar power](https://en.wikipedia.org/wiki/Concentrated_solar_power) (CSP). [Concentrated solar power](https://en.wikipedia.org/wiki/Concentrated_solar_power) systems use lenses or mirrors and tracking systems to focus a large area of sunlight into a small beam. Photovoltaics convert light into an electric current using the [photovoltaic effect](https://en.wikipedia.org/wiki/Photovoltaics).

![PV Cell](http://www.alternative-energy-news.info/images/technical/solar-power.jpg)

The schematic symbol for a photo-voltaic solar cell is show below:

![SolarCell](https://upload.wikimedia.org/wikipedia/commons/thumb/b/b6/Photovoltaic_cell.svg/202px-Photovoltaic_cell.svg.png)

## [Next ->](https://github.com/PatternAgents/Electronics_One_Workshop/wiki/Electricity-and-Magnetism)

--------------------------------------------------------
## Further (Links) ##
+ [Schematic Symbols](https://www.fgc.edu/wp-content/uploads/2012/01/symbols-elect.pdf)
+ [JavaScript on Things (JSoT) Glossary](https://github.com/lyzadanger/JSoT)
+ [Sparkfun Starter Tutorials](https://learn.sparkfun.com/tutorials/where-do-i-start#starter-tutorials)
+ [Adafruit Learning System](http://www.ladyada.net/learn/arduino/)
+ [All About Circuits](http://www.allaboutcircuits.com/textbook/direct-current/chpt-1/electric-circuits/)  
+ [Basic Concepts - MIT](https://www.youtube.com/watch?v=AfQxyVuLeCs)  
+ [Basic Concepts - NYU](http://engineering.nyu.edu/gk12/amps-cbri/pdf/Basic%20Electronics.pdf)  