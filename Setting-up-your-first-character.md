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


![image](https://github.com/user-attachments/assets/838510b0-8e65-46bf-8354-15c0483a600a)


