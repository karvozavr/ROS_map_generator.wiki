### Command line arguments:
You may run `./map_generator` with flags: 

* `-h [ --help ]`          print usage message

*  `-o [ --obstacles ]`      generate obstacles inside rooms (false by default)

*  `-c [ --complexity ] arg` complexity of environment (aka number of rooms)

*  `-r [ --resolution ] arg` resolution of the map: meters per pixel (0.05 by default)

*  `-s [ --robot-size ] arg` size of the robot in meters

*  `--min-size arg`          minimal possible size of a room

*  `--max-size arg`          maximal possible size of a room

*  `--corridor-width arg `   corridor width (should be greater than robot size)

*  `-d [ --output-dir ] arg` output file directory

*  `-n [ --name ] arg`       output file name

*  `--random-seed arg`       seed for pseudo-random number generation


***

### Some examples:
* Following command will put yor map as two files `my_cool_map.pgm` and `my_cool_map.yaml` under the 
`~/Documents/ROS_maps/` directory.

    `./map_generator -c 200 -s 0.35 --min-size 3 --max-size 7 --corridor-width 1.3 --name "my_cool_map" -d ~/Documents/ROS_maps/` 

  Resulting map would look like this:

  ![example_1](https://pp.userapi.com/c637626/v637626267/4a391/OLjzz3xa3fw.jpg)
  
* You may although specify particular random seed for generator and resolution of the map:

    `./map_generator -c 30 --random-seed 27 --name "fixed_seed_map" -r 0.1`

  Resulting map would look like this:

    ![example_2](https://pp.userapi.com/c637626/v637626169/431c2/s089QwLKvrU.jpg)

