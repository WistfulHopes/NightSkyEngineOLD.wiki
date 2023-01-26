Before you follow this guide, please refer to the [build instructions.](https://github.com/WistfulHopes/NightSkyEngine/wiki/Build-Instructions)

# Creating a character

To create a character, navigate to Content/Blueprints/CharacterBP, and create a new folder for your character. Inside that folder, create a blueprint that inherits either from BP_PlayerCharacter (for 3D characters) or BP_SpritePlayerCharacter (for 2D characters).

![image](https://user-images.githubusercontent.com/9942055/198175607-2ee43909-c936-4ae9-b3ae-4b0a2376368a.png)

After your character is created, you may assign the mesh (or sprite flipbook) the character uses the same way as any Unreal Engine Actor. For more information, [read the Unreal Engine Actor documentation.](https://docs.unrealengine.com/4.27/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/Actors/)

I recommend placing the character assets inside Content/CharacterAssets/(character name). You may look at the included characters for an idea of how to organize the assets.

# Creating a state

However, this by itself isn't enough to have a functioning character! You must create a State blueprint, which contains several important parts of your character's code. Within State blueprints, the character's functionality and animations may be implemented.

First, create a States folder within your character's folder. Inside that folder, create a blueprint child of the Stand state.

![image](https://user-images.githubusercontent.com/9942055/198176128-9488b4a1-68ed-411a-9e7e-b71b7572a789.png)

Name it (character name)_Stand. When you open the file, there won't be any code inside the blueprint. This is where you override functions from the base blueprint. These functions are automatically executed by the engine code under specific conditions.

![image](https://user-images.githubusercontent.com/9942055/198176341-e06463f5-61fa-4e20-ab31-a6c6f6b9f43a.png)

For now, override the On Enter and On Update functions. Right click on the Event nodes and click "Add call to parent function" button. Then, plug the Event function into the corresponding Parent function.

![image](https://user-images.githubusercontent.com/9942055/198176395-ee01816b-135c-4f99-8517-d2c9b52d463e.png)

If you don't do this, the base code will not execute, and many issues may occur.

# Assigning animations

This is all well and good, but without animations being set up, how will you know what your character is doing? So now, it's time to create an Anim Array for 3D characters, or add to the Flipbook Data Map for 2D characters.

## 3D Characters

Within Content/CharacterAssets/Animations/, create a Data Asset by right-clicking in the Content Browser, navigating to Miscellaneous, and clicking Data Asset.

![image](https://user-images.githubusercontent.com/9942055/198176906-e79e18c4-207b-4323-ac82-d3afc21f55eb.png)

A pop-up will appear asking which class to use for the asset. Select AnimArray.

![image](https://user-images.githubusercontent.com/9942055/198177014-1904fc85-ad2c-4a11-a000-b304c53a524f.png)

For each animation you wish to use, add an element to the Anim Datas array. Give it a name, and assign the correct animation. The name will be used to call the correct animation from the State blueprints.

Now, create an Anim Blueprint. Be sure to select BaseAnimBP_Standard as the blueprint of choice for non-ArcSystemWorks characters, or BaseAnimBP_ArcSys for ArcSystemWorks characters.

You will need to make a few changes to the new AnimBP before it will work.

Under Class Settings, change the Target Skeleton to that of your character's.

![image](https://user-images.githubusercontent.com/9942055/198177672-4d117fbe-c262-4483-b076-21ce9489eb73.png)

Under Class Defaults, set Anim Sequence and Prev Anim Sequence to the first Anim Sequence in the Anim Array. Set Anim Name and Prev Anim Name to the first Anim Name in the Anim Array. Finally, set Anim Array to your character's Anim Array.

![image](https://user-images.githubusercontent.com/9942055/198177743-b8865e90-72ba-4598-9911-4018bcb4e826.png)

The last step is to override the Event Blueprint Initialize Animation function. Create the following node sequence, but cast "Try Get Pawn Owner"'s return value to your character blueprint.

![image](https://user-images.githubusercontent.com/9942055/198177942-80a73a48-efca-4274-934c-5ccd1d153122.png)

You may now assign the Anim Blueprint to the mesh in your pawn.

## 2D characters

For a basic rundown on Paper2D, [read the Unreal Engine Paper2D documentation.](https://docs.unrealengine.com/4.27/en-US/AnimatingObjects/Paper2D/)

When creating flipbooks for the Night Sky Engine, there are a few extra things that must be done. Set Frames Per Second to 60, and set Frame Run to 5 for each sprite.

![image](https://user-images.githubusercontent.com/9942055/198178142-a0d76650-9933-46a1-9be1-d3afd399db7b.png)

Now, navigate to your blueprint, and under Class Defaults, add an element to Flipbook Data for each of your character's flipbooks.

![image](https://user-images.githubusercontent.com/9942055/198178357-7833e6aa-5582-47a2-96be-5316681a4a4b.png)

# Coding the state

Now that animations have been taken care of, let's get back to working on the Stand state.

From Event On Enter, create a new node to Get the variable named Parent. This is a reference to the character blueprint. Using this reference, you may use any blueprint-exposed variable or function.

For now, drag off the Parent node, and make a node for the function "Set Cel Name". This sets the internal cel name, which is used to grab the correct frame for collision and animations. The notation for this is (animation name)_XX, where XX is the key frame number. For sprite and 3D ArcSystemWorks characters, this will also seek to the correct frame of the animation. For standard 3D characters, this will only set the correct animation. Standard 3D characters will increment their animation by one frame every update.

![image](https://user-images.githubusercontent.com/9942055/198178847-7441b97e-f565-43fd-8339-4ce7bfad6d7e.png)

Now, from Event On Update, create a node sequence like this: 

![image](https://user-images.githubusercontent.com/9942055/198178913-a497876c-e80a-4953-89ab-adb71ffcbe7e.png)

Let me break down what's going on here:

This is used to get the current frame of the state. When plugged into a Branch node, you may use it to execute code only on a specific frame.

![image](https://user-images.githubusercontent.com/9942055/198178947-ab5e007e-f14a-4626-9080-c1276a5fb1ce.png)

Is on Frame is a shortcut to compare the value of "Anim Time" against the provided frame number. Anim Time is incremented every frame by the engine, and resets when changing states. It may also be manually changed within the state in order to jump to different parts of the state.

Finally, we set the Cel Name if on the correct frame. This lets us update the animation frame and collision frame at the right time.

This process should repeated for each frame of the animation for sprite and 3D ArcSystemWorks characters, or for every hitbox update for standard 3D characters. 

Once the last frame of the animation is reached, there are two options:

A. Jump to a different state. From the Parent node, create a Jump to State node. New Name should be set to the name of the new state.

![image](https://user-images.githubusercontent.com/9942055/198179534-83c838a0-800d-4a69-b9a2-d4dc26bbf0e7.png)

B. Set the Anim Time to jump backwards in the state. From the Parent node, create a Set Anim Time node. Set this to one frame _before_ the frame you wish to jump to. This is useful for looping animations, such as standing, crouching, or walking. For 3D characters, you will also want to set the Anim BP Time to the proper frame of the animation; otherwise, the animation will pause at the last frame.

# Create State Data Asset

Now that the Stand state has been completed, you need to assign the State to the pawn. To do this, you must create a State Data Asset.

Create a Data Asset like with the animations... but this time, use a base class of State Data Asset. Add an element to the State Array, and assign your Stand state to here. Make sure to not accidentally assign the base Stand state, or another character's Stand state!

Now, open your character blueprint. Under Class Defaults, assign your character's State Data Asset to the value named "State Data Asset".

![image](https://user-images.githubusercontent.com/9942055/214767241-892a39cc-f75c-44cc-ba69-ae2340dc2824.png)


# Add to character select

Now you have a character that can animate! They're not very complete, but this is just a quick start guide.

...However, you won't be able to use them unless you add them to the character select screen! To do so, navigate to Content/UI/CharaSelect.

Open CharaSelectData, and add a new entry to Chara Datas. Put the character name here, and assign the correct blueprint to Player Class. The Chara Texture will be used to give an icon to the character select button.

![image](https://user-images.githubusercontent.com/9942055/214767091-3cf11d77-1f00-4d0b-b474-a0eda4481295.png)

Now, open W_CSelectLocal, and copy-paste one of the character select buttons and put it somewhere. No need to modify it in any way, it will automatically be assigned the correct data.

![image](https://user-images.githubusercontent.com/9942055/214767194-2be82fc4-dda7-4b7a-ab82-2f5814f5bcb0.png)

# Test it out

Now that everything is set up, you may run the game in-editor. Select your characters (one per side), select a stage, and then select LocalPlay. If everything went right, you should see the characters standing on each side in their standing idle!

# Explore the engine

That's it for the quick start guide. However, there is much more the engine can offer than what I've described here! In the future, there will be a more complete character creation guide. For now, please experiment with what you find in my provided characters, and try to make something new!