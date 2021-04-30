## Block guild invites

Blocks all incoming guild invites. You will still hear the sound and a chat message will be posted, but you will not see an invite window pop up. This one was actually a bit nifty as the goblin seems to get the event before the blizzard frame does.

```lua
-- OnEvent: GUILD_INVITE_REQUEST
GuildInviteFrame:UnregisterEvent("GUILD_INVITE_REQUEST");
GuildInviteFrame:Hide();
DeclineGuild();

local event, player, guild = ...;
print(("Declined guild invite from %s"):format(guild))
-- delete the two lines above if you don't need/want a message posted

self.Frame:SetScript("OnUpdate", function(self)
   GuildInviteFrame:RegisterEvent("GUILD_INVITE_REQUEST");
   self:SetScript("OnUpdate", nil);
end);
```

## Spell interrupt barker

Sends a chat message each time you successfully interrupt an enemy

```lua
-- OnEvent: COMBAT_LOG_EVENT_UNFILTERED
local e,_,event,_,src,_,_,_,_,t,_,_,_,_,_,_,sp = ...
if event == "SPELL_INTERRUPT" and src == self.Me then
    self.Me = self.Me or UnitGUID("player");
    SendChatMessage(("Interrupted %s of %s"):format(sp, t),"SAY");
end
```

## Hide death popup after reload

```lua
-- OnLoad: true
if not UnitIsDead("player") then
    StaticPopup1:Hide()
end
```

## Map coordinates

Shows coordinates on world-map

```lua
-- Name: Map Coordinates
-- Description: Shows player coordinates on the map
-- Prototype: true

local f1 = "%1.1f / %1.1f";
local f2 = "%1.1f / %1.1f|n(%1.1f / %1.1f)";

local self = ...;
local gf,map = self.Frame,WorldMapDetailFrame;
local lastx, lasty, cx, cy = -1, -1, -1, -1;

local coord = map:CreateFontString(nil,"OVERLAY","GameFontNormalLarge");
coord:SetPoint("BOTTOM", map, "BOTTOM", 0, 8);
coord:SetTextColor(GameFontNormal:GetTextColor());

-- This is the actual code that is run to update the position
gf:SetScript("OnUpdate", function()
    local x, y = GetPlayerMapPosition("player");
    if map:IsMouseOver() then
        local s,left,bottom,w,h = map:GetEffectiveScale(),map:GetRect();
        local cx, cy = GetCursorPosition();
        -- Calculate coordinates relative to frame
        cx, cy = (cx/s - left) / w, (bottom+h - cy/s) / h;
        coord:SetText(f2:format(cx*100,cy*100,x*100,y*100));
    elseif x ~= lastx and y ~= lasty then
        coord:SetText(f1:format(x*100, y*100));
    end
end)

-- Hides / Shows the overlay when the Goblin is
-- disabled or enabled
gf:SetScript("OnHide", function() coord:Hide() end);
gf:SetScript("OnShow", function() coord:Show() end);

-- Just return an empty function to satisfy the prototype
return function() end;
```