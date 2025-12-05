### Dome

The first certainty I had to do was to make the foundations of the map, following Node Map V2, but I did make small adjustments as I went along, which will be documented here.

<img width="1280" height="720" alt="Making the dome" src="https://github.com/user-attachments/assets/8eadbdb8-b34d-4615-a0f7-9cc6e70ef27a" />

Firstly, the dome. After debating with myself for about half an hour, I wanted my centre area to be a dome. Though it was circular in the node map, I hadn't properly decided by then. However, a dome for a space station doesn't just make sense, it comes with gameplay benefits. Firstly, no one can hide in a corner as players come in, they need to be behind the dedicated cover I'll make. Secondly, the middle platform I've created will have an easier time spotting players in a dome as they come in, their FoV will naturally open up to the dome.

<img width="1280" height="720" alt="Wider doors to dome" src="https://github.com/user-attachments/assets/cd5d84d4-c4f8-48ad-a7fc-b5010526f690" />

This does come with challenges when making it however, circular shapes are notoriously a challenge in any digital 3D software, Unreal Engine is no different. To help relieve some difficulties in the future, I placed the sphere at 0, 0, 0 in it's world location, that way, copying items from one side to the other, will be a simple case of making a positive number a negative.

Yet, my first challenge came when placing the spherical geometry, unlike it's cube counterpart, it does not have a button to make it hollow. Thus, I copy and pasted the sphere, made it about .2 times smaller and made it a subtractive brush. Creating the inside of my dome. The entrances to the sphere were made with subtractive cubes that are 300~ units tall and 200 units wide.

The catwalk, stairs and cylindrical platform in the middle were then all made using the primitive geometry provided by UE5. Finally however, I wanted the control point to be beneath the platform and small enough where players on top can easily hurt the players beneath.

<img width="1280" height="720" alt="Control point mid" src="https://github.com/user-attachments/assets/6e32f6e9-c436-4767-9ccc-347127c1cdb7" />


***


### Disabling Dash

Lyra comes with a dash ability, and when using this, it's easy for players to get to the second floor from the dome with minimal effort. So as I was debating how to avoid this, the easiest way was simple: disable dash all together by unlinking the first two nodes in it's blueprint. (Little did I know at the time, this and one other mistake, would cause a massive problem.  

<img width="1280" height="720" alt="Dash" src="https://github.com/user-attachments/assets/893bdd35-aa81-4a8c-911f-cb99d8fb3a29" />

This fixed my problem of people being able to get to the second floor of the dome from the first. Now, I'd build the rest of the level.


***


### Making the basic Corridors and Spawns

These were all simple, I followed the simple process of: Making a big box, checking the hollow button, making room size adjustments as needed, lining up rooms to corridor, then getting a subtractive box to then cut out a doorway. I repeated this process for everything, the angled hallway was a bit more frustrating to get right, needing multiple subtractive boxes to be placed right. For rooms and corridors on the second floor, this was mostly the same process, however, I had to add a floor separately and line that up as well, which is also just a simple box geometry. 

<img width="1280" height="720" alt="SPAWN ROOM" src="https://github.com/user-attachments/assets/b8baff9f-bfe9-4701-8426-29921377b1a8" />

<img width="1280" height="720" alt="SPAWN ROOM 2" src="https://github.com/user-attachments/assets/1696ea7b-b28f-487d-a20f-23bdc5588c17" />

Though, when it came to the players on the first floor getting to the second floor, it became obvious I couldn't have both stairs and a jump pad. So I went with the jump pad, as I wanted these players to be more exposed, with less control when coming up. At first the jump pad was too weak, so I tweaked it's velocity so it's perfectly right as long as you're holding the W key. However, just in case, I made a small slope using stairs. (as a slope would make them slip) for players to catch themselves on. 

Before & After:

<img width="1280" height="720" alt="Copying" src="https://github.com/user-attachments/assets/5d02c535-25aa-4989-aaa8-c616d4cec2ce" />

<img width="1280" height="720" alt="finished exit" src="https://github.com/user-attachments/assets/8cbf7a57-fa08-4920-896c-29b591ed282c" />

Finally, for the basic corridors, it was the room that would contain the stairs, the capture point that's side-specific and the first floor entrance into the dome. I used linear stairs to make the basic stairs, but it felt empty, it needed something to break it apart, there was no cover on the stairs. So my solution was to add more stairs. I copy and pasted the stairs I had just placed, and made the steps much bigger, about 200 units tall, while decreasing the amount of steps to 3. This resulted in a nice piece of cover that separated the stairs. Players coming up can hide behind it for cover, and players guarding the flag upstairs have the height advantage and walk on the bigger stairs.

<img width="1280" height="720" alt="Linear_Stair trick" src="https://github.com/user-attachments/assets/8db13e1d-dcc3-4be8-a45b-b415827dd7ba" />


***


### The intersections on the second floor

This is where I'll likely see the second most amount of combat, outside of the dome itself. It's where both teams will meet to try and fight for domination over the second floor of the dome. I wanted it to be a tight combat space, compared to the corridors around it. So I used a cylinder, and extruded one side outward to from the connection to the second floor of the dome. After that, since it's 'hollow' button actually makes it a donut, I used the same trick I did on the dome, therefore making it hollow. 

<img width="1280" height="720" alt="MIDDLE ROOM 1" src="https://github.com/user-attachments/assets/01d40017-bec9-44ce-ac84-3a8b9af29f6b" />

Further, to give it a more closed combat space, I made another cylinder and put it in the middle of the hollow cylinder the players will be inside of. Making it just big enough so you can't see all the way down the corridor's from the middle, but also just small enough that if you were standing at the very edge, you can. 

To finish this middle bit off, I didn't want the players on the other side of the map to be able to shoot straight through, so I added a box 300 tall and wide, extended it to 800, and then using the modelling tools provided, made one side only 100 wide. Giving the players in the cylinder some cover. Further, with this cover not reaching all the way up, it allows the players to throw grenades over the top. 

<img width="1280" height="720" alt="MIDDLE ROOM 2" src="https://github.com/user-attachments/assets/0a6c8779-138b-4459-859e-196ced4dd75c" />


***


### Teleporters and Setting Spawns

By this point, I realised there isn't any stairs or even a corridor to get to the other friendly spawn. With the walking being a bit slower than I'd like, if there was a corridor there, it'd be a small trek, hurting players overall. So, to make up with this, I added teleporters. The main problem here is that I made the first floor and second floor, but from each opposing side, (see image below) so I'll have to link the teleporters after. 

<img width="720" height="720" alt="Half_view" src="https://github.com/user-attachments/assets/b2aa64db-28d3-4f96-8b6e-7d7634b79ca1" />

Though the basic level was done, I still had time to add extras, so I experimented with turning geometry into static meshes, firstly, placing the teleporters and then making a door around them. I used three long geometry boxes, and turned them into one static mesh. This was quickly met with the problem that they don't have their own collisions, so I opened the asset, and added a collision

<img width="1280" height="720" alt="Teleporter_Door" src="https://github.com/user-attachments/assets/e9b05327-0589-42e1-b8a8-2e20b2338b9c" />

While I was working in the spawn room, that's when I added the spawns, simply by copy and pasting each spawn and naming them blue or red. (NOTE: As I'm writing, I realised that I completely forgot to add blue/red specific spawns). I decided 5 per spawn, spread out equally in each spawn room, a bit closer to the back wall.

<img width="1280" height="720" alt="Spawn placements!" src="https://github.com/user-attachments/assets/4aaecad3-a6aa-417c-97bb-b2f3541de40d" />


***


### Little extra for the upstairs corridors

I decided to add one more static mesh, the level itself is done, but didn't feel sci-fi enough, and when looking through sci-fi settings, a lot of them had curved corner pieces in hallways, (no reference image) so that's what I did here. I first grabbed a cube geometry, made it only 100 units tall and 100 units wide, but 400 units long. I then modelled it so the upper right vertices were beyond the middle point and closer to the bottom left of the box. This was to make it so the players could step on the small slope created when the collisions were added.

<img width="1280" height="720" alt="Improved collsions!" src="https://github.com/user-attachments/assets/74712525-48f2-4006-980b-bca08d612119" />

Due to the geometry now being a static mesh, I could no longer manipulate it by the unit, and had to use the scaling instead for any measurements that were off.

<img width="1280" height="720" alt="Scaling!" src="https://github.com/user-attachments/assets/5b1a6f5a-3922-4b6a-858e-6e1701bc02db" />


***


### The Final Thing before playtest

Half the map was done, now all I needed to do was copy it, paste it, and then flip it, precisely right. So that's what I did, after pasting, I flipped it by 180 degrees and used the dome doors to line it all up. It was nearly perfect, but not entirely, the dome doors for example, the subtractive boxes are now below the priority of the walls. So I went to the previous subtractive boxes of the dome doors, copy and pasted them, and that fixed it. Then, all that was left was to link up the teleporters and submit for the play test.

<img width="720" height="720" alt="Copy paste completed!" src="https://github.com/user-attachments/assets/95eac552-a026-4985-91f5-5e50cdaf997d" />


***


### Admin problems

However, building wasn't as easy as I would have liked. As it kept failing when I was packaging it. After about an hour of searching, I found it was due to the Epic Games launcher not recognising the one and only account on my PC as the admin, and after going through the command console some more, it was mainly due to the files themselves needing admin permission. So I gave all the epic games files admin permission, and it worked! (Bonus: I no longer need to click 'open as admin' when launching Epic Games.)

<img width="1280" height="720" alt="PACKAGE FAILED" src="https://github.com/user-attachments/assets/5b3e26d6-a07c-41ca-971b-643e3d231c48" />
