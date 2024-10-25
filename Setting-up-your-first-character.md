This page will go over everything you need to setup a character that uses motion matching. Note that all of this may be subject to change in upcomming releases.

# Character Capsule 
The character capsule is the main node that controls motion matching. It is resposible for compiling all the data needed to run a motion matching query and select an animation. The first step is to create a new scene of type `MMCharacter`.
![image](https://github.com/user-attachments/assets/4bbfc365-cd4a-43de-8ab0-83df6f7d7006)
This will be your character scene!

# Character Skeleton
The next step is to import you character mesh, with all the animations that go with it. You'll need to save all your animations as separate files.
![image](https://github.com/user-attachments/assets/39bfb33b-ea6c-4d56-b9ad-f832c9b493f6)

You can then add it to your character scene, and fill the character's properties with the the skeleton and animation player.
![image](https://github.com/user-attachments/assets/e0b79788-7b2c-4668-8c43-7345e27081af)

This skeleton will use root motion to move around, the root motion track must therefore be specified on the animation player:
![image](https://github.com/user-attachments/assets/67ec9190-12d6-4d4a-b277-0462a1d3dd35)

# Motion Matching Library
The last step is to setup your motion matching library! This is the resource that holds all your libraries, as well as the motion matching features that will be used to select animation.
You should first create a `MMAnimationLibrary`
![image](https://github.com/user-attachments/assets/a1d37453-06e3-4051-bc5f-4f0deae70f35)

You can now use the animation player's editor to add all your animations to your `MMAnimationLibrary`
![image](https://github.com/user-attachments/assets/f22f9eba-1d76-44d2-892a-00c31d51edd6)
![image](https://github.com/user-attachments/assets/0a6c18f3-f20d-4d8f-93f1-080455cd476a)

# Setting up Motion Matching Features
These features define how animations from you MMAnimationLibrary are selected. Let's start with a `MMTrajectory`, that is used to select animation based on your character's future trajectory. 
- *Past/Future delta time*: time used to sample the trajectory
- *Past/Future frames*: number of trajectory points used for selection

You should also set your sampling rate to something sensible to your dataset size. Lower sampling crates will create more animation points to select from, at the cost of selection performance.
![image](https://github.com/user-attachments/assets/838510b0-8e65-46bf-8354-15c0483a600a)


# Baking Motion Matching Features
Baking is the process of computing all the features for your animations, so that they can be use at runtime for selection. To bake your animation library, select your MMCharacter node. The Motion Matching editor should show up:
![image](https://github.com/user-attachments/assets/281bda3f-ecc8-4959-b679-177895d3a8a3)

You can press the bake button to compute your features. You should be able to see them on your animation library
![image](https://github.com/user-attachments/assets/b0f81be5-4995-4640-ba9f-ea94e674e0ff)

You can also use this editor to visualize the features computed from your animations!
![image](https://github.com/user-attachments/assets/136e8879-5a82-4b8d-b3e8-9253135fe3d0)
