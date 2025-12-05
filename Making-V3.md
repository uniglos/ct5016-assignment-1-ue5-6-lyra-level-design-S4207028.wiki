### Glass

Before I started work going off from playtest 2 feedback, I went back to playtest 1, where someone suggested I add windows looking out into space. So, I first got to work making some glass, which lead to me doing this material blueprint: 

<img width="720" height="720" alt="Glass_Initial" src="https://github.com/user-attachments/assets/12824b6c-3218-4ffe-80ed-261b23f00e9e" />

Though this wasn't perfect. When I applied it the glass, it created this weird white pillars in the glass, though you could still see outside. But I was able to fix it by setting ambient occlusion to '0'. However, I can not show you this bug, as when I reverted this change to screenshot, it no longer happened again. But it finished up looking like the image below.

<img width="1280" height="720" alt="Glass_Final" src="https://github.com/user-attachments/assets/bb344861-8e3c-4dc1-b53d-a8c4dd141580" />

Before I moved on, I realised that you were able to see the basic floor outside when playing, which would take players out of the space theme. So I corrected this by replacing the whole floor with a big geometry box and the using other geometry boxes to subtract away from it, leaving this shape from a top-down view:

<img width="1280" height="720" alt="Floor" src="https://github.com/user-attachments/assets/c5ed0b51-e056-4b14-83bf-1e69d66a12f7" />



***


### Atmosphere

One particular thing that annoyed me and was obvious when looking out the glass was this boxy texture you could see in the skybox. It was hard to tell in the previous playtest due to the only window outside being in the dome. But now it was obvious. After a bit of digging under the 'skyatmosphere' actor, I found it. An option that disables this boxy texture entirely: 'Render in Main Pass'

<img width="720" height="720" alt="Atmosphere_1" src="https://github.com/user-attachments/assets/b86b292a-9743-420e-aae8-1c2aca7def50" />

<img width="1172" height="812" alt="Atmosphere_2" src="https://github.com/user-attachments/assets/ab84c489-50fe-48c6-9ef0-4496827eb69d" />



***


### Camera Blocking

This was an easy but tedious process. As most of my gameplay is inside, I couldn't rely on making the rooms static meshes, I just had to place a bunch of camera blocking. The Dome was particularly annoying, As the section where someone pointed out it was easy to camera clip near the bottom floor entrances, the camera blocking volumes made no difference, no matter what I did. However, for everything else, it was simple, using the same technique as I did in the original making of the map: Shape it as needed, copy and paste, changed positive numbers to negative and vice versa. Repeat.

<img width="1280" height="720" alt="CameraBlocking" src="https://github.com/user-attachments/assets/688cc224-4ff6-460e-b6b4-497660b2c1ee" />

(Please ignore the map being a flashbang, it's only like this when viewed from outside at a distance, inside it's fine. I thought it was the HDR on my monitor, but it's even worse on a non-HDR monitor.)



***


### Solution to Movement

Before I moved onto any more extras, it was time to address the biggest problem so far through out this levels development: dashing. First it broke the entire game, second, it was too long. But now, it's going to be different. What I wanted originally was to turn dash into sprint, but instead, after following a YouTube video that will be referenced, sprint is a core mechanic while dash remains an ability. The idea is that while sprint will be used to get around the map and into combat quicker, dash will be more like a dodge, sticking with it's 7 second cooldown, so it can not be abused.

Firstly, I made the input action sprint, and followed it by giving it an input tag (during which, I changed dash input to 'V' as standard). After this, I gave it a blueprint hero ability, inside of which, is a copy and paste of the ADS blueprint. As ADS halves our walking speed while aiming, this instead multiplies it by 1.5. The EndAbility node is also followed by a copy and paste of the ADS blueprint. This made up the sum of it, but to finish it off, I switched the 'wait input press' node to 'wait input release' as I personally prefer to hold sprint. Though, I do recognise it would've been better for accessibility to give the player the option to change it between hold and press within the player menu settings. Youtu.be. (2025). YouTube. [online] Available at: https://youtu.be/bLgoWdrjhNQ?si=zbzwxLk6vldEWiux

<img width="1280" height="720" alt="Sprint_1" src="https://github.com/user-attachments/assets/52cb829b-d5ec-4315-a4fe-0f17a7ece684" />

<img width="1280" height="720" alt="Sprint_3" src="https://github.com/user-attachments/assets/43e6b2b7-ebb2-4435-a89a-a15b8f17bd48" />

<img width="1280" height="720" alt="Sprint_4" src="https://github.com/user-attachments/assets/c1479a47-73cc-430b-8c11-5b01a38773be" />

<img width="893" height="706" alt="Sprint_5" src="https://github.com/user-attachments/assets/f789c900-c7a6-4a07-8c65-d441b8765214" />

Of course, introducing sprint wasn't immediately amazing. It had this weird bug where if you're sprinting, aim in, and then stop sprinting while aiming, it'd keep the sprint's movement speed. It stacked too, so you could zip across the map in 2 seconds flat. However, within the 'class defaults' section of the blueprints, there is a drop down for tags, that lets you block or cancel abilities when another is currently active. So, I made it impossible for ADS to be possible while sprinting. And do make sure of this, I opened the ADS blueprint too and did the same. This fixed the problem and also added a layer of balance by stopping players from sprinting everywhere with accurate aim (they can still hip fire while sprinting).

<img width="1280" height="720" alt="Sprint_6" src="https://github.com/user-attachments/assets/fc6ebba1-73e5-4f46-946e-dfb502dbb243" />

<img width="1280" height="520" alt="Sprint_7" src="https://github.com/user-attachments/assets/1818149e-44fb-41f3-89df-196d9507a1ae" />



***


### Lighting

At the start of this page, there was a colour to the frames of the windows, which let off the tiniest bit of light to make them neon, which is what the feedback in playtest one suggested. This was rather easy to do, make a material, attach a colour node to the base colour and emissive, and it's 80% done. After this, I made multiple instances of this 'Light_Base' and made them red, blue and purple. Which followed by applying them equally around the map, from corridors to the hallways either side and even making blue and red steps in the dome. Upstairs, I applied purple in the middle bits.

<img width="1280" height="720" alt="M_Base" src="https://github.com/user-attachments/assets/b11eb435-7d2b-47fc-83b2-2b85b73a2df4" />

<img width="926" height="852" alt="M_Instance" src="https://github.com/user-attachments/assets/d6cb9cba-5b66-43e0-9c72-60ff70b5b98c" />

<img width="1280" height="720" alt="Light_Bars" src="https://github.com/user-attachments/assets/7a3ae8f0-c208-4ff9-b213-9a977e82a113" />



***


### Cover

As I walked through my map, it was feeling more complete, but the lack of cover in the corridors was stark. So I went into 3DS max and very quickly modelled out a 1 metre cube to act as a crate, and then a 2 metre tall cuboid, as a tall crate. While I did want them to feel 'random' I didn't place them too sporadically, I wanted the side starting on the second floor to have cover, with a crate or two in the middle of the hallway, so they have to jump or go around. On the other side, I realised the players who used the jump pad would likely be sprinting and hit their knees coming up, stopping the momentum a little bit. Thus, I put crates only on the side, so they aren't slowed down any more, but they have no cover if they run away from the side cover. In the middle, I put crates up against the wall for mainly decoration, but put one tall crate up against the pillar. This is because you could shoot all the way down from one room to the other, and I didn't want that, this one crate would stop that. This was all finished with a copy and paste to the other side.

<img width="1280" height="720" alt="Crate Placements1" src="https://github.com/user-attachments/assets/c0a8dc45-0242-4602-8095-ee52e6fbc69b" />

<img width="1280" height="720" alt="Crate Placements2" src="https://github.com/user-attachments/assets/4408f021-4354-4e49-bb48-7a25ed5d7a07" />

<img width="1056" height="1027" alt="Crate Placements3" src="https://github.com/user-attachments/assets/44dd5753-217a-4ae9-89b6-5ac14736deae" />



***


### Health Pick-Ups

With not a lot of time left, I didn't do much when it came to the health packs, which were heavily requested for my level. I placed them where I thought they would be most useful either side:

* One in hallway before the lower entrance to Dome
* Two inside the dome between the garden towers
* One in the joining of the two corridors, opposite of the rifle.

Just to make the hallway feel a little less empty, I surrounded the health pack with crates that would guide the players coming from the first floor spawn straight into the dome.

<img width="1280" height="720" alt="Heals_2" src="https://github.com/user-attachments/assets/4b49a7f7-5e9a-4a0e-b7a9-79f634232547" />
