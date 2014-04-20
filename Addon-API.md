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
**Warning: do not set any config properties in base classes which are defined in not your addon - it may lead to conflicts with other addons.**

To set radio type in vehicle use following config entry (by default backpack side radio used for land vehicles and airborne side air vehicles):

    class MyVehicleWithRadio: LandVehicle {
        tf_RadioType_api = "some_backpack_radio_class";
    };

To set if vehicle have inbuilt radio use:

    class MyVehicleWithRadio: LandVehicle {
        tf_hasLRradio_api = true;
    };

Also, you may set isolation level of vehicle. If values more than '0.5' then it is impossible hear outside speech inside the vehicle: 

    class MyTankVehicle: LandVehicle {
        tf_isolatedAmount_api = 0.8;
    };