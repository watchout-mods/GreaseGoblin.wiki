## Balance of Power Questline
```lua
local qq = function(seq, id, desc)
    local title = desc
            or C_QuestLog.GetTitleForQuestID(id)
            or "try again?";
    local isCompleted = C_QuestLog.IsQuestFlaggedCompleted(id)
            and "|cff00ff00done|r" or "____";
    print(("%s. [%s] |cffffaa00|Hquest:%d:-1|h[%s]|h|r")
            :format(tostring(seq), isCompleted, id, title));
end

qq(1, 43496);
qq(2, 40668);
qq(3, 43517);
qq(3, 43514);
qq(3, 43518);
qq(4, 43519);
qq(5, 43520);
qq(5, 43521);
qq(6, 43522);
qq(6, 43527);
qq(7, 43523);
qq(8, 40673);
qq(9, 43525);
qq(9, 40675);
qq(9, 43524);
qq(10, 40678);
qq(11, 43526);
qq(12, 40603);
qq(13, 40608);
qq(14, 40613);
qq(15, 40672);
qq(15, 40614);
```

## Legionfall Questline
```lua
-- https://www.wowhead.com/quest=46730/armies-of-legionfall
local qq = function(seq, id, desc)
    local title = desc
            or C_QuestLog.GetTitleForQuestID(id)
            or "try again?";
    local isCompleted = C_QuestLog.IsQuestFlaggedCompleted(id)
            and "|cff00ff00done|r" or "____";
    print(("%s. [%s] |cffffaa00|Hquest:%d:-1|h[%s]|h|r")
            :format(tostring(seq), isCompleted, id, title));
end

qq(1, 46730);
qq(2, 46734);
qq(3, 46286);
qq(4, 46832);
qq(5, 46845);
qq(6, 46245);
qq(7, 46244);
qq(8, 46247);
qq(9, 47137);
qq(10, 46251);
qq(11, 47139);
qq(12, 46248);
qq(13, 46252);
qq(14, 46769);
qq(15, 46250);
qq(16, 46249);
qq(17, 46246);
```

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