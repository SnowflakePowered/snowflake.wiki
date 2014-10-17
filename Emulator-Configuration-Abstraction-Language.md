Emulator Configuration Abstraction Language is the format in which Snowflake expresses configuration files for different emulators, allowing a standardized, serializable way to set options. Configuration files that have been abstracted into ECAL can be (de)serialized from, and into various data interchange formats. Combining configuration files is not a part of ECAL. Emulator plugins can install ECAL templates and use them, producing configuration files that are used on launch. ECAL templates exist separate from emulator plugins, as how emulator plugins exist separate from platform definitions. ECAL package must exist inside the emulator assembly

## Configuration Package Structure
- defaults.yml
- properties.yml
- template.ecalt
- definitions.ecald

#ECAL Templating Format (filename.ecalt)

The ECAL Templating Format allows one to easily create a template from any configuration file.

A Typical ECAL Template (*.ecalt) looks like this (excerpt from RetroArch configuration). Notice how not all options are exposed to ECAL, allowing use of "private" variables that are only accessible directly, and not through Snowflake.
    
    # Save all save files (*.srm) to this directory. This includes related files like .bsv, .rtc, .psrm, etc ...
    # This will be overridden by explicit command line options.
    savefile_directory = {savefile_directory}
    
    #### Video
 
    # Video driver to use. "gl", "xvideo", "sdl"
    video_driver = {video_driver}
 
    # Fullscreen resolution. Resolution of 0 uses the resolution of the desktop.
    video_fullscreen_x = 0
    video_fullscreen_y = 0
 
    # Start in fullscreen. Can be changed at runtime.
    video_fullscreen = {video_fullscreen}
 
    # If fullscreen, prefer using a windowed fullscreen mode.
    video_windowed_fullscreen = {video_windowed_fullscreen}
 
    {gamepad_entry_1}


#ECAL Definitions Format (definitions.ecal)

The ECAL definitions format is how ECAL abstracts information from the template and produces valid output using the template. ECAL definitions are a subset of YAML, anything not conforming is ignored. An example ECAL definitions file is as follows, using the previous ECAL Template as the source template file.
    
    boolean:
        true: "true"
        false: "false"
    keyboard:
        normal: 
             KEY_A: 'a'
             KEY_B: 'b'
             KEY_C: 'c'
             KEY_D: 'd'
             KEY_E: 'e'
             KEY_F: 'f'
             KEY_G: 'g'
             KEY_H: 'h'
             KEY_I: 'i'
             KEY_J: 'j'
             KEY_K: 'k'
             KEY_L: 'l'
             KEY_M: 'm'
             KEY_N: 'n'
             KEY_O: 'o'
             KEY_P: 'p'
             KEY_Q: 'q'
             KEY_R: 'r'
             KEY_S: 's'
             KEY_T: 't'
             KEY_U: 'u'
             KEY_V: 'v'
             KEY_W: 'w'
             KEY_X: 'x'
             KEY_Y: 'y'
             KEY_Z: 'z'
             KEY_1: '1'
             KEY_2: '2'
             KEY_3: '3'
             KEY_4: '4'
             KEY_5: '5'
             KEY_6: '6'
             KEY_7: '7'
             KEY_8: '8'
             KEY_9: '9'
             KEY_0: '0'
             KEY_SPACEBAR: 'spacebar'
             KEY_ENTER: 'enter'
             KEY_UP: 'up'
             KEY_DOWN: 'down'
             KEY_LEFT: 'left'
             KEY_RIGHT: 'right'
    gamepad:
        xinput: 
             GAMEPAD_A: '0'
             GAMEPAD_B: '1'
             GAMEPAD_X: '2'
             GAMEPAD_Y: '3'
             GAMEPAD_START: '7'
             GAMEPAD_SELECT: '6'
             GAMEPAD_L1: '5'
             GAMEPAD_L2: '+4'
             GAMEPAD_L3: '8'
             GAMEPAD_R1: '4'
             GAMEPAD_R2: '+5'
             GAMEPAD_R3: '9'
             GAMEPAD_L_X_UP: '+1'
             GAMEPAD_L_X_DOWN: '-1'
             GAMEPAD_L_Y_RIGHT: '+0'
             GAMEPAD_L_Y_LEFT: '-0'
             GAMEPAD_R_X_UP: '+3'
             GAMEPAD_R_X_DOWN: '-3'
             GAMEPAD_R_Y_RIGHT: '-2'
             GAMEPAD_R_Y_LEFT: '+2'
             GAMEPAD_GUIDE: '10'
             GAMEPAD_DPAD_UP: 'hat0up'
             GAMEPAD_DPAD_LEFT: 'hat0left'
             GAMEPAD_DPAD_RIGHT: 'hat0right'
    types:
        video_drivers: 
            - ["gl", "OpenGL"]
            - ["xvideo", "XVideo"]
            - ["sdl", "SDL"]
    configurations:
          retroarch_core:
            filename: retroarch.cfg
            template: template.ecalt
            keys:
              savefile_directory:
                 type: path
                 description: "Save all save files (*.srm) to this directory"
             video_driver:
                 type: ~video_drivers 
                 description: "Video driver to use."
                 advanced: true
             video_fullscreen:
                 type: boolean
                 description: "Start in fullscreen. Can be changed at runtime."
             video_windowed_fullscreen:
                 type: boolean
                 description: "If fullscreen, prefer using a windowed fullscreen mode."

Valid base types in ECAL are `boolean`, `string`, `path`, `int`, `double`, `float`. 
When a key is marked as `advanced` such as in `video_driver` it tells the frontend that the option should be hidden by default. However the frontend has no obligation outside of standards compliance to do so. This is intended to act as a "soft private" mode for variables as opposed to the "hard private" provided by not exposing the option at all.

###Base types

|Type|Description|HTML Form Equivalent|
|----|-----------|--------------------|
|boolean|True or False|checkbox|
|string|Any arbitrary string|text|
|path|A fully qualified path|nwdirectory* (only available in Nodewebkit. Fallback would be type string)|
|int|An integer|number* (Any non-integer will be casted to int)|
|double|A double|number* (Any non-double will be casted to double)|
|float|A float|number* (Any non-float will be casted to float)|
|gamepad|A gamepad or keyboard key| see gamepad section|

The values for `true` and `false` must be defined. For example, 

    boolean:
        true: "true"
        false: "false"

This is also commonly seen in emulator configurations

    boolean:
        true: '1'
        false: '0'

Keyboard keys and gamepad buttons must also be defined. In this example, we use the retroarch gamepad mappings.
###Custom Defined Types
Custom defined types are used when the user has a set of choices to choose from. They are defined under `types` and have a tilde (`~`) prepended before their names when in use. Usually they are displayed in an HTML Select. For example:

    types:
        video_drivers: 
            - ["gl", "OpenGL"]
            - ["xvideo", "XVideo"]
            - ["sdl", "SDL"]

How the format works is as follows:
    
	types:
        type_name: 
            - ["value", "description"]

Where `value` is the actual valid value in the configuration, and `description` is the human readable description of the value. `type_name` is the name of the custom type.

When in use, it looks like so

    video_driver:
            type: ~video_drivers 

Notice the type is prepended by a tilde character. If the tilde is not present, because no such base type exists, it will simply ignore the whole block, and in this case, the `video_driver` option will not be configurable.

## Gamepad 

The `gamepad` configuration type is a special configuration type for game input. It defines special options for a XInput gamepad as well as keyboard keys. On Windows, DInput is not supported, so an XInput emulator must be manually installed.
By default, keyboard keys are mapped to their **lower case** equivalents. Not all keys are mapped, however they can be added.

###Gamepad key and description
|Button|Description|
|------|-----------|
|GAMEPAD_A|A Button|
|GAMEPAD_B|B Button|
|GAMEPAD_X|X Button|
|GAMEPAD_Y|Y Button|
|GAMEPAD_START|Start Button|
|GAMEPAD_SELECT|Select Button|
|GAMEPAD_L1|Left Shoulder Button|
|GAMEPAD_L2|Left Trigger|
|GAMEPAD_L3|Left Analog Stick Button|
|GAMEPAD_R1|Right Shoulder Button|
|GAMEPAD_R2|Right Trigger|
|GAMEPAD_R3|Right Analog Stick Button|
|GAMEPAD_L_X_UP|Left Analog Stick X-axis Up (+)|
|GAMEPAD_L_X_DOWN|Left Analog Stick X-axis Down (-)|
|GAMEPAD_L_Y_RIGHT|Left Analog Stick Y-axis Right (+)|
|GAMEPAD_L_Y_LEFT|Left Analog Stick Y-axis Left (-)|
|GAMEPAD_R_X_UP|Right Analog Stick X-axis Up (+)|
|GAMEPAD_R_X_DOWN|Right Analog Stick X-axis Down (-)|
|GAMEPAD_R_Y_RIGHT|Right Analog Stick Y-axis Right (+)|
|GAMEPAD_R_Y_LEFT|Right Analog Stick Y-axis Left (-)|
|GAMEPAD_GUIDE|XInput Guide Button|
|GAMEPAD_DPAD_UP|D-Pad Up|
|GAMEPAD_DPAD_DOWN|D-Pad Down|
|GAMEPAD_DPAD_LEFT|D-Pad Left|
|GAMEPAD_DPAD|RIGHT|D-Pad Right|

###Key mappings
|Key|
|---|
|KEY_A|
|KEY_B|
|KEY_C|
|KEY_D|
|KEY_E|
|KEY_F|
|KEY_G|
|KEY_H|
|KEY_I|
|KEY_J|
|KEY_K|
|KEY_L|
|KEY_M|
|KEY_N|
|KEY_O|
|KEY_P|
|KEY_Q|
|KEY_R|
|KEY_S|
|KEY_T|
|KEY_U|
|KEY_V|
|KEY_W|
|KEY_X|
|KEY_Y|
|KEY_Z|
|KEY_1|
|KEY_2|
|KEY_3|
|KEY_4|
|KEY_5|
|KEY_6|
|KEY_7|
|KEY_8|
|KEY_9|
|KEY_0|
|KEY_SPACEBAR|
|KEY_ENTER|
|KEY_UP|
|KEY_DOWN|
|KEY_LEFT
|KEY_RIGHT|

