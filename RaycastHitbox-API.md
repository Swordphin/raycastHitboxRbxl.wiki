These functions can be directly used on the module itself.

## Constructors
### _[HitboxObject](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Hitbox-API)_ RaycastHitbox.new ( _[instance](https://developer.roblox.com/en-us/api-reference/class/Instance) object_ )

Returns a [HitboxObject](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Hitbox-API) that contains information and functions needed for basic hit detection functionality. Will automatically call GetHitbox internally if the object already has a hitbox created previously.

## Functions

### _[HitboxObject](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Hitbox-API)_ GetHitbox ( _[instance](https://developer.roblox.com/en-us/api-reference/class/Instance) object_ )

Returns an existing [HitboxObject](https://github.com/Swordphin/raycastHitboxRbxl/wiki/Hitbox-API) using the original object instance as its search parameter. Returns [nil](https://developer.roblox.com/en-us/articles/Nil) if no HitboxObject was found.