### Fixing the main bugs

Firstly, I opened the dash blueprint, and reconnected the firs two nodes, this enabled dash, and all movement inputs were working as they should've. However, this did not immediately fix the pistol sometimes firing and sometimes not. I had to dive deeper into that, which took up most of my time, over 2 weeks of looking into it. 

This time period was really demoralising, it took up all of progress week and then some. But, I came to the realisation, this entire time I had been looking at the inputs, such as weapon fire, but I was yet to look at the weapons themselves. This turned out to be the problem, every weapon within it's own ability input tag set to FireAuto, I changed it to just Fire, and every weapon worked, with one caveat. The rifle would only fire semi-auto.

<img width="774" height="854" alt="Found the primary issue" src="https://github.com/user-attachments/assets/19a92863-d155-48ef-be51-da7c1e7febcd" />


***


### Adjusting the Rifle

At first I wanted the rifle to be full-auto, but with this new problem, I rather made it an opportunity. While the shotgun and pistol can cover short ranges with ease, and the grenade making amazing area-denial, the rifle may of been too powerful or even too weak in close ranges. So, with it only being able to fire semi-auto, I turned it into a DMR meant for medium to long distance fighting. It's standard damage numbers were too weak at longer distance, so I adjusted them to be 2/3 shot at about medium distance, and 4/5 shot at long distance. The reason I didn't adjust it to have higher damage than this, is because it can be spammed pretty quickly, and with myself slightly adjusting bloom to be less spread on the rifle, I felt this balance change was justified.

<img width="1280" height="720" alt="ADJUST RIFLE" src="https://github.com/user-attachments/assets/b07d28e8-8567-496a-b6ce-f10bfa2aa12e" />


***


### The Skybox

Though I can easily make some windows with subtractive geometry, what's the point when the world outside doesn't reflect space? I changed the skybox with a free HDR 8k image (which I lowered to 4k in the property matrix) and changed it's texture group to skybox. After this, I created a material with it, and put it in the materials section of the skysphere. Image source: Space Spheremaps. (2025). Space Spheremaps. [online] Available at: https://www.spacespheremaps.com [Accessed 12 Nov. 2025].

<img width="737" height="886" alt="SPACEBOX_1" src="https://github.com/user-attachments/assets/ab9b93ef-1708-4877-afcd-39c9da4a22f5" />

<img width="1280" height="720" alt="SPACEBOX" src="https://github.com/user-attachments/assets/2cd63bf5-ecfb-4311-b053-cb5e034327b2" />


***


### Dome

Next was the Dome, it was lacking in a lot of ways, and I needed to give it some love. Though people enjoyed it, it was too barren and too open. Everything here would be turned into a static mesh