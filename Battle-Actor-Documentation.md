This page will document all blueprint accessible properties and functions of battle actors. Battle actors are any gameplay-affecting object that is not a player, and is the base class for player characters.

## Variables

int AnimTime: Its intended purpose is to be used with the IsOnFrame function to execute code on the correct frame of the current state. Increments every frame, but can also be manually set. Changing states automatically resets this property to -1.

int AnimBPTime: With 3D characters, this property sets the frame of the current animation. Increments every frame, but can also be manually set. Changing states automatically resets this property to -1. Unused on 2D characters.

bool DefaultCommonAction: Some actions, such as dashing and air dashing, can have some parts of their default behavior overridden if this value is set to false. Changing states automatically resets this property to true.

APlayerCharacter* Player: The current player character. If the calling object is not a player, it will be the owning player. If the calling object is a player, it will be a reference to the subclass.

UMaterial* BoxMaterial: Only used for rendering collision in development or debug builds. In shipping builds, collision cannot be rendered.

FString CelName: Used to grab the correct animation and collision data. On 2D characters, it will also grab the sprite based on the last 2 digits. The cel name must end with _XX, where XX is the sprite "number".

UCollisionData* CollisionData: The collision data asset. 

UNiagaraComponent* LinkedParticle: For non-player actors only. Sets a particle that will move with the object.

## Functions

int GetInternalValue(EInternalValue InternalValue, EObjType ObjType = OBJ_Self): This function gets a value not directly exposed to blueprints. It can grab from itself, the parent player, or the enemy player.

bool IsOnFrame(int Frame): Checks if AnimTime is equal to Frame. Use with a Branch node to execute code on the correct AnimTime.

void SetCelName(FString InCelName): Sets the CelName variable.

void SetHitEffectName(FString InHitEffectName): For custom hit effects, sets the name of the hit effect to be called.

void SetPosX(int InPosX): Sets x position.

void SetPosY(int InPosY): Sets y position.

void AddPosX(int InPosX): Adds to the current x position based on the current direction.
void AddPosX(int InPosX): Adds to the current x position based on the current direction.