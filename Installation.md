# Installation

## Hardware material
- Galvanised screws (2x)
- Jumper wires (5x)
- 10k ohm resistor
- Solder iron
- Shrink tube

## Software
- Python
- Virtual environment
- Explorer Hat Pro library


## Hardware setup
### Making the sensor
- Take two jumper wires and solder one to one screw and the other wire to the other screw
- Separately, take two jumper wires and attach/solder the ends to the resistor - these new wires will fit into the ground and analogue one terminals (wire a and wire b, respectively)
- Now, take the jumper wires with the resistor and attach them (via the resistor end) to one of the jumper wires that have the screws attached (via the end without the screw)
- Finally, take the last jumper wire and attach that to the end of the other wire with the screw at the end (the end without the screw) - this new wire will fit into the output one terminal (wire c)
- For safety, cover any wire that is not at the ends of the moisture sensor and is exposed e.g. parts around where the resistor joins and the where the jumper wires join to each other
your moisture sensor is now assembled!!!
### Attaching the sensor to the Explorer Hat Pro
- Insert wire a to the ground port
- Insert wire b to analogue one
- Insert wire c to output one
### Placing the screws
- Place the screws into the plant soil - at least 5cm apart from each other

# Software Set-up
## Python
- Check if python3 is already installed: 
python3 --version
- if not, follow these commands to install it: 
> sudo apt-get update
> sudo apt-get upgrade
> sudo apt install python3
## Virtual environment
- you will run all your scripts in this contained environment
- first install some development tools: 
> sudo apt install python3-venv
- create a virtual environment named myenv: 
> python3 -m venv myenv
- activate the environment: 
> source myenv/bin/activate