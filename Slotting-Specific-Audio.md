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

Note that the roles can be reversed so that an odd check can be performed first while having the even slot audio be the "default"; this is purely up to preference however this was written to closely match the original script; hence the condition to define the c00 first before the rest. This is how all of the scripts are written by default, so any changes can be applied across multiple characters (though Pokemon Trainer and WFT have multiple scripts due to having multiple voice line variations. In summary the first block of code from the first "if" statement deals with the default variation, while the remainder of the code beginning from the "else" statement deals with the alternate variation.

## Modifying

