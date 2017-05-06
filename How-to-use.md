### Command line arguments:
`#./map_generator` 

`-h [ --help ]`          print usage message

  `-o [ --obstacles ]`      generate obstacles inside rooms (false by default)

  `-c [ --complexity ] arg` complexity of environment (aka number of rooms)

  `-r [ --resolution ] arg` resolution of the map: meters per pixel (0.05 by default)

  `-s [ --robot-size ] arg` size of the robot in meters

  `--min-size arg`          minimal possible size of a room

  `--max-size arg`          maximal possible size of a room

  `--corridor-width arg `   corridor width (should be greater than robot size)

  `-d [ --output-dir ] arg` output file directory

  `-n [ --name ] arg`       output file name

  `--random-seed arg`       seed for pseudo-random number generation


***

### Some examples:
* Following command will put yor map as two files `my_cool_map.pgm` and `my_cool_map.yaml` under the 
`~/Documents/ROS_maps/` directory.

    `#./map_generator -c 200 -s 0.35 --min-size 3 --max-size 7 --corridor-width 1.3 --name "my_cool_map" -d ~/Documents/ROS_maps/` 

  Resulting map would look like this:

  ![example_1](https://1.downloader.disk.yandex.ru/disk/bfa3b5e92e5cd2ce066e0ba71f693686affadf6851477e9b89c1fba6dc2c7865/590e5400/Tdh9a4KXp2hZWyppIkXfIqwfKQGNJidOXGbErYctOlUK-VloEq8u5I0JM_FMGbt34npwfGCeFha4c9Rc5bXO8Q%3D%3D?uid=0&filename=My_cool_map.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=22313&hid=2f55bbb942714b92a616015c03d84ffc&media_type=image&tknv=v2&etag=20d5c7ef8eacec7268b20d075a2ee46a)
  
* You may although specify particular random seed for generator and resolution of the map:

    `./map_generator -c 30 --random-seed 27 --name "fixed_seed_map" -r 0.1`

  Resulting map would look like this:

    ![example_2](https://4.downloader.disk.yandex.ru/disk/aa8bb3c00669610f135f815418e7bad690c5cb45f8e1e882ae1d2aeda22878a4/590e518f/Tdh9a4KXp2hZWyppIkXfIsmJOJM93YraPOHKZ7TsTVNoAygFZXZ9c_c9keZbkrI9br_jS3lEM5GdO3tOZK7mnA%3D%3D?uid=0&filename=fixed_seed.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=1165&hid=ee732394a502e3ee9e6c5136edaee653&media_type=image&tknv=v2&etag=5045d018189cf9b8ce7e3b5394571633)

