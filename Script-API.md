## API Index

* [fn_updateLRDialogToChannel](#fn_updateLRDialogToChannel)



## Functions

#### fn_updateLRDialogToChannel

**Author(s):** [NKey](https://github.com/michail-nikolaev), [L-H](https://github.com/CorruptedHeart)

**Parameters:** 
* 0: STRING - Format to display channel with. Requires %1. (Optional)

**Returns:** Nothing

**Description:** 

Updates the LR dialog to the channel if switched.

**Example:**
```
   // No custom format.
   call TFAR_fnc_updateLRDialogToChannel;
   // Custom format
   ["CH: %1"] call TFAR_fnc_updateLRDialogToChannel;
```