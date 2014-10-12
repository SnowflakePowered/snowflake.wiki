Emulator Configuration Abstraction Language is the format in which Snowflake expresses configuration files for different emulators, allowing a standardized, serializable way to set options. Configuration files that have been abstracted into ECAL can be (de)serialized from, and into various data interchange formats. Combining configuration files is not a part of ECAL. Emulator plugins can install ECAL templates and use them, producing configuration files that are used on launch. ECAL templates exist separate from emulator plugins, as how emulator plugins exist separate from platform definitions.

## Configuration Package Structure
- defaults.yml
- properties.yml
- template.ecalt
- definitions.ecald

#ECAL Templating Format (template.ecalt)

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

#ECAL Definitions Format (definitions.ecal)

The ECAL definitions format is how ECAL abstracts information from the template and produces valid output using the template. ECAL definitions are a subset of YAML, anything not conforming is ignored. An example ECAL definitions file is as follows, using the previous ECAL Template as the source template file.
    
    boolean:
        true: "true"
        false: "false"
    types:
        video_drivers: 
            - ["gl", "OpenGL"]
            - ["xvideo", "XVideo"]
            - ["sdl", "SDL"]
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
When a key is marked as `advanced` such as in `video_driver` it tells the frontend that the option should be hidden by default. However the frontend has no obligation outside of standards to do so. This is intended to act as a "soft private" mode for variables as opposed to the "hard private" provided by not exposing the option at all.

###Base types

|Type|Description|HTML Form Equivalent|
|----|-----------|--------------------|
|boolean|True or False|checkbox|
|string|Any arbitrary string|text|
|path|A fully qualified path|nwdirectory* (only available in Nodewebkit. Fallback would be type string)|
|int|An integer|number* (Any non-integer will be casted to int)|
|double|A double|number* (Any non-double will be casted to double)|
|float|A float|number* (Any non-float will be casted to float)|
|gamepad|A gamepad key|select* (see gamepad section)|

The values for `true` and `false` must be defined. For example, 

    boolean:
        true: "true"
        false: "false"

This is also commonly seen in emulator configurations

    boolean:
        true: 1
        false: 0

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

## Gamepad Type

|Button|
|-------------|
|GAMEPAD_A|
|GAMEPAD_B|
|GAMEPAD_X|
|GAMEPAD_Y|
|GAMEPAD_START|
|GAMEPAD_SELECT|
|GAMEPAD_L1|
|GAMEPAD_L2|
|GAMEPAD_L3|
|GAMEPAD_R1|
|GAMEPAD_R2|
|GAMEPAD_R3|