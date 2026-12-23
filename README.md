FentaCool PVP 1.0.0
Author of this customization — 2Jog
Requires Iris and OpenGL 4.3.

INSTALL
Put the ZIP in .minecraft/shaderpacks and select it in Iris.

SHADER PACK SETTINGS > COLOR SETTINGS > PORTAL
Diagonal Gradient blends the primary color at the bottom left into the night
color at the top right. Both ends have equal opacity by default. Turn it off
for the original animated texture. The first frame uses a uniform midpoint tint
while the shader records the opening.

SHADER PACK SETTINGS > COLOR SETTINGS > COLOR PALETTE
OG  Pink and cyan
Joyful  Peach and lime
Joker  Green and purple
Jolly  Red and green
Swe  Yellow and blue
Ultrakill  Red and cyan
Custom uses your two hue sliders. Saturation applies to all palettes.
Choose OG with both saturation sliders at 100% to restore the original colors.

Palette saturation ranges from 0 to 200% with 100% as the default.

COLOR SETTINGS > ENTITY OUTLINES
Match Palette is on by default. Auto uses the primary for hostile mobs and
projectiles, the secondary for passive mobs and a blend for neutral mobs.
Players default to Secondary, the night color. Items default to White.
Passive outlines and Distant Glow Boost are off by default.
Switch Match Palette off for classic Auto colors. Individual overrides persist.

LIGHTING > LIGHT BLENDING
FPS uses Light, Medium uses Balanced, High uses Soft, and OVERDOSE uses Full.
Potato disables colored lighting. Adjust White Star Glow under Sky & Clouds.
Stars share both colors with the End portal and work without bloom.

MATERIALS > WAVING PLANTS
Medium, High and OVERDOSE enable wind. Adjust Waving Strength for nearby foliage.

QUALITY
Potato    Neutral lighting and flat water. Sky, clouds, stars and fog enabled.
FPS       Default. Water waves, full sky reflections and entity outlines.
Medium    1024px shadows, bloom, TAA, waves and puddles.
High      1536px colored shadows, ambient occlusion, caustics and terrain reflections.
OVERDOSE  Longer shadow range, finer AO and reflections, light shafts and stronger bloom.

FOG & WEATHER > RAIN & SNOW DENSITY
65% by default. Set to 100% for the previous density. Opacity stays independent.
Iris particle IDs give water the rain palette and flames their light-source color.
All presets keep a fixed quarter of the rain impacts after weather density.
This reduction does not change puddle rings or falling rain.
Without Iris particle IDs the shader estimates particle types from sprite colors.
Blue splashes from other sources can also be thinned in rain on these builds.

Enchanted gear uses the night color in dim glints and the primary color at the brightest part of the shimmer.

PvP controls in Shader Settings > PvP. Player outlines also under Color settings > Entity outlines. Particle types need Iris particle IDs or the optional compatibility sprites. Near opacity is camera-based.

PvP > Combat Visibility Mode suppresses visual clutter without resetting your profile. Clean Hurt Tint scales the red entity overlay. Near opacity affects all particles close to the camera. Vanilla explosion detection estimates untagged particles from their tint, brightness and size.

Combat Visibility Mode defaults to on for Potato and FPS, and off for Medium, High and OVERDOSE. Toggle it in PvP.

PvP > Held Opacity adjusts first-person hands and held items independently for Combat Visibility on and off.

