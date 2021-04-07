The EDHM mod, in its current version, lets you set Colors for your Ship Panels and Station Panels using an XML Color Matrix, same as the old way we had to change the default Orange color for ED's HUD.

The settings to let you do this are saved in one file "XML-Profile.ini", the UI app now comes with an easy way to set up this configuration in a visual form.

* You can import XML to the TOP and BOTTOM sections
* Mid section is an Inverted Matrix, so you can NOT import XML there, but u can manually tweak the values
* Mid and Bottom sections depend on the values of TOP section, will change with it, unless that orange 'Lock' gets swiped.
* Mid section doesn't have sliders because Inverted color matrix sometimes give wild values way out of scale. This is pure Linear Algebra, and my friends always said that Math was useless, LOL, who's laughing now?
* Top and bottom sections have their respective Preview images (thanks @Kenjiro ).
* Portrait pictures in both previews will be colored using Middle section values.
* The values of those 3 sections will be saved in the current 'XML-Profile.ini' file.

You can take XML colors from [No2o List](https://forums.frontier.co.uk/threads/no2o-the-definitive-list-of-1-7-2-2-compatible-hud-colour-color-configs-please-add-yours.259311/)

* When you hit "Save and Exits" the changes will NOT impact the game directly, you have to hit the "Apply Theme" button to do so.
* Any changes you had made here will be carried when you create a new Theme Preset.
* When you load an Existing Theme Preset, a new set of configurations will be loaded, be aware of saving your changes before switching Presets.
