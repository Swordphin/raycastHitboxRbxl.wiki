These functions can be directly used on the module itself.

## Constructors
### _[HitboxObject](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Hitbox-API)_ RaycastHitbox:Initialize ( _[instance](https://developer.roblox.com/en-us/api-reference/class/Instance) object_, _[table](https://developer.roblox.com/en-us/api-reference/lua-docs/table) ignoreList_ )

Returns a [HitboxObject](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Hitbox-API) that contains information and functions needed for basic hit detection functionality.

## Functions
### _[void](https://developer.roblox.com/en-us/articles/Nil)_ Deinitialize ( _[instance](https://developer.roblox.com/en-us/api-reference/class/Instance) object_ )

Cleans up an existing [HitboxObject](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Hitbox-API) using the original object instance as its search parameter. If found, disables any running functions and queues it for garbage collection. Is automatically ran if the instance object attached to this HitboxObject is destroyed or parented to a realm that is not the physical dimension.

### _[HitboxObject](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Hitbox-API)_ GetHitbox ( _[instance](https://developer.roblox.com/en-us/api-reference/class/Instance) object_ )

Returns an existing [HitboxObject](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Hitbox-API) using the original object instance as its search parameter. Returns [nil](https://developer.roblox.com/en-us/articles/Nil) if no HitboxObject was found.