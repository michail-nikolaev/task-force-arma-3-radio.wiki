# API for addon creators

## Faction
It is possible to set default radio classes for the soldiers of some faction.
Example of config entries:

    class CfgFactionClasses
    {
        class faction_class_name
        {
            displayName = "My Faction";
            backpack_tf_faction_radio_api = "some_backpack_radio_class";
            personal_tf_faction_radio_api = "some_personal_radio_class";
            rifleman_tf_faction_radio_api = "some_rifleman_radio_class";
        };
    } ;

## Vehicles
To set radio type in vehicle use following config entry:

    class MyVehicle: LandVehicle {
        tf_RadioType = "some_backpack_radio_class"
    };