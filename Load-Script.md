The **Load Script** can be used to run arbitrary Lua code before HealersMate initializes its unit frames. This can be useful to do custom actions, such as editing profile attributes. This feature is a stopgap to technically allow people to customize their UI without directly editing the source code while a user-friendly solution is being worked on.

# How To Open The Load Script

Go to **HealersMate Settings > Customize > Edit Load Script**

# A List Of Custom Scripts
Here you can find a list of scripts you can copy and paste if you desire the behavior. You can use multiple of these in the same Load Script.

## Class-Colored Health Bars
```lua
local profile = GetProfile("Default") -- Replace "Default" with the style you're using
profile.HealthBarColor = "Class" -- Options: "Class", "Green", "Green To Red"
profile.NameText.Color = "Default" -- Makes the name text no longer class-colored
```
## Change Bar Texture
There are a few bar textures available in HealersMate.
| Name | Description |
| - | - |
| Blizzard | The default Blizzard health bar |
| Blizzard Smooth | The default Blizzard health bar, but edited to have no horizontal gradient |
| Blizzard Raid | The Blizzard raid bar from later xpacs |
| Blizzard Raid Sideless | The Blizzard raid bar, but edited with the stretched out sides removed |
| HealersMate | The default HealersMate bar |
| HealersMate Borderless | The HealersMate bar without borders on the top and bottom |
| HealersMate Shineless | The HealersMate bar without the shine in the center |
| HealersMate Shineless Borderless | The HealersMate bar without borders on the top and bottom and without the shine in the center |
```lua
local profile = GetProfile("Default") -- Replace "Default" with the style you're using
profile.HealthBarStyle = "Blizzard Raid Sideless" -- Change to what texture you'd like the health bar to use
profile.PowerBarStyle = "Blizzard Raid Sideless" -- Change to what texture you'd like the power bar to use
```
## Debuff Colorization
This script allows you to change where dispellable debuff colors are shown, or hide it altogether.
```lua
local profile = GetProfile("Default") -- Replace "Default" with the style you're using
profile.ShowDebuffColorsOn = "Hidden" -- Options: "Health Bar", "Name", "Health", "Hidden"
```

## Orientation
Change the direction that the unit frames grow.
```lua
local profile = GetProfile("Default") -- Replace "Default" with the style you're using
profile.Orientation = "Horizontal" -- Options: "Vertical", "Horizontal"
```