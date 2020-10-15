This section incorporates some niche cases. For most cases, the [beginner examples](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Beginner-Examples) is all you need to fully maximize the potential of this module, but perhaps you can find some use cases here as well.

# Contents
- [Link Attachments](#link-attachments)
- [Part Mode](#part-mode)
- [Grouping / Hit Distinction](#hit-distinction)

## Link Attachments
We can combine two attachments together with a raycast by using the [LinkAttachments](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Hitbox-API#void-linkattachments--attachment-attachment1-attachment-attachment2-) function. Provided we have two parts with each having their own attachment.

![](https://i.imgur.com/BrGb1ed.png)

We can use the following code to link the attachments. The module will raycast between these two points.

```lua
--- This script is in the workspace
local RS = game:GetService("ReplicatedStorage")
local RAYCAST_HITBOX = require(RS.RaycastHitboxV2)

-- We will construct a new hitbox for our part
local newHitbox = RAYCAST_HITBOX:Initialize(workspace.Part1) --- Part1 or Part2, doesn' really matter for this example
newHitbox:LinkAttachment(workspace.Part1.Link1, workspace.Part2.Link2)

newHitbox:HitStart()
```
![](https://i.imgur.com/zx5chLH.png)

Wherever the part/attachment moves, the raycasting will also follow alongside it. Useful mainly for traps or if you want to have mainly vertical hit detection.

## Part Mode
By default, raycastHitRbxl only hits a target one time once it detects its humanoid. Depending on your use cases, you often may want to detect multiple parts of a rig (for example, you want a sword to detect a shield so you can code in custom block logic or deflect). Consider using [PartMode](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Hitbox-API#void-partmode--boolean-checkpart-) for this. Essentially it acts like the default Touched function for [parts](https://developer.roblox.com/en-us/api-reference/event/BasePart/Touched).

```lua
local RS = game:GetService("ReplicatedStorage")
local RAYCAST_HITBOX = require(RS.RaycastHitboxV2)

-- We will construct a new hitbox for our part
local newHitbox = RAYCAST_HITBOX:Initialize(MySwordModel, {MyPlayerCharacter})

-- Turn on Part Mode
newHitbox:PartMode(true)

newHitbox.OnHit:Connect(function(hit)
    print(hit.Name)
end)
```

## Hit Distinction
Individual raycast points on your weapons or melee entities can have specific "group names" tagged to them. When these points hit a target, the OnHit event will return the groupName as its fourth parameter, allowing you to do more things depending on where the weapon hit. For example, Super Smash Bro Marth character has a mechanic known as a "tipper" which increases damage near the outer part of his blade. Similar ideas can be employed here.

**Attachment Method**

Insert a [StringValue](https://developer.roblox.com/en-us/api-reference/class/StringValue) into the desired attachment point and name it **Group**. The value in the StringValue should be the name of the group you want it to be. If you are using Link Attachments, only the primary attachment needs the StringValue.

![](https://i.imgur.com/WUBlFG9.png)

**SetPoints Method**
```lua
local Points = {
     Vector3.new(0, 5, 0),
     Vector3.new(0, 10, 0)
}

local GroupName = "Tipper"
Hitbox:SetPoints(part, Points, GroupName)
```

# Example
```lua
Hitbox.OnHit:Connect(function(part, humanoid, raycastResults, groupName)
     if groupName == "Tipper" then
          humanoid:TakeDamage(200)
     else
          humanoid:TakeDamage(30)
     end
end)
```
Video Example (yellow is the tipper, green is normal): 
https://imgur.com/Qgfej4K