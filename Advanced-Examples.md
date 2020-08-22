This section incorporates some niche cases. For most cases, the [beginner examples](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Beginner-Examples) is all you need to fully maximize the potential of this module, but perhaps you can find some use cases here as well.

# Contents
- [Link Attachments](#link-attachments)
- [Part Mode](#part-mode)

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