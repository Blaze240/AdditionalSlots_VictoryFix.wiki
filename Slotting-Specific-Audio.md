This page will detail how to modify the source code to specify the audio timings for a particular slot (for custom mod configurations only). This will assume you have basic knowledge with coding, Rust and plugin building, so look up the basics via [here](https://docs.google.com/document/d/1y_JX5LNsQ8jUBfrghRkL8VkvfMWUIXSrrscM5qj7s6U/edit).

For demonstration, I will be modifying this example which goes into detail with Byleth's audio on their first win screen (hold left):

```
unsafe extern "C" fn master_sound_win1(agent: &mut L2CAgentBase) {
    if WorkModule::get_int(agent.module_accessor, *FIGHTER_INSTANCE_WORK_ID_INT_COLOR) % 2 //checks if slot number is even
        == 0
    {
        frame(agent.lua_state_agent, 28.0); //audio cues for male Byleth
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win01_01"));
        }
        frame(agent.lua_state_agent, 41.0);
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("vc_master_win01"));
        }
    } else {
        frame(agent.lua_state_agent, 20.0); // audio cues for female Byleth
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win02_02"));
        }
        frame(agent.lua_state_agent, 30.0);
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win01_01"));
        }
        frame(agent.lua_state_agent, 41.0);
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("vc_master_win01"));
        }
        frame(agent.lua_state_agent, 64.0);
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win01_02"));
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win01_03"));
        }
    }
}
```
## Breakdown
* ```if WorkModule::get_int(agent.module_accessor, *FIGHTER_INSTANCE_WORK_ID_INT_COLOR) % 2 == 0``` performs a check if the currently selected slot number is even; if it is then the following code below it will be executed; if not, then the code contained in the ```else``` bracket is executed
    * In this example, the check will be true for slot numbers 0,2,4,6..., which pertain to male Byleth's slots. The code immediately following this check will execute, with the code itself being all of male Byleth's audio timings for this particular wins screen. This means that for even slot numbers male Byleth's audio cues will be used, which is the intended result.
    * Adding female Byleth's audio cues is contained in the ```else``` bracket of the function, and is the "default" for this code, but by having the male slots checked first and modified, all the leftover ones (aka the odd slots) will be applied properly, creating the odd/even distribution of audio that matches the vanilla game's.

Note that the roles can be reversed so that an odd check can be performed first while having the even slot audio be the "default"; this is purely up to preference however this was written to closely match the original script; hence the condition to define the c00 first before the rest. This is how all of the scripts are written by default, so any changes can be applied across multiple characters (though Pokemon Trainer and WFT have multiple scripts due to having multiple voice line variations). In summary the first block of code from the first "if" statement deals with the default variation, while the remainder of the code beginning from the "else" statement deals with the alternate variation.

## Modifying Slots
For this example, slots c08 and c10 will be set as female slots and so the code must be modified to allow those two slots to be assigned the audio cues for female Byleth (as by default they are male slots). This is accomplished by the following:
* For readability, add the line ```let x = WorkModule::get_int(agent.module_accessor, *FIGHTER_INSTANCE_WORK_ID_INT_COLOR);``` as the very first line of the function. This sets the current color index as a variable that can be utilized for statements later on.
* Create a new if statement as ```if x==cXX``, where ```cXX``` is the slot you are specifying audio for. Ensure proper brackets are set. If assigning multiple slots, between every ```x==cXX``` statement insert the ```||``` characters in between; this will define multiple conditions.
    * In this example, ```if x==8 || x==10{}``` defines that the code within the brackets will execute when the slot number is 8 or 10 (c08 and c10).
* Within the brackets of the conditions defined above, paste in the code of the audio cues you want for those slots
    * In this example, female Byleth's audio cues will be assigned to these slots, so copy and paste everything within the ```else``` bracket of the original code.
* Add "else" to the front of the initial "if" statement that checks if the slot is even; this is still the default condition used for assigning the default variation audio cues, and so must still be able to execute.
* The remaining code should remain unmodified.

The completed example should appear as below:
```
unsafe extern "C" fn master_sound_win1(agent: &mut L2CAgentBase) {
    let x = WorkModule::get_int(agent.module_accessor, *FIGHTER_INSTANCE_WORK_ID_INT_COLOR); //assigns the current slot number as a variable to check
    if x == 8 || x == 10 { // code below only executes if the slot number is 8 or 10 (c08 or c10)
        frame(agent.lua_state_agent, 20.0); // code for assigning female Byleth's audio cues.
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win02_02"));
        }
        frame(agent.lua_state_agent, 30.0);
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win01_01"));
        }
        frame(agent.lua_state_agent, 41.0);
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("vc_master_win01"));
        }
        frame(agent.lua_state_agent, 64.0);
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win01_02"));
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win01_03"));
        }
    } else if WorkModule::get_int(agent.module_accessor, *FIGHTER_INSTANCE_WORK_ID_INT_COLOR) % 2 //original check for male slots (added an "else" to front of statement)
        == 0
    {
        frame(agent.lua_state_agent, 28.0); //adds male Byleth's audio cues
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win01_01"));
        }
        frame(agent.lua_state_agent, 41.0);
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("vc_master_win01"));
        }
    } else { // adds female Byleth's audio cues
        frame(agent.lua_state_agent, 20.0);
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win02_02"));
        }
        frame(agent.lua_state_agent, 30.0);
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win01_01"));
        }
        frame(agent.lua_state_agent, 41.0);
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("vc_master_win01"));
        }
        frame(agent.lua_state_agent, 64.0);
        if macros::is_excute(agent) {
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win01_02"));
            macros::PLAY_SE_NO_3D(agent, Hash40::new("se_master_win01_03"));
        }
    }
}
```
Keep in mind this process of specifically slotting audio will require editing every single function contained for a character; most characters average three however PT and WFT have variations in voice lines which will require more time to edit. Once done with modifications however, the plugin can be built as any other plugin and placed within your SD card.
