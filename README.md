# Tag of Flag 機甲奪旗賽

<img src="https://github.com/SphericalCowww/tag_of_flag/blob/main/demo_main.png" height="400">

Proposing Tag of Flag (ToF) as a game challenge with quadrupeds carrying an arm. The goal is to capture the flag from the back of the opponent's quadruped.

A key feature of ToF is that leg and arm controls are modular. Any combination of human and autonomous control is welcome: two operators controlling the legs and arm separately, one operator controlling both, a human-controlled robot with a autonomous legs or arm, or a fully autonomous robot. Even voice control through an LLM is encouraged!

This flexibility could allow participants with different skills and levels of experience to approach the same challenge. In developing winning strategies, this game could foster multiple engineering disciplines that benefit the robotics community. 

I believe this game has the potential to be **an educational experience with a spectacular competitive challenge, as well as a long-term open research platform with a worthwhile common goal.** One possible long-term goal is to train a reinforcement learning (RL) agent to compete against human operators and learn to win at ToF. My hope is that it could eventually develop into something resembling AlphaGo or AlphaStar, but with the added challenge of sim-to-real transfer.

The following rules are suggested as a starting point. The details are only intended to minimize exceptions and keep the games fun and fair.

## V0 Rules

### Arms and legs: exploring a world of strategies in this robot game. Engineer and control to win!

### Goal

The goal is simple: two teams each control a quadruped, starting with a flag mounted on its back. A team wins by either removing the opponent's flag from its mount, by any means, or forcing the opponent's robot out of the arena

### Arena/flag

  * Arena: a 1.5 m x 2 m picnic blanket (for example, [Amazon](https://www.amazon.de/Blanket-Waterproof-Portable-Sandproof-Insulated/dp/B0BZFPB2CX)). The robot exits the arena if one foot lands outside the arena
  * Starting position: long, opposite ends of the arena facing each other
  * Front direction: the direction that faces the opponent in the starting position
  * Resting stance: the default robot stance when the robot is just turned on without touching the controllers
  * Height baseline: the top of the battery
  * Flag standard: a 38 cm tall survey flag, with a pole diameter of 1.5 mm (for example, [Amazon](https://www.amazon.de/Assembly-writeable-landscaping-weatherproof-measuring/dp/B0BGSCJXCQ)). The pole is typically a flexible metal rod, which prevents excessive drag on the robot and damage to the flag mount. Probably best to get from a referee if available because the pole could be a bit bent, or remember to bring a pair of pliers to bend it back
  * Flag-mount standard: The flag mount should be made of PLA but can have any shape, provided that it incorporates a blind cylindrical clearance hole with an internal diameter of at least 3 mm and a depth of no more than 30 mm. The 1.5-mm-diameter flag pole should be loosely inserted into this clearance hole without clamping or fastening. No solid structure should extend above the top of the clearance. 
  * Flag-mount position: The top of the clearance hole should be no more than 160 mm above the height baseline. The center of the clearance should be no more than 80 mm horizontally from the arm's base servo. The clearance-hole axis must point vertically upward in the resting stance. The flag-mount should be stationary relative to the robot body. Only one flag-mount is allowed to be mounted on the robot at a time, and it cannot change position upon seeing the opponent's robot
  * Please bring spare flag-mounts. Don't want broken flag-mounts for disqualification

The following are flag mount examples with the cross-section showing the blind cylindrical clearance hole; other parts of the design are unrestricted:

<img src="https://github.com/SphericalCowww/tag_of_flag/blob/main/flagMountRef_CAD.png" height="200"> <img src="https://github.com/SphericalCowww/tag_of_flag/blob/main/flagMountRef_photo.png" height="250">

### Robot requirements

  * 4x``N``-DOF quadruped with 1x``M``-DOF arm (DOF: degree of freedom) using ST-3215 servos (including the servo horns). The ``N`` and ``M`` can be any numbers, but the budget should be controlled to < 1000 EUR. See the "Budget calculation" section for details. 
    - For the arm, let's always keep the gripper: at least 1 DOF should be reserved for a gripper at the end effector of the arm. No hook or sharp structure on the arm
    - For V0, only 1 arm is allowed, so only 1 base servo is used and is daisy-chained until the gripper
    - While belly on the ground is available in the game, the robot must demonstrate walking capability on 4 legs with only the feet touching the ground
    - Untethered using batteries
  * Printed with PLA or its variants for all its support parts, but otherwise free to design any parts 
    - Bolts+nuts+washers, heat-set inserts, and glue are all allowed, but only for connections
    - Allow bearings and the linkages/spacers between bearings to be non-PLA materials, but again only for connections
    - Allow gears to be non-PLA materials, but again only for connections
    - Allow strings, ropes, and springs to be non-PLA materials, but again only for connections
    - Allow insulation tapes, Kapton tapes, heat-shrink, wire wrappers, and zip ties. Other tape types are not allowed (let's skip duct tape, shall we? They are too strong)
    - No non-PLA gripping materials, such as rubber or adhesives, are allowed on the feet. Traction may only be improved through 3D-printed structures. This rule is intended to prevent excessive torque on the joints during robot-to-robot contact, ensuring mechanical safety while preventing the game from becoming a traction competition
    - Considering the shielding dimension, the PLA structures cannot be built to be taller than the mounted flag-mount on the robot; no part should be covering or overlapping with the line of sight of the flat insert. The only exception will be the moving parts of the arm. Moreover, the opponent must be able to have a complete grasp of the flag from at least one direction of the robot
    - The only exception with PLA would be the photosensitive resins directly from the SO-101 suppliers, which could be relatively fragile 
  * Control software is completely unrestricted, including the operating system, software framework, gait generation, teleoperation, automation, and reinforcement learning methods
      
Run the robot and use the following to check if the domain is properly set (default is SUBNET, which connects all local networks):

    sudo cat /proc/$(pgrep -f '/joy/joy_node' | head -n 1)/environ | tr '\0' '\n' | grep -E 'ROS_DOMAIN_ID|ROS_AUTOMATIC_DISCOVERY_RANGE'

  * Sensors such as IMU, camera, and LIDAR are all allowed up to the budget, but watch out for potential damages
  * The electronic boards must be covered by PLA protection at least from the top
  * Custom PCBs for computational purposes are not permitted. Custom PCBs for power distribution, voltage conversion and power management are allowed and do not count towards the budget.
  * No wheels by default
  * No projectiles

#### Controller requirements

  * The controller setup is not price-limited; its scope is defined by the items specified in the Budget Calculation section
  * The controllers should be remote
  * During the game, the human operators should stand at least 1 m away from the arena
  * Please don't let the controller run out of power

#### Recommendations

  * Standard ``N = 3`` and ``M = 6``, or a 12-DOF quadruped with a 6-DOF arm such as the SO-101 follower
  * ROS 2 (Robot Operating System 2) and/or [LeRobot](https://github.com/huggingface/lerobot) are highly recommended for easier integration with existing robotics hardware and software
  * Raspberry Pi 5 running Ubuntu 24.04 and ROS 2 Jazzy as the reference platform

### Game rules

  * The following are NOT allowed in deliberate damage to the opponent's robot:
    - No tripping/bending/twisting on the legs
    - No poking/smashing on the electronic boards/battery protections
    - No poking/smashing on the sensors
    - No pulling on the wires (must force pause when accidentally tangled)
    - ... to be exhausted
    - Accidental actions will be warned. Deliberate and repeated accidental actions will result in disqualification
  * The body-to-body contact is permitted. The arm-to-body contact is only allowed on the PLA parts; when in doubt, don't do it, as this is for far extended PLA structures. Deliberate arm-to-leg contact is prohibited
  * Recommended starting sequence to check controller interference: each side stands up and rests one after another, then stands up and rests together
    - No interference with the communication, control, or software systems, including hacking or jamming
    - No interference with the human controllers in any way
  * Each game times out after 5 min:
    - If the servo stalls or the PLA parts break (flag-mount included) during this time, the human controller cannot intervene until the game ends. Early resignation call is possible for a reset
    - If the sensors break, can call to pause the game to judge whether to continue or not
    - If the wire falls off, can call to pause the game to reconnect the wires
    - If the controllers lose control, can call to pause the game to judge whether to continue or not
    - The pause can be resumed by going back to the starting position without restarting the timer. In a refereed game, repeated false pauses could introduce a 5-second delayed-start penalty determined by the referee
    - If both sides agree, like if both sides have PLA parts break and servos stall, the game can be called to reset before 5 min, including resetting the timer
    - If after 5 min no side wins, the game resets. Can restart robot and/or fix broken PLA parts in between
    - A best-of-5 as standard. During the full duration of these games, the battery cannot be recharged. For extended draws, the side whose battery runs out first, such that the controller communication is lost, loses

#### Specification References

  * The [CD-14A](https://github.com/SphericalCowww/CubicDoggo_14A) reference robot is around 30 cm wide and 40 cm long, with the baseline height at 5.5 cm in resting stance and at 14 cm in standing stance
  * The payload of the legged robot is more than 1 kg (tested without the arm: [Reddit](https://www.reddit.com/r/robotics/comments/1xh34ti/cubic_doggo_update_wouf_walking_with_1kg_22lb/)), with the SO-101 follower being roughly 700 g
  * The ST3215 arms are sufficiently strong to perform fall recovery ([YouTube](https://www.youtube.com/watch?v=7jL_RsCp8SE)), so toppling over does not automatically lose the game as long as the flag stays inside the flag mount
  * The endurance of the battery can last for almost 2 hours in a normal walking gait with the arm extended ([YouTube](https://www.youtube.com/watch?v=vi6JhLjWNY8)), so the battery constraint is likely not relevant
  * The flag on the pole is actually rather stable; it likely needs the opponent robot's gripper to lock onto the pole, then pull or swipe to the side to remove (tested without opponent: [Reddit](https://www.reddit.com/r/ROS/comments/1xr150k/tag_of_flag_the_concept_demo/)). In other words, losing the flag by walking is unlikely, but it can be lost by the robot toppling over or being knocked off by the player's own arm
  * The first-ever arm-to-arm leg-to-leg match has been played ([Reddit](https://www.reddit.com/r/TagofFlag/comments/1yeaa20/the_firstever_match_261204_of_tag_of_flag/)). The game continued after becoming a close-quarters wrestling match before the winner was decided, which shows that the winning condition is well-defined.
  * The first few best-of-5 matches [Youtube](https://www.youtube.com/shorts/0sw7cyot6dc) and [Youtube](https://www.youtube.com/watch?v=ZHz85HEtqww). Despite casual play, the games already demonstrate a variety of ways to win, suggesting that different strategies may emerge over time

### Potential tactics

  * ~~Overarm space: the gripper positioned above the opponent's gripper has a distinct advantage of having a direct line of sight to the flag (because the flag is 38 cm tall), while the gripper underneath is blocked by the opponent robot's body and the trunk of the arm. However, over-extension can result in a large lever and risk toppling the player's own robot over (it has to be very far extended to be toppled by the player's own control, but can potentially be induced by the opponent's arm, though likely an uncommon event). The meta could revolve around poking to contest the overarm space with as little extension as possible and then rushing in to capture the flag, which forces the opponent to react~~ Turns out the arms are sufficiently strong to prevent the full extension of the opponent's arm for the line-of-sight advantage to work
  * Use PLA shielding to protect the flag, but note that the vertical height cannot be taller than the flag-mount
  * Use a specially shaped PLA arm/gripper, like a crescent-shaped arm
  * Control better manually to bypass the opponent's arm, made possible if the gait is effectively written
  * Use Nav to circle around the opponent
  * Use RL to compensate for the arm extension imbalance
  * Note that no rule says the belly cannot contact the ground, so an "anchor" stance is possible to maximally extend the arm, while risking lowering the flag mount
  * Even if the PLA on a leg breaks, the player is still in the game as long as the flag is still safe

### Budget calculation

The PLA parts, wires and soldering materials, bolts+nuts+washers, heat set inserts, glue, bearings, linkages/spacers between bearings, gears, strings/ropes/springs, tapes, heat-shrink, wire wrappers, zip ties, and gripping material on the feet are not included in the budget consideration. Adapter devices such as voltage converters, USB hubs, and BSMs are also not to be included.

The remaining items are listed below using the euro as a reference, but standardized so they are not influenced by the actual price. The maximum budget is 1000 points. The following is the list to be expanded,

| Devices | Assigned Points | Reference Links | Comments |
| - | - | - | - |
| ST-3215 servos | 25 | | No matter the version |
| Serial bus servo driver board | 5 |  |  |
| Raspberry Pi | 150 |  |  |
| Lithium battery/power bank | 20 |  |  |
| other controller boards | - | - | TBD |
| various sensors | - | - | TBD |

So for CD-07B + SO-101 follower, it's ``(12*25 + 2*5) + (6*25 + 5) + 150 + 2*20 = 655``. Still much room to reach 1000 for the sensors

#### Controller 

There is no budget limit for controllers, but only the following are allowed for controllers,

  * Tables and seats, placed at least 1 m away from the arena
  * Any power sources, be it batteries, power banks, or just plugging into the wall
  * A SO-101 leader arm, or one any other teleoperating arms
  * A Raspberry Pi, or any custom handheld controllers 
  * A remote gaming controller 
  * A smartphone
  * A keyboard
  * A mouse
  * A laptop 
  * A monitor, but bring one that can be easily carried
  * No desktop computers
  * No dedicated GPUs or external GPU accelerators are allowed for computation during a game, including those installed in laptops. Integrated GPUs are allowed

Watch out for interference in general, especially with Bluetooth

### Safety

   * The batteries should be equipped with a battery management system (BMS), check the commercial specification
   * Disabling servo stall shutdown is NOT allowed
   * Recommend bringing a bucket of sand and a pair of long barbecue tongs in case the lithium batteries catch on fire. Preferably with a fire blanket as well; drag the robot on the blanket with the tongs if needed
   * Even if running a Raspberry Pi, please secure its access, especially when connected to a shared network. Using the smartphone's mobile hotspot may be a better option if the cellular signal is strong enough, as it provides a more isolated network environment, reduces exposure to other devices, and may help minimize network interference.

## V0 Tag of Flag: Team Game

  * The rules mostly follow those from the dual match
  * Each team consists of 4 units, which may include Engineer units that are permitted to have wheels:
    - An Engineer unit must be a quadruped with the same required ST3215 servos, even for the wheels (so at least 4 x 2 DOF for legs). It cannot capture opponents' flags, but it is still allowed to pick up fallen flags and remount them onto allied robots or itself. It also cannot push the opponent's robot out of the arena, but it is allowed to block or displace any robot within the arena, provided the Engineer unit's arm is not in contact with the opponent's mounted flag and is not causing the opponent to topple over
    - Each robot can have at most 1 flag mount and 1 mounted flag, including Engineer units. Each robot starts with 1 mounted flag and no other flags in the arena. A robot whose flag is taken remains active on the field. However, a robot exiting the arena is considered _eliminated_: the robot cannot re-enter for the rest of the game, and any flag carried by the eliminated robot is placed back into the arena as a fallen flag, near the edge where the robot exited
    - While Engineer units are specialized to remount a fallen flag, any robots are allowed to remount if it is practical to do so. The flags are non-distinguishable, so the flags can be remounted regardless of which team it originally belongs to. Do note that fallen flags may have bent poles, so need to choose wisely which flags make sense to attempt to remount
    - Any robots are allowed to displace or carry flags by the robot's gripper or on the robot's body. As long as the flag is not in the flag mount, the flag is not considered mounted
    - If the Engineer unit's arm touches an opponent's mounted flag or the arm causes an opponent's robot to topple over, it incurs a _1-minute penalty_: during this penalty, the Engineer must remain in a resting stance at its current location
    - If the Engineer unit pushes the opponent's robot out of the arena, the opposing team may call for a pause. The Engineer unit incurs a 1-minute penalty, and the opponent's robot is directly recovered right on the edge of the arena with the same flag mount status. The criterion is if the Engineer unit is in contact with the opponent's robot when the robot exits the arena
    - If the Engineer unit captures an opponent's mounted flag, the opposing team may call for a pause. The Engineer unit is then considered eliminated, and the opponent's flag is directly recovered. The criterion is that the Engineer unit's arm is in contact with the opponent's mounted flag when the flag is removed
  * Up-to-10-min game. The team with the most mounted flags remaining wins. The game ends early if a team loses all its mounted flags. The flag count difference can be used for Swiss-format ranking
  * A 2 m x 2 m arena [Amazon](https://www.amazon.de/Amazon-Basics-Picnic-Blanket-Waterproof/dp/B07WGHKR2S), potentially need a bigger one
    - Free initial positioning within each team's half of the arena. Robots are placed one at a time, with a coin toss to determine which team places first
    - Can potentially be played on different terrains
  * Multi-robot coordination codes are allowed
  * PLA linkages between robots are not allowed

## V0 Tag of Flag: Roborush League

The league plays the same flag-capturing game, but with wheeled robots. The aim is to push the budget to 100 EUR level, but a cheaper miniature arm may be difficult. 

## References:

- CubicDoggo 07B: Homemade 12-DOF 4-Legged Robot Recipe ([GitHub](https://github.com/SphericalCowww/CubicDoggo_07B))
- adoodevv, so101_ros2 ([GitHub](https://github.com/adoodevv/so101_ros2))
- LeRobot, SO-101 ([HuggingFace](https://huggingface.co/docs/lerobot/en/so101))


