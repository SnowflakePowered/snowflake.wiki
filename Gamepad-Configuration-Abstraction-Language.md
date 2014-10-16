##Controller Defintion
The controller layout must be defined in GCAL. 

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
	

#Emulator Controller Button Mapping
This should be specified in emulator plugin.json.

    {
      "gamepad": {
        "GAMEPAD_A": "0",
        "GAMEPAD_B": "1",
        "GAMEPAD_DPAD_DOWN": "hat0down",
        "GAMEPAD_DPAD_LEFT": "hat0left",
        "GAMEPAD_DPAD_RIGHT": "hat0right",
        "GAMEPAD_DPAD_UP": "hat0up",
        "GAMEPAD_GUIDE": "10",
        "GAMEPAD_L1": "5",
        "GAMEPAD_L2": "+4",
        "GAMEPAD_L3": "8",
        "GAMEPAD_L_X_DOWN": "-1",
        "GAMEPAD_L_X_UP": "+1",
        "GAMEPAD_L_Y_LEFT": "-0",
        "GAMEPAD_L_Y_RIGHT": "+0",
        "GAMEPAD_R1": "4",
        "GAMEPAD_R2": "+5",
        "GAMEPAD_R3": "9",
        "GAMEPAD_R_X_DOWN": "-3",
        "GAMEPAD_R_X_UP": "+3",
        "GAMEPAD_R_Y_LEFT": "+2",
        "GAMEPAD_R_Y_RIGHT": "-2",
        "GAMEPAD_SELECT": "6",
        "GAMEPAD_START": "7",
        "GAMEPAD_X": "2",
        "GAMEPAD_Y": "3"
      },
      "keyboard": {
        "KEY_0": "0",
        "KEY_1": "1",
        "KEY_2": "2",
        "KEY_3": "3",
        "KEY_4": "4",
        "KEY_5": "5",
        "KEY_6": "6",
        "KEY_7": "7",
        "KEY_8": "8",
        "KEY_9": "9",
        "KEY_A": "a",
        "KEY_B": "b",
        "KEY_C": "c",
        "KEY_D": "d",
        "KEY_DOWN": "down",
        "KEY_E": "e",
        "KEY_ENTER": "enter",
        "KEY_F": "f",
        "KEY_G": "g",
        "KEY_H": "h",
        "KEY_I": "i",
        "KEY_J": "j",
        "KEY_K": "k",
        "KEY_L": "l",
        "KEY_LEFT": "left",
        "KEY_M": "m",
        "KEY_N": "n",
        "KEY_O": "o",
        "KEY_P": "p",
        "KEY_Q": "q",
        "KEY_R": "r",
        "KEY_RIGHT": "right",
        "KEY_S": "s",
        "KEY_SPACEBAR": "spacebar",
        "KEY_T": "t",
        "KEY_U": "u",
        "KEY_UP": "up",
        "KEY_V": "v",
        "KEY_W": "w",
        "KEY_X": "x",
        "KEY_Y": "y",
        "KEY_Z": "z"
      }
    }

##GCAL Template
  
     input_player@_up_btn = {NES_DPAD_UP}
     input_player@_down_btn = {NES_DPAD_DOWN}
     input_player@_left_btn = {NES_DPAD_LEFT}
     input_player@_right_btn = {NES_DPAD_RIGHT}
     input_player@_start_btn = {NES_START}
     input_player@_select_btn =  {NES_SELECT}
     input_player@_a_btn = {NES_A}
     input_player@_b_btn = {NES_B}


