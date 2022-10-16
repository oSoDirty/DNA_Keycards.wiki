**Strongrooms & Keycard Crates Loot**

**General Loot Types:**

Following options found in (DNA_Keycards\Loot\General\KeyCard_General_Config.json)

Will list all categories, but only going to explain a few of them as most are literally identical and named just for organization.

**Categories:**

	{
		proprietary,  // No further options, everything in this category will spawn, for multiples of same type, make duplicate entries.
		medical, // A basic category that it really doesn't matter what you use it to spawn.
		food, // A basic category that it really doesn't matter what you use it to spawn.
		drink, // A basic category that it really doesn't matter what you use it to spawn.
		tools, // A basic category that it really doesn't matter what you use it to spawn.
		material, // A basic category that it really doesn't matter what you use it to spawn.
		misc,// A basic category that it really doesn't matter what you use it to spawn.
                valuable // A category that has odds which you define to choose whether or not this category spawns.
	}

Example below for yellow loot, can add additional loot to any category like shown for proprietary.

        {
            "dna_Tier": "yellow",
            "dna_Category": "proprietary",
            "dna_Type": "DNA_Keycard_Yellow_Inactive"
        },
        {
            "dna_Tier": "yellow",
            "dna_Category": "proprietary",
            "dna_Type": "DNA_Keycard_Yellow_Inactive"
        },
        {
            "dna_Tier": "yellow",
            "dna_Category": "medical",
            "dna_Type": "BloodTestKit"
        },
        {
            "dna_Tier": "yellow",
            "dna_Category": "food",
            "dna_Type": "BoxCerealCrunchin"
        },
        {
            "dna_Tier": "yellow",
            "dna_Category": "drink",
            "dna_Type": "SodaCan_Spite"
        },
        {
            "dna_Tier": "yellow",
            "dna_Category": "tools",
            "dna_Type": "Pickaxe"
        },
        {
            "dna_Tier": "yellow",
            "dna_Category": "material",
            "dna_Type": "WoodenPlank"
        },
        {
            "dna_Tier": "yellow",
            "dna_Category": "valuable",
            "dna_Type": "DNA_Keycard_Red_Inactive"
        },
        {
            "dna_Tier": "yellow",
            "dna_Category": "misc",
            "dna_Type": "DNA_Keycard_Blue_Inactive"
        }

**Clothing:**

Following options found in (DNA_Keycards\Loot\Clothing\KeyCard_Clothing_Config.json)

Should be pretty self explanatory, just add multiples as shown, and set them to the desired tier.

        {
            "dna_Tier": "yellow",
            "dna_Helm": "BaseballCap_Blue",
            "dna_Shirt": "Shirt_BlueCheck",
            "dna_Vest": "PressVest_Blue",
            "dna_Pants": "Jeans_Blue",
            "dna_Shoes": "AthleticShoes_Blue",
            "dna_Backpack": "ImprovisedBag",
            "dna_Gloves": "SurgicalGloves_LightBlue",
            "dna_Belt": "",
            "dna_Facewear": "SurgicalMask",
            "dna_Eyewear": "",
            "dna_Armband": "",
            "dna_NVG": ""
        },
        {
            "dna_Tier": "yellow",
            "dna_Helm": "BaseballCap_Red",
            "dna_Shirt": "TShirt_Red",
            "dna_Vest": "PoliceVest",
            "dna_Pants": "Jeans_Black",
            "dna_Shoes": "JoggingShoes_Red",
            "dna_Backpack": "CourierBag",
            "dna_Gloves": "LeatherGloves_Brown",
            "dna_Belt": "",
            "dna_Facewear": "",
            "dna_Eyewear": "",
            "dna_Armband": "Armband_White",
            "dna_NVG": ""
        },

**Weapons:**

Following options found in (DNA_Keycards\Loot\Weapons\KeyCard_Weapons_Config.json)

Again, names should be pretty self explanatory. Just set tier and whether it's a sidearm or main.

        {
            "dna_Tier": "yellow",
            "dna_WeaponCategory": "main",
            "dna_TheChosenOne": "Mp133Shotgun",
            "dna_Magazine": "",
            "dna_Ammunition": "AmmoBox_00buck_10rnd",
            "dna_OpticType": "",
            "dna_Suppressor": "",
            "dna_UnderBarrel": "",
            "dna_ButtStock": "",
            "dna_HandGuard": "",
            "dna_Wrap": ""
        },
        {
            "dna_Tier": "yellow",
            "dna_WeaponCategory": "main",
            "dna_TheChosenOne": "Izh43Shotgun",
            "dna_Magazine": "",
            "dna_Ammunition": "AmmoBox_00buck_10rnd",
            "dna_OpticType": "",
            "dna_Suppressor": "",
            "dna_UnderBarrel": "",
            "dna_ButtStock": "",
            "dna_HandGuard": "",
            "dna_Wrap": ""
        },
        {
            "dna_Tier": "yellow",
            "dna_WeaponCategory": "side",
            "dna_TheChosenOne": "Magnum",
            "dna_Magazine": "",
            "dna_Ammunition": "Ammo_357",
            "dna_OpticType": "",
            "dna_Suppressor": "",
            "dna_UnderBarrel": "",
            "dna_ButtStock": "",
            "dna_HandGuard": "",
            "dna_Wrap": ""
        }

