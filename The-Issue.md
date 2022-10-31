Since the 10.0.0 pre-patch release the AH now taints the player's bags on the second opening of the AH if you used an addon tab on the previous opening. This persists after the AH was closed and into combat. This wasn't the case before pre-patch 

![ah taint](https://user-images.githubusercontent.com/60280559/199046009-93f4b64a-912f-41fc-bd05-e73d05c5b92e.gif)

# Lua code to replicate
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_INTERACTION_MANAGER_FRAME_SHOW")
frame:SetScript("OnEvent", function(_, eventName, panelType)
  if eventName == "PLAYER_INTERACTION_MANAGER_FRAME_SHOW" and panelType == Enum.PlayerInteractionType.Auctioneer then
    frame:SetScript("OnEvent", nil)

    -- This is fine
    local tab = CreateFrame("Button", "DemoBrokenAHTab", AuctionHouseFrame, "AuctionHouseFrameDisplayModeTabTemplate")
    tab.frameRef = CreateFrame("Frame")
    tab.displayMode = {tab:GetName()}
    tab:SetText("Demo")
    -- This line triggers the error on the next AH open if the tab was selected
    -- before.
    PanelTemplates_SetNumTabs(AuctionHouseFrame, #AuctionHouseFrame.Tabs)
    PanelTemplates_DeselectTab(tab)

    AuctionHouseFrame[tab:GetName()] = tab.frameRef
    AuctionHouseFrame.tabsForDisplayMode[tab:GetName()] = #AuctionHouseFrame.Tabs
  end
end)
```