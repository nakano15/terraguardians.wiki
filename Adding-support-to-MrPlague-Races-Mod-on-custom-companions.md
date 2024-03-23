<pre>
//The script bellow should go to your build.txt.
//Necessary to make the mod loader know those mods are necessary.
modReferences = MrPlagueRaces

//Create a CompanionBase script and set it up like a normal Terrarian companion.
//Check MichelleBase.cs in Companions/Michelle for how to setup a Terrarian companion.

//Place the using scripts bellow on the top of the script file, so the 
//compiler knows scripts from those places will be used.
        using MrPlagueRaces;
        using MrPlagueRaces.Common.Races;

//The companion object needs to be overriden for a custom one, so when the 
//companion is initialized, their race is changed.
//I used Michelle as an example, and made a custom Companion script for her.
        public override Companion GetCompanionObject => new MichelleCompanion();

        //The Companion extending object which "GetCompanionObject" creates a 
        //new object of.
        public class MichelleCompanion : Companion
        {
            protected override void PostInitialize()
            {
                //The "TianicCustomRaces/Wyvarian" is the full name of the race to change 
                //the companion into. If the race full name is correct, the race will be 
                //changed as intended.
                if (RaceLoader.TryGetRace("TianicCustomRaces/Wyvarian", out Race race))
                {
                    this.GetModPlayer<MrPlagueRacesPlayer>().race = race;
                }
            }
        }
</pre>