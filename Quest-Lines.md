## Feral Legion Legendary

```lua
-- Name: QL Feral
local qq = function(seq, id, desc)
    local title = desc
            or C_QuestLog.GetTitleForQuestID(id)
            or "try again?";
    local isCompleted = C_QuestLog.IsQuestFlaggedCompleted(id)
            and "|cff00ff00done|r" or "____";
    print(("%s. [%s] |cffffaa00|Hquest:%d:-1|h[%s]|h|r")
            :format(tostring(seq), isCompleted, id, title));
end

qq("?", 44326, "daily dreamway event roll");
qq("D", 44330, "Duskwood owlcat stone touched");
qq("D", 44329, "Duskwood owlcat stone active");
qq("H", 44332, "Hinterlands owlcat stone touched");
qq("H", 44328, "hinterlands owlcat stone active");
qq("F", 44331, "Feralas owlcat stone touched");
qq("F", 44327, "Feralas owlcat stone active");
```