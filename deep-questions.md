One major Aspect, I have really looked into is the subject on reflection in 3D world

As I started to understand things in 3D graphics I had  even more questions.

So these are 31 deeper questions across 8 topics , not that I knew there were 8 topics... I found out when I asked Claude to group my questions.

**PS: These questions came as a follow up to my study on 3D reflection**



## The physical world — light, angles, surfaces

Q1 How does reflection work in 3D games and movies, and across different seasons?

Q2 Angle of incidence = angle of reflection — how does this law of physics play out in games and movies?

Q3 How can a directional light have no position? What does position mean for light in 3D space?

Q4 What does "every surface has a normal" mean?

Q5 What is the difference between "how much light hits a surface" and "what does the surface reflect"?


## The 3D world — geometry, meshes, pixels

Q6 What is the state of everything in a game scene before lighting and reflection?

Q7 How does a mesh work hand in hand with a CPU and GPU?

Q8 Is a mesh the skeleton of all objects? Is everything the camera sees backed by a mesh?

Q9 Is everything in a 3D game/movie made of pixels too?


## Shaders — the programs that color everything

Q10 How does a shader work with the GPU?

Q11 Do shaders only color/shade — that's it?

Q12 How do shaders run, and what set of instructions do they follow?

Q13 If shaders understand Fresnel, what other laws of physics can a shader work with?


## Lighting — sun, shadows, dot product

Q14 In every 3D game does the sun always have a point of view?

Q15 Finding distance from the sun — what does that get you? Is it how we find shadows?

Q16 What does finding the dot product mean in lighting? Is it for finding angle of brightness?


## Reflection probes and cube maps

Q17 What is a reflection probe?

Q18 Does every object in a 3D game have a reflection probe?

Q19 What does the camera look like and how did it get into the game?

Q20a Where is the cube map texture that stores the probe's captured data?

Q20b When the probe captures 6 directions — does "direction" mean position here?


## Fresnel effect

Q21 What does "the angle between camera line of sight and a surface" mean?

Q22 Explain: the shallower your viewing angle, the more mirror-like the surface becomes.

Q23 Explain the formula R = R₀ + (1 − R₀) × (1 − cosθ)⁵ in plain English.


## Screen-space reflections (SSR) and depth

Q24 How is a cube map static — explain the concept.

Q25 What does SSR do in real-time in games?

Q26 What does the depth buffer mean when doing SSR?

Q27 What does comparing a ray's depth against the depth buffer mean?

Q28 Explain: the GPU compares ray depth, finds a hit, samples the color — the character's legs appear.


## Engines — what builds all of this

Q29 What engine is used in 3D games and movies?

Q30 What created that engine?

