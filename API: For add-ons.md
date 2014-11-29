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
            airborne_tf_faction_radio_api = "some_airborne_radio_class";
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
        tf_hasLRradio_api = 1; // 1 = true, 0 = false
    };

You may set isolation level of vehicle. If values more than '0.5' then it is impossible hear outside speech inside the vehicle (in future this value will be used as sound modifier): 

    class MyTankVehicle: LandVehicle {
        tf_isolatedAmount_api = 0.8;
    };

Also, it is possible to overwrite some radio properties for the vehicle (for more details check custom radio guide):

    class MyVehicle: LandVehicle {
        tf_encryptionCode_api = "tf_some_side_radio_code"; // name of variable with default encryption code for radio
        tf_range_api = 50000; // transmitting range of inbuilt radio
        tf_dialog_api = "my_custom_radio_dialog"; // name of dialog for vehicle radio
        tf_dialogUpdate_api = "call TFAR_fnc_updateLRDialogToChannel;"; // update function for dialog
        tf_subtype_api = "digital_lr"; // subtype of radio - affect DSP effects. Valid values are: digital_lr, digital, airborne
    }; 