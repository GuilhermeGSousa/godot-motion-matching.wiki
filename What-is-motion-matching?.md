Motion Matching is a technique that allows us to jump from any frame of any animation to any frame of any other animation. Like an over-complicated state machine if you'd like! Motion matching works in two parts baking and runtime.

Baking describes the process of creating a database from all our animations that we can query at runtime based on what's going on in the game to give us the animation frame that best fits the current in-game state.

This is done by generating a big NxM matrix (what we call motion_data in MMLibrary), where:

N = total number of frames on all our animations

M = sum of the dimensions of all features

Where a feature is simply something that describes whats going on. It could be the character's velocity (dimension 3) or the following three positions of the character in the future (dimension 3 * 3)

This results in something like this (see Figure 1)
 
Now that we have our database, we can find the best animation for what's happening in the game. To do this, we only need to compute a vector of dimension M with the same information as a row from the matrix in Figure 1. The difference is that instead of making this array from animation data, we must find a way to use information from the character and the level around it.

Once we have this vector, all we need to do is compute the vector distance between it and each of the lines of the matrix. Whoever has the lowest error wins! We then play that animation at that frame.

```mermaid
flowchart LR
    %% Frames Row
    subgraph Frames [Frames]
        direction LR
        F1["Frame 1"]
        F2["Frame 2"]
        F3["Frame 3"]
    end

    %% Feature Blocks for Each Frame
    subgraph FeatureBlock1 [Feature Block for Frame 1]
        direction TB
        A1["Feature 1: Root past/future trajectory (3-5 floats per point)"]
        B1["Feature 2: Left foot position (3 floats)"]
        C1["Feature 3: Left foot velocity (3 floats)"]
    end

    subgraph FeatureBlock2 [Feature Block for Frame 2]
        direction TB
        A2["Feature 1: Root past/future trajectory (3-5 floats per point)"]
        B2["Feature 2: Left foot position (3 floats)"]
        C2["Feature 3: Left foot velocity (3 floats)"]
    end

    subgraph FeatureBlock3 [Feature Block for Frame 3]
        direction TB
        A3["Feature 1: Root past/future trajectory (3-5 floats per point)"]
        B3["Feature 2: Left foot position (3 floats)"]
        C3["Feature 3: Left foot velocity (3 floats)"]
    end

    %% Independent Connections
    F1 --> FeatureBlock1
    F2 --> FeatureBlock2
    F3 --> FeatureBlock3
```
