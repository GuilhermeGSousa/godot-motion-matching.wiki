If you finished the previous chapter you might have noticed, the character capsule and the skeleton and moving separately! If everything is setup and tuned correctly, the skeleton is trying to reach the character capsule, always lagging behind. 

This happens because the skeleton is being moved solely by the root motion of the selected animation. On the other hand, the player capsule is being moved by movement code. You'll notice that the former displays no foot sliding, while the latter is easy to control and responds immediately to user input. Both have their advantages, so the question becomes, which should represent the character? This is up to you: since each approach has its ups and downs, its up to you to choose approach that best fits your needs. Here are some options:

# Clamping

The clamping synchronizer takes a simple approach, it always maintains the skeleton at a given max distance of the character.

![image](https://github.com/user-attachments/assets/b9893f9a-54d4-490f-a195-2e788c939e01)

# Root Motion

The root motion synchronizer makes sure your character is only ever moved by root motion, by moving your character's capsule to the skeleton's position every frame.

![image](https://github.com/user-attachments/assets/9dc6da2f-2511-47dd-9423-168d78384802)

# A mix of both

The mix synchronizer attempts to find a middle ground. It moves both the skeleton and character to an averaged position of the two. Setting "Root Motion Amount" to 0 will move the skeleton to the character's position every frame, while a value of 1 will do the opposite, moving the character capsule to the skeleton's position.

![image](https://github.com/user-attachments/assets/347b2cdd-3199-41b9-a78e-f38983475571)