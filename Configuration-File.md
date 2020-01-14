Drawbot's configuration file is located at `config/config.json`. In theory all distances can be whatever unit of measurement you desire as long as you're consistent. I've always used millimetres.

`motor_left` and `motor_right` follow a similar structure and contain:

* `gpio`: a comma separated list of 4 Raspberry Pi GPIO ports that the motor is connected to. Note that is specifically the GPIO port number and NOT the pin number upon the header.
* `direction`: whether a turns clockwise or counter-clockwise in it's natural turn. Can be either `cw` or `ccw`.
* `speed`: whether the stepper motor performs 1 or 2 steps when changing magnets. Can be either `high` or `low` but you're best to always use `high`.

`calibration` contains the number of turns of the stepper motor (`pips`) and the `distance` travelled for this.

`motor_distance` is the distance between the centre of each hanging point in the V-plotter. Originally the motors were kept at these points - hence the config name, but it doesn't necessarily always have to be this way.

`simulate` will flag if the application will actually attempt to engage motors or effectively perform a dry-run. Can be either `true` or `false`.

`page` describes the physical output media:

* `top` is the vertical distance from the left-right motor centre line to the top of the page.
* `left` is the horizontal distance from the left motor to the left side of the page.
* `width` is the width of the page.
* `height` is the height of the page.
* `margin` is used if you with to specify a margin within your page.

`arm_length` is the length of each arm of the V-plotter