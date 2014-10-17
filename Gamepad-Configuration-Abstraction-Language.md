GCAL enables the user to define controller mappings that do not need to be re-mapped when the underlying emulator is switched

##Controller Defintion
The controller layout is defined in a yml file with all possible buttons and analogs on the pad.

     platform: NINTENDO_NES
     buttons: 
         - NES_DPAD_UP
         - NES_DPAD_DOWN
         - NES_DPAD_LEFT
         - NES_DPAD_RIGHT
         - NES_START
         - NES_SELECT
         - NES_A
         - NES_B
	

     

##GCAL Template
  
     input_player@_up_btn = {NES_DPAD_UP}
     input_player@_down_btn = {NES_DPAD_DOWN}
     input_player@_left_btn = {NES_DPAD_LEFT}
     input_player@_right_btn = {NES_DPAD_RIGHT}
     input_player@_start_btn = {NES_START}
     input_player@_select_btn =  {NES_SELECT}
     input_player@_a_btn = {NES_A}
     input_player@_b_btn = {NES_B}


