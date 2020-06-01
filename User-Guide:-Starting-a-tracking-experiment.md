A step to step guidance to set up a tracking experiment.
## Prepare the hardware:
1. Ensure that the tracking host PC is running and connected to the serial bus of the tracking system, the LAN, the camera trigger and the camera.
2. Ensure that the camera is connected (all 4 cables).
3. If climate control is to be used, ensure that the water level in the tank is sufficient.
4. Ensure that all PCD boards are powered up. In this start configuration, the exhaust fans should be running constantly.

## Get access to a tracking host:
1. Connect a FORT setup laptop with LAN cable to the Tracking Systems (TS) network. Any PC with the following requirements can be used:
2. Connect to a TS host via Remote Desktop (e.g. Remmina on ubuntu).
3. Debug hint: use `ping hostname.local` in a terminal to see if a host is reachable, in case it does not connect to remote desktop.

## Configure the climate (Zeus):
1. Copy your prepare `.season` file directly via usb or `scp localfolder/file.season username@forthost.local:remotefolder/`. An example file can be obtained like this:
```sh
wget https://raw.githubusercontent.com/formicidae-tracker/zeus/master/examples/simple.season
```
2. Non-mandatory: Simulate the climate evolution, output is printed in the terminal:
```sh
zeus -c simple.season simulate
```
3. Launch zeus:
```sh
zeus -c simple.season run
```
4. Functionality check: Check if the light comes on and the exhaust fans stop. Check if the tracking host appears on the Olympus web app. It is normal that at the beginning errors will be shown, i.e. “Temperature/Humidity is not reachable” when the temperature to reach is the one already set (as the TS heater and humidifier are not going to switch on and thus will not communicate activity) or when the temperature to reach in a given time presents a too steep slope.

## Configure and launch the tracking (Leto)
Note: It is possible to launch the tracking without a climate program running, assumed that all PCB boards (especially Leto slaves and master, Artemis and Prometheus boards) are operational.

1. Compared to the climate component (Zeus), the tracking is controlled via the leto client (`leto-cli`) from the setup computer (or from a tracking host directly). From a terminal on the setup PC, this provides an overview over the state of all tracking hosts in the local network:
```sh
leto-cli scan
```
2. New experiments can only be launched on idle hosts. To stop an experiment, run:
```sh
leto-cli stop leto.hostname
```
3. A tracking configuration file (`.yml`) is used to configure the details described here: xx An example can be obtained like this:
```sh
wget https://raw.githubusercontent.com/formicidae-tracker/leto/master/examples/tracking-experiment.yml
```
4. Test-Mode (**will not record any data**): Prior to the experiment launch, the optics and the camera needs to be configured and adjusted. This process is described in xxx. Visual feedback on the image and tracking quality can be obtained in TEST-MODE by launching an experiment without experiment name (`experiment: `-line empty in the config file). This will open a live video feed with detection indication on the tracking host:
```sh
leto-cli start -I leto.hostname tracking-experiment.yml
```
5. It is recommended to create a tracking configuration file with the correct settings and a duplicate with no experiment name for test mode. When all adjustments are done, the experiment in test mode can be stopped and the actual experiment can be launched as described before, but using a file with a proper experiment name.

6. Check if the experiment is running correctly using `leto-cli scan` and make sure that the experiment folder is created with the respective files in it. To do so, use these commands in a terminal on the tracking host:
```sh
ls /data/fort-user/fort-experiments/experiment_name.0000/
```
Note: the four digits after the experiment name are incremented as experiments with the same name are relaunched. This is to prevent data loss.
This should show at least the following list of files:
* encoding.0000.log
* leto-final-config.yml
* save.0000.log
* stream.0000.mp4
* stream.frame-matching.0000.txt
* streaming.0000.log
* tracking.0000.hermes
as well as a folder called `ants` containing a number of `png` files.


## Stop an experiment and transfer the data
1. Stop the experiment from a setup PC:
```sh
leto-cli stop leto.hostname
```
2. Ensure that the host is idle:
```sh
leto-cli scan
```
3. It is recommended to compress the experiment folder before transferring it. In a terminal on the tracking host, execute:
```sh
tar czvf experiment_name.tar.gz /data/fort-user/fort-experiments/experiment_name.0000/
```
This creates a tar archive called `experiment_name.tar.gz`.
4. Transfer the content of the tracking directory on the tracking host to the setup PC with the following command from the setup PC:
`scp username@forthost.local:/data/fort-user/fort-experiments/experiment_name.tar.gz localfolder/`
5. Stop the climate script:
xxx
6. Un-power PCB boards and camera if not used for a while.

## Further steps
The next step is to post-process the data in fort-studio

## General notes:

Between two contiguos tracking sessions -example in case of my experiment- :
    • change climate dates and nest numbers in MASTER pc in lasius.season file (documents/adriano) in all 4 files. 
    • stop all leto-cli processes on FORT setup pc.
    • stop climate on MASTERS and re-run zeus -c lasius.season run all 4 times
    • change nests in the box and swap honey (and drop sugar with syringe on top cotton) and apply red filters (bring brush, syringe, lid swapper sheet, clear lids).
ADJUST FOCUS EVERYWHERE!
    • change nest number and date for first nest in the name of the tracking-experiment-aw.yml and start  leto-cli process for first machine (evenfall) and repeat
    • save data in HD: 
Tracking data are in the MASTERS in /data/fort-user/fort-experiments

If you use the GUI the root ("/") Can be found in Other Locations > Computer

Climate data are in the specifed folder (top of climate file).

## General terminal usage hints:
* Stop process: ctrl+c
* Ask for help of a command -h or --help. Also possible to use in some command specifications.
* To open text file: gedit textfile.extension
* For info on FORT and example data files inspect wiki github https://github.com/formicidae-

tracker/documentation/wiki
    • Df  -h to get idea of space usage
    • In the tracking file: Host display=TRUE to see video of experiment when you run it
    • artemis -d is the command to restart artemis (linked to leto)
