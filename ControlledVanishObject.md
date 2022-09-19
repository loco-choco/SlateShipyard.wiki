### Class [ControlledVanishObject](https://github.com/ShoosGun/SlateShipyard/blob/main/CustomShipLib/VanishObjects/ControlledVanishObject.cs)

Inside the `SlateShipyard.VanishObjects` namespace you can find `ControlledVanishObject`. This class is used to make interacting with `VanishVolume`s like the sun, black hole, white hole easier. Basically what it does is, when your object intersects the `VanishVolume` trigger collider, instead of right away deleting your gameobject, it will allow you to choose what happens depending on the type of the `VanishVolume`.

