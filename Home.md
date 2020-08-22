## Table of Contents
<!-- toc -->
- [Introduction](#introduction)
- [Example Usage](#example-usage)
- [Links](#links)
<!-- tocstop -->

## Introduction
[rayCastHitboxRbxl](https://github.com/Swordphin/raycastHitboxRbxl) is a hit detection system that utilizes Roblox's [Raycasting APIs](https://developer.roblox.com/en-us/api-reference/function/WorldRoot/Raycast). 

The module is written entirely in Roblox Lua and requires no additional dependencies.

The goal of this module is to provide an accurate and fast alternative to melee (and in some cases ranged) hit detection without the need to rely on physics based touch systems which are often unreliable.

## Example Usage
#### Basic Tool Example
```lua
local PLAYER     = game.Players.LocalPlayer
local CHARACTER  = PLAYER.Character or PLAYER.CharacterAdded:Wait()
local TOOL       = script.Parent
local RAYCAST    = require(RaycastHitboxV2)

local hitbox = RAYCAST:Initialize(TOOL, {CHARACTER})
hitbox:SetPoints(TOOL.Handle, {Vector3.new(1, 0, 0), Vector3.new(5, 0, 0), Vector3.new(10, 0, 0)}) --- Alternatively you can use attachments instead

function onTouch(hit, humanoid)
    print(hit.Name)
    humanoid:TakeDamage(25)
end

function onActivation()
    hitbox:HitStart()
    wait(2)
    hitbox:HitStop()
end

hitbox.OnHit:Connect(onTouch)
TOOL.Activated:Connect(onActivation)
```
Check out [Getting Started](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Beginner-Examples) for more examples.

## Links
- [API](https://github.com/Swordphin/raycastHitboxRbxl/wiki/RaycastHitbox-Index)
- [Support & Help](https://devforum.roblox.com/t/raycast-hitbox-module-for-all-your-melee-needs/374482/1)
