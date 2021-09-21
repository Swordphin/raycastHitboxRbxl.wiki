## Properties
### _[RaycastParams](https://developer.roblox.com/en-us/api-reference/datatype/RaycastParams)_ RaycastParams

Returns information about the current HitboxObject's RaycastParams. Writing to this property with your own RaycastParam settings will also change the way the raycasting works.

### _[boolean](https://developer.roblox.com/en-us/articles/Boolean)_ Visualizer

If true, turns on the visualizer for the raycasts to see where you are aiming them. Highly recommended to leave it off for production games to conserve performance.

### _[boolean](https://developer.roblox.com/en-us/articles/Boolean)_ DebugLog

If true, writes print logs to the output. Things like if it can find attachments will be recorded.

### _[number](https://developer.roblox.com/en-us/articles/Numbers)_ DetectionMode

| Notice |
| :--     |
| This parameter only accepts a value between 1 - 3. Writing a value above 3 will default to Bypass DetectionMode. |

Defaults to RaycastHitbox.DetectionMode.Default (1). Determines how the hit detection of the hitbox should be applied. Refer down below to all different types of DetectionModes.

* **Default** (1) - Checks if a humanoid exists when this hitbox touches a part. The hitbox will not return humanoids it has already hit for the duration the hitbox has been active.

* **PartMode** (2) - OnHit will return every hit part (in respect to the hitbox's RaycastParams), regardless if it's ascendant has a humanoid or not. OnHit will no longer return a humanoid so you will have to check it. The hitbox will not return parts it has already hit for the duration the hitbox has been active.

* **Bypass** (3+) - PERFORMANCE MAY SUFFER IF THERE ARE A LOT OF PARTS. Use only if necessary. Similar to PartMode, the hitbox will return every hit part. Except, it will keep returning parts even if it has already hit them. Warning: If you have multiple raycast or attachment points, each raycast will also call OnHit. Allows you to create your own filter system.

### _[number](https://developer.roblox.com/en-us/articles/Numbers)_ SignalType

| Notice |
| :--     |
| This parameter only accepts a value between 1 - 2. Writing a value above 2 will default to Single. |

| Notice 2 |
| :--     |
| RaycastHitbox.SignalType.Default can introduce memory leaks if used incorrectly. Remember to destroy the hitbox or disconnect the listener when it is no longer needed. |

Defaults to RaycastHitbox.SignalType.Single (2). Determines how the signal behaviour should be applied. Refer down below to all different types of SignalTypes.

* **Default** (1) - Acts similarly to [RBXScriptSignal](https://developer.roblox.com/en-us/api-reference/datatype/RBXScriptSignal). If you need to listen to the hitbox from multiple scripts or entities, OnUpdate/OnHit will fire to all listeners (in the order that they are hooked to).

* **Single** (2) - Default behaviour of RaycastHitbox due to legacy purposes. OnUpdate/OnHit accepts only one listener. OnUpdate/OnHit will ignore and garbage collects any old listeners and only fires to the most recent listener.

## Functions

### _[void](https://developer.roblox.com/en-us/articles/Nil)_ SetPoints ( _[basePart](https://developer.roblox.com/en-us/api-reference/class/BasePart)_ | _[bone](https://developer.roblox.com/en-us/api-reference/class/Bone)_ instance, _[table](https://developer.roblox.com/en-us/api-reference/lua-docs/table)_ vector3Points, _[string](https://developer.roblox.com/en-us/api-reference/lua-docs/string)_ groupName )

Merges existing Hitbox points with new Vector3 values relative to the part / bone position.

This part can be a descendent of your original Hitbox model or can be an entirely different instance that is not related to the hitbox (example: Have a weapon with attachments and you can then add in more vector3 points without instancing new attachments, great for dynamic hitboxes).

| Optional Parameter |
| :--     |
| **groupName**: When specified, if these points hit something, OnHit will return the same groupName parameter, allowing you to do different things depending on where your weapons hit. |

### _[void](https://developer.roblox.com/en-us/articles/Nil)_ RemovePoints ( _[basePart](https://developer.roblox.com/en-us/api-reference/class/BasePart)_ | _[bone](https://developer.roblox.com/en-us/api-reference/class/Bone)_ instance, _[table](https://developer.roblox.com/en-us/api-reference/lua-docs/table)_ vector3Points )

Removes the given [Vector3](https://developer.roblox.com/en-us/api-reference/datatype/Vector3) values provided the part was the same as the ones you set in SetPoints.

### _[void](https://developer.roblox.com/en-us/articles/Nil)_ LinkAttachments ( _[attachment](https://developer.roblox.com/en-us/api-reference/class/Attachment)_ attachment1, _[attachment](https://developer.roblox.com/en-us/api-reference/class/Attachment)_ attachment2 )

Specifies two attachments to be connected like a link. The Raycast module will raycast between these two points instead of following each frame.

### _[void](https://developer.roblox.com/en-us/articles/Nil)_ UnlinkAttachments ( _[attachment](https://developer.roblox.com/en-us/api-reference/class/Attachment)_ attachment1 )

Removes a link of an attachment. Only needs the primary attachment (first parameter of LinkAttachments) to work. Will automatically sever the connection to the second attachment.

### _[void](https://developer.roblox.com/en-us/articles/Nil)_ HitStart ( _[number](https://developer.roblox.com/en-us/articles/Numbers)_ seconds )

Starts firing the rays for hit detection. Will only damage the target once. Call HitStop to reset the target pool so you can damage the same targets again. If HitStart hits a target(s), OnHit event will be called. Can specify an optional argument in seconds for the module to automatically turn off the Hitbox after 'N' seconds.

### _[void](https://developer.roblox.com/en-us/articles/Nil)_ HitStop ()

Stops firing the rays and resets the target pool. Will do nothing if no rays are being fired from the hitbox.

### _[void](https://developer.roblox.com/en-us/articles/Nil)_ Destroy ()

Disables the hitbox, cleans up all internal signals, sets itself to nil and marks it for garbage collection to be deleted in the next frame. It will also be automatically called if the object used for hitboxes (if specified initially) is destroyed.

## Events
### _[RBXScriptSignal](https://developer.roblox.com/en-us/api-reference/datatype/RBXScriptSignal)_ OnHit ( _[basePart](https://developer.roblox.com/en-us/api-reference/class/BasePart)_ hitPart, _[humanoid](https://developer.roblox.com/en-us/api-reference/class/Humanoid)_ hitHumanoid, _[raycastResult](https://developer.roblox.com/en-us/api-reference/datatype/RaycastResult) results_, _[string](https://developer.roblox.com/en-us/api-reference/lua-docs/string)_ groupName )

| Notice |
| :--     |
| If your hitbox's DetectionMode is not on Default, ``hitHumanoid`` will return nil. It is your responsibility to check if the humanoid exists. |

| Notice 2 |
| :--     |
| OnHit supports only one connection at this time. Connecting OnHit multiple times will overwrite its current functionality with the most recent one (not the normal stacking ability like normal Roblox connections support). This was made to ensure that developers do not need to worry about disconnecting their OnHits. You can change this functionality in the Signals script. |

Fires when a part intersects a raycast. Will return the part it hits plus any raycast results. It will also return the point's *groupName* (nil by default).

### _[RBXScriptSignal](https://developer.roblox.com/en-us/api-reference/datatype/RBXScriptSignal)_ OnUpdate ( _[Vector3](https://developer.roblox.com/en-us/api-reference/datatype/Vector3)_ pointPosition )

When a hitbox is active, fires for every point on every frame, returning a point's current position in the world.