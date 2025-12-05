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