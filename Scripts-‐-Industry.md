# Before we start 
**As mentioned in CSV part, your plugin must extend from BaseIndustry class to make it work, otherwise it won't.**

# Methods
## apply()

This method is called every second and basically applies all effects of industry like supply/ demand, upkeep, ai core modifiers and special item modifiers.
Keep in mind that the best in usual case is to call _**super.apply(boolean withIncomeUpdate)**_ on VERY BEGINING of apply method you override. Just like in example.



### Example
Here this script applies demand for industry for Heavy Machinery and Metals and applies supply of Electronics , depending on colony size.
Then it checks if there is deficit, if so then it applies penalty to production. Moreover as a bonus let's say it also applies +1 stability buff 

```java
 public void apply() {

        super.apply(true);// We want that our industry income/upkeep updates so we pass true 
        int size = market.getSize();//Retrieve size of colony
        demand(Commodities.HEAVY_MACHINERY, size - 2);//apply demand on index 0 for Heavy Machinery
        demand(Commodities.METALS, 4 + size - 2);//apply demand on index 0 for Heavy Metals
        if(size<5){
            supply(AoTDCommodities.ELECTRONICS,1);//apply supply on index 0 for Electronics : 1 if size of colony is less than 6
        }
        else{
            supply(AoTDCommodities.ELECTRONICS,market.getSize()-3);//apply supply on index 0 for Electronics : size of colony - 3 when colony size is greater or equal to 6
        }
        Pair<String, Integer> deficit = getMaxDeficit(Commodities.METALS, Commodities.HEAVY_MACHINERY);
        int maxDeficit = size - 3; // to allow *some* production so economy doesn't get into an unrecoverable state
        if (deficit.two > maxDeficit) deficit.two = maxDeficit;
        applyDeficitToProduction(2, deficit,
                AoTDCommodities.ELECTRONICS);
        if (!isFunctional()) {
            supply.clear();
            unapply();
        }
      market.getStability().modifyFlat("id_of_source), 1, "Bonus Example");
    }
```
## unapply()
Unapply method is the reverse of the apply method, it basically removes all modifiers like income, supply demand etc etc.
It's good to use it if your industry applies modifiers:
1. Hazard Rating modifiers.
2. Market Income modifiers.
3. Colony growth modifiers.
4. Production of all industries (To this how you can influence production of industry without overriding its class we will go through later).

For supply and demand it's not needed, unless you do it in a different way, where it will be mentioned later.(We basically call **super.unapply();**)

For now on let's keep that you use supply and demand methods in your industry plugin class.


**Order in which functions are called are**

unapply();

apply();
### Example
Here we unapply that stability bonus 
We do this because if we won't include it , then after deleting industry this modifier stays **permamently**
```java
  public void unapply(){
        super.unapply();
        market.getStability().unmodifyFlat("id_of_source");
    }
```
## reapply()
As the method name suggests, reapplying the effects. Basically calls first unapply and then apply method 
## applyAICoreModifiers()
This method is used to apply AI core modifiers that can be specified in those functions, without overriding base ones, like for example Alpha core being able to give you +1 to production.
```java
	protected void applyAlphaCoreModifiers() {}
	protected void applyBetaCoreModifiers() {}
	protected void applyGammaCoreModifiers() {}
	protected void applyNoAICoreModifiers() {}
```
But let's talk about other AI core methods that they apply.
If you would want to make your industry for example to be able to handle other ai cores this method either must be overridden or after calling **super.apply();** in apply method of your industry like this:
```java
public void apply() {
  super.apply(true);
 applyCustomAICoreModifiers();
```
## updateAICoreToSupplyAndDemandModifiers()
In this method there are applied modifiers for supply and demand that came with AI cores 
If for example you want to change how for example gamma core behaves for your industry it's necessary you override this function.
For example that alpha core does not increase production of commodities but does sth different, or that gamma core does not reduce demand by -1
## addAiCoreSection()
This method like applyAICoreModifiers calls 4 different methods:
* addAlphaCoreDescription(TooltipMakerAPI tooltip, AICoreDescriptionMode mode)
* addBetaCoreDescription(TooltipMakerAPI tooltip, AICoreDescriptionMode mode)
* addGammaCoreDescription(TooltipMakerAPI tooltip, AICoreDescriptionMode mode)
* addUnknownCoreDescription(TooltipMakerAPI tooltip, AICoreDescriptionMode mode)

Those methods are called to give you a description of what AI core does when you want to assign and when it is assigned depending on which AI Core you assigned.
You have a fourth function called addUnknownCoreDescription which basically you can use to add custom descriptions to custom AI cores.

### Example 
In this example i have overriden **updateAICoreToSupplyAndDemandModifiers** so Alpha core gives +3 not +1 bonus to production
I am using method addAlphaCoreDescription(); as basically all methods will follow the same logic 
```java
	protected void addAlphaCoreDescription(TooltipMakerAPI tooltip, AICoreDescriptionMode mode) {
		float opad = 10f;
                int SUPPLY_BONUS = 3;
		Color highlight = Misc.getHighlightColor();
		
		String pre = "Alpha-level AI core currently assigned. ";
		if (mode == AICoreDescriptionMode.MANAGE_CORE_DIALOG_LIST || mode == AICoreDescriptionMode.INDUSTRY_TOOLTIP) {
			pre = "Alpha-level AI core. ";
		}
		if (mode == AICoreDescriptionMode.INDUSTRY_TOOLTIP || mode == AICoreDescriptionMode.MANAGE_CORE_TOOLTIP) {
			CommoditySpecAPI coreSpec = Global.getSettings().getCommoditySpec(aiCoreId);
			TooltipMakerAPI text = tooltip.beginImageWithText(coreSpec.getIconName(), 48);
			text.addPara(pre + "Reduces upkeep cost by %s. Reduces demand by %s unit. " +
					"Increases production by %s unit.", 0f, highlight,
					"" + (int)((1f - UPKEEP_MULT) * 100f) + "%", "" + DEMAND_REDUCTION,
					"" + SUPPLY_BONUS);
			tooltip.addImageWithText(opad);
			return;
		}
		
		tooltip.addPara(pre + "Reduces upkeep cost by %s. Reduces demand by %s unit. " +
				"Increases production by %s unit.", opad, highlight,
				"" + (int)((1f - UPKEEP_MULT) * 100f) + "%", "" + DEMAND_REDUCTION,
				"" + SUPPLY_BONUS);
	}
	
```
## # supply() and demand()
Those two are basically the same functions but first one gives supply of commodities and second gives demand for certain commodities. Both of those have 4 different versions. Same goes with supply so we will discuss only demand here
```java
public void demand(String commodityId, int quantity){
demand(0, commodityId, quantity, BASE_VALUE_TEXT);
}

public void demand(String commodityId, int quantity, String desc) {
 demand(0, commodityId, quantity, desc);
}



public void demand(int index, String commodityId, int quantity, String desc) {
 demand(getModId(index), commodityId, quantity, desc);
}



public void demand(String modId, String commodityId, int quantity, String desc) {
		//quantity -= demandReduction;
		// want to apply negative numbers here so they add up with anything coming in from market conditions
		if (quantity == 0) {
			getDemand(commodityId).getQuantity().unmodifyFlat(modId);
		} else {
			getDemand(commodityId).getQuantity().modifyFlat(modId, quantity, desc);
		}
		
		if (quantity > 0) {
			if (!demandReduction.isUnmodified()) {
				getDemand(commodityId).getQuantity().modifyFlat("ind_dr", -demandReduction.getModifiedInt());
			} else {
				getDemand(commodityId).getQuantity().unmodifyFlat("ind_dr");
			}
		}
	}

```
*  First one calls basically second one
*  Second one calls third one 
*  And third one calls forth one 

### Differences:

**Using the first version: You apply demand with modId which equals.**

**modId = "ind_" + id+index;**

so basically using first versions leads to that final version of your function is called like this 
```java
demand(“ind_aotd_research_facility_0”,"commodityID", 1,BASE_DESCRIPTION )
```
So demand is applied under id of ind_aotd_research_facility_0 of commodity of “commodity”ID in number of 1, and that demand has basic description.

Because that certain demand is under id that has been generated automatically we don't need to call in unapply to delete that demand, as it is cleared automatically when called super.unapply();


**Using second version of demand will get us such results** 
```java
demand(“ind_aotd_research_facility_0”,"commodityID", 1,"Description" )
```
The only thing that changed is that this demand now has a custom description of your liking.

**Using third version lets say we will use index 2 will results followin**g 
```java
demand(“ind_aotd_research_facility_2”,"commodityID", 1,"Description" )
```
It will apply demand of same commodity but to different index so in theory industry have two different demands for same commodity (and then they are summed)

**If you use directly fourth version although**

```java
demand(“custom_id”,"commodityID", 1,"Description" )
```
Then your id is custom and it's not a generic ID. **You MUST THEN SPECIFY IN UNAPPLY SECTION TO BASICALLY DO THIS.**
```java
 getDemand(commodityId).getQuantity().unmodifyFlat(customID);
```
Its the same as with stability in **unapply example**.

## getSupply(String commodityId) and getDemand(String commodityId)
Those functions are used by the base industry to get supply or demand of certain industries and change them. Those functions will never cause **NullPointerException **as when you call to get supply of a commodity that does not exist it creates supply for that commodity but in quantity of 0.
	
But remember you must also have a way to unapply that supply/demand as if you won't do it and apply that once and for example that one script/industry/market condition that gave bonus will stay forever.

## getAllSupply() and getAllDemand()

Same as functions before but they return all supply/demand that their value (of production or demand ) is greater than 0.
I personally use both of those functions to influence other industries. For example, let's say that my industry is some kind of logistic center that gives +1 to production for ALL industries in the market because I can iterate through every supply and by modifyFlat function, add +1 to commodity production.
* getSupply(String commodityId).getQuantity.modifyFlat(String id, int quantity, String desc);
* getSupply(String commodityId).getQuantity.unmodifyFlat(String id);


* getDemand(String commodityId).getQuantity.modifyFlat(String id, int quantity, String desc);
* getDemand(String commodityId).getQuantity.unmodifyFlat(String id);

	
From getQuantity method you basically need to memorize 4 of those as those are used to apply supply/ demand to industries (i mean if you used supply demand we discussed earlier this is code that executes and makes that supply/demand is added) 
By using this manually you have full control of certain supply/demand for every industry.
### Example 
Applying industry that gives +1 production to all industries on same market 
```java
 @Override
    public void apply() {
        super.apply(true);
        float income = this.market.getGrossIncome();
        this.getUpkeep().modifyFlat("tri_tachyon_mendling",income*0.15f,"Tri Tachyon Cut");//Here i apply that upkeep of this industry is always 15% of market income (To make it , so this is not modified by market modifiers that lowers upkeep you most set in industries.csv upkeep to hold no value)
        for (Industry industry : market.getIndustries()) {
            for (MutableCommodityQuantity mutableCommodityQuantity : industry.getAllSupply()) {
                mutableCommodityQuantity.getQuantity().modifyFlat("tri_tachyon_mendling",1,"Tri Tachyon Investment");//Addding that +1 bonus 
            }

        }
        this.market.getStability().modifyFlat("tri_tachyon_mendling",1,"Tri Tachyon Influence");//again adding stab bonus 
    }

    @Override
    public void unapply() {
        super.unapply();
        this.getUpkeep().unmodifyFlat("tri_tachyon_mendling");//removing upkeep 
        for (Industry industry : market.getIndustries()) {
            for (MutableCommodityQuantity mutableCommodityQuantity : industry.getAllSupply()) {
                 mutableCommodityQuantity.getQuantity().modifyFlat("tri_tachyon_mendling",1,"Tri Tachyon Investment");//removing bonus for poduction
            }

        }
        this.market.getStability().unmodifyFlat("tri_tachyon_mendling");//removing stab bonus 
    }
```
## getIncome() getUpkeep() 
Both of those functions return objects of **MutableStat**, one responsible for income of industry and the second for upkeep of industry.
## getMaxDeficit(String … commodityId's)
This method returns the sum of the deficit of commodities that industry demands. It can be used in this method:
**applyDeficitToProduction(int index, Pair<String,Integer> deficit,String … commodities)**

## applyDeficitToProduction(int index, Pair<String,Integer> deficit,String … commodities)

So basically what it does is it lowers supply of commodities by the amount of deficit you have. For example having a deficit of one food, one drug will cause a deficit equal to 2.

**Be careful though if you use supply(“commodity_id,3) you are using index 0 for supply**

**If you use applyDeficitToProduction and pass in argument also index 0 then you are gonna override that supply ,  making it either 0 or - deficit** 
## isAvailableToBuild ()
This method is used to validate if an industry can be built on the market or not.
## showWhenUnavailable()
This method is used to hide industry in addIndustryorStructure menu if **isAvailableToBuild()** will return false.
## getUnavailableReason()
This method returns a string that is a reason why industry can’t be built. Its shown when you hover over industry to see reason why it can’t be built 
## isFunctional()
This method returns if industry is functional**( not disrupted, not being built, not upgrading)**
## isHidden()
Checks if the industry is hidden(not visible to the player on colony NOT IN THE MENU OF BUILDING)
## setHidden(boolean hidden)
Sets if the industry is hidden or not (not visible to the player on colony NOT IN THE MENU OF BUILDING)
## setDisrupted(float days) 
Sets for how long the industry is disrupted.
## isDisrupted()
Checks if the industry is disrupted
## canBeDisrupted()
Checks if industry can be disrupted.
## getDisruptedDays()
Gets the current amount of days remaining till the industry will be functional.
## getPatherIntrest()
This method calculates how much your industry calculates interest in the Luddic Path, which makes for example cells to appear much quicker, affect Colony threat etc etc.
## getBuildingProgress()
Gets current building progress of building 0 = 0%, 1=100%.
## setBuildingProgress(float progress) 
sets current building progress of building 0 = 0%, 1=100% 
## notifyBeingRemoved(MarketInteractionMode, boolean forUpgrade)
For me one of very important methods if your industry adds submarkets that storage things 
This method is called when industry is removed. It's used for example to move colony items and ai cores to magazines upon shutting down industry.
## getAiCoreId()
Return id of AI core currently installed in industry.
## setAiCoreId(String aiCoreId)
Sets industry ai core to one passed in argument of function.
## canInstallAICores()
Decides if industry can use AI cores.
## getSpecialItem()
Return instance of SpecialItemData (In other words an item that is currently installed in industry).
## setSpecialItem(SpecialItemData special)
Sets industry special items to that one passed in argument.
## getBuildingOrUpgradeProgressText()
This is used to display text when industry is being constructed etc etc right here!

![image](https://github.com/Kaysaar/Campaign-Layer-Wiki/assets/95719616/464fe5b1-dc93-4f57-b2f0-a279f018c1fa)
## getBuildCostOverride()
gets you override for building cost.
## setBuildCostOverride(float days)
Set override for building cost
So for example you set that cost is lowered on worlds with such market condition, or its specific cost:
## createTooltip(IndustryTooltipMode mode, TooltipMakerAPI tooltip, boolean expanded)

This method is responsible for creating a tooltip that gives you information about industry.

![image](https://github.com/Kaysaar/Campaign-Layer-Wiki/assets/95719616/2cd6d35a-3e59-4ebc-be95-08dbfa20b748)
Honestly I don't recommend using that method unless you really wanna create different tooltips. Also makes it incompatible with WhichIndustry. Use those methods instead

## addPostSupplySection(TooltipMakerAPI tooltip, boolean hasSupply, IndustryTooltipMode mode)
adds tooltip section right under supply section
## addPostDemandSection(TooltipMakerAPI tooltip, boolean hasSupply, IndustryTooltipMode mode)
adds tooltip section right under demand section
## addRightAfterDescriptionSection(TooltipMakerAPI tooltip, boolean hasSupply, IndustryTooltipMode mode)
adds tooltip section right under description section
## addPostDescriptionSection(TooltipMakerAPI tooltip, boolean hasSupply, IndustryTooltipMode mode)
adds the tooltip section right under specifications like how much it will cost to build and how much time it will take.
## addStabilityPostDemandSection(TooltipMakerAPI tooltip, boolean hasSupply, IndustryTooltipMode mode)
adds tooltip section right under demand which describes stability modifiers 
## addPostUpkeepSection(TooltipMakerAPI tooltip, boolean hasSupply, IndustryTooltipMode mode)
adds tooltip section right under upkeep section
## addInstalledItemsSection(TooltipMakerAPI tooltip, boolean hasSupply, IndustryTooltipMode mode)
Add tooltip after the demand section that describes what items are installed: colony items and ai cores.
## addImprovedSection(TooltipMakerAPI tooltip, boolean hasSupply, IndustryTooltipMode mode)
Add tooltip after addInstalledItemsSection that describes effects of improving industry with story points (shown when industry is improved).
## getStabilityPenalty()
Calculates penalty for stability caused for example by deficit of certain commodity 
## getStabilityAffectingDeficit ()
Get deficit of commodity that you specified, which it’s lack will cause stability penalty.
## getMarket()
This method returns an instance of marketAPI, where the industry is located. This is why industries can not only influence itself, but entire market, which means it can affect 
Market Conditions:
Hazard Rating
Colony Growth
Income Mult 
Upkeep Mult 
# Supply/demand/income/upkeep of all industries on certain market
Due to that industry can even affect multiple markets, even more industries and other things if you know what you are doing.
Influencing things is the same as with industry, getHazard(), getIncomeMSuult(), getUpkeepMult(), getIndustries(), getIndustry(industry_id).
Rest Methods are self explanatory that you only need to look in code.

_**(I know the same can be said in industries but I really wanted to focus there on all functions I mainly use, same goes with market api. Here I focus on functions that I mainly use when adding Market Condition or Industry).**_

	
**Note: Only Difference here is influencing population growth as this is kinda different story (I'll add an explanation when I really wanna do it).**

# Summary

Those are methods, that I think are widley used, and knowing them will be benefitial for you, when you will embark on creating your own unique industry




