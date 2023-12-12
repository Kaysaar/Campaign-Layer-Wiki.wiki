# Quick introduction
So for this we will specify that our special item is used in mining, let's say, that this OP version of Mantle Bore that gives whopping +10 to ore production!

We will do 2 variations 

A: Where +10 is applied to all commodities 

B: Where +10 is only applied to CERTAIN commodity

First to make it, so our item have effect on industry we must put it into map which is  : **ItemEffectsRepo.ITEM_EFFECTS**
Here we will put our script, that will make our item work
Also we will be using BoostIndustryInstallableItemEffet class which have constructor like this : 
```java
public BoostIndustryInstallableItemEffect(String id, int supplyIncrease, int demandIncrease) {
		super(id);
		this.supplyIncrease = supplyIncrease;
		this.demandIncrease = demandIncrease;
	}
```

# Variant A 

## Code
```java
    ItemEffectsRepo.ITEM_EFFECTS.put("super_mantle_bore", new BoostIndustryInstallableItemEffect(
                Items.MANTLE_BORE, 10, 0) {
//This part of script adds description to item when you select : Install Item in industry 
            protected void addItemDescriptionImpl(Industry industry, TooltipMakerAPI text, SpecialItemData data,
                                                  InstallableIndustryItemPlugin.InstallableItemDescriptionMode mode, String pre, float pad) {
                List<String> commodities = new ArrayList<String>();
                for (String curr : ItemEffectsRepo.MANTLE_BORE_COMMODITIES) {// This is static list of commodtity id's that are associated with mantle bore
                    CommoditySpecAPI c = Global.getSettings().getCommoditySpec(curr);
                    commodities.add(c.getName().toLowerCase());
                }
                text.addPara(pre + "Increases " + Misc.getAndJoined(commodities) + " production by %s units.",
                        pad, Misc.getHighlightColor(),
                        "" + ItemEffectsRepo.MANTLE_BORE_MINING_BONUS);
            }

//The fun part : This is acutally req part that needs to be  met : Read Req section below 
            @Override
            public String[] getSimpleReqs(Industry industry) {
                return new String[]{"not extreme weather", "not habitable", "not a gas giant"};
            }
        });
```
# Variant B
```java
 ItemEffectsRepo.ITEM_EFFECTS.put(Items.MANTLE_BORE, new BoostIndustryInstallableItemEffect(
                Items.MANTLE_BORE, 0, 0) {
//This method is called in apply method of BaseIndustry
            @Override
            public void apply(Industry industry) {
                super.apply(industry);
                if(industry.getSupply("commodity_id").getQuantity().getModifiedValue()>=0){
                    industry.getSupply("commodity_id").getQuantity().modifyFlat("source_id",10,"FUNNI BONUS");
                }
            }
//This method is called in unapply method of BaseIndustry
            @Override
            public void unapply(Industry industry) {
                super.unapply(industry);
                industry.getSupply("commodity_id").getQuantity().unmodifyFlat("source_id");
            }

            protected void addItemDescriptionImpl(Industry industry, TooltipMakerAPI text, SpecialItemData data,
                                                  InstallableIndustryItemPlugin.InstallableItemDescriptionMode mode, String pre, float pad) {
                List<String> commodities = new ArrayList<String>();
                for (String curr : ItemEffectsRepo.MANTLE_BORE_COMMODITIES) {
                    CommoditySpecAPI c = Global.getSettings().getCommoditySpec(curr);
                    commodities.add(c.getName().toLowerCase());
                }
                text.addPara(pre + "Increases " + Misc.getAndJoined(commodities) + " production by %s units.",
                        pad, Misc.getHighlightColor(),
                        "" + 10);
            }


            @Override
            public String[] getSimpleReqs(Industry industry) {
                return new String[]{"not extreme weather", "not habitable", "not a gas giant"};
            }

            @Override
            public List<String> getRequirements(Industry industry) {
                return super.getRequirements(industry);
            }
        });
```
# Explanation Section
Okey the strangest  think here ( at least for me ) is method getSimpleReq(Industry ind)
Cause you use entire strings as req
By default there are only 9 conditions that can be applied to item 
```java
	public static String NOT_A_GAS_GIANT = "not a gas giant";
	public static String NOT_HABITABLE = "not habitable";
	public static String HABITABLE = "habitable";
	public static String GAS_GIANT = "gas giant";
	public static String NO_ATMOSPHERE = "no atmosphere";
	public static String NOT_EXTREME_WEATHER = "not extreme weather";
	public static String NOT_EXTREME_TECTONIC_ACTIVITY = "not extreme tectonic activity";
	public static String NO_TRANSPLUTONIC_ORE_DEPOSITS = "no transplutonic ore deposits";
	public static String NO_VOLATILES_DEPOSITS = "no volatiles deposits";
	public static String HOT_OR_EXTREME_HEAT = "hot or extreme heat";
	public static String COLD_OR_EXTREME_COLD = "cold or extreme cold";
```
To add additional conditions one methods must be overriden : 
```java
public List<String> getUnmetRequirements(Industry industry)
```
Beside that , that is acutally ... everything about normal colony items 
Things like special modifiers etc will require you knowledge of using MarketAPI





