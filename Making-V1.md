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

These were all simple, I followed the simple process of: Making a big box, checking the hollow button, making room size adjustments as needed, lining up rooms to corridor, then getting a subtractive box to then cut out a door way. I repeated this process for everything, the angled hallway was a bit more frustrating to get right, needing multiple subtractive boxes to be placed right. For rooms and corridors on the second floor, this was mostly the same process, however, I had to add a floor separately and line that up as well, which is also just a simple box geometry. 

Though, when it came to the players on the first floor getting to the second floor, it became obvious I couldn't have both stairs and a jump pad. So I went with the jump pad, as I wanted these players to be more exposed, with less control when coming up. At first the jump pad was too weak, so I tweaked it's velocity so it's perfectly right as long as you're holding the W key. However, just in case, I made a small slope using stairs. (as a slope would make them slip) for players to catch themselves on. 

Before & After:

<img width="1280" height="720" alt="Copying" src="https://github.com/user-attachments/assets/5d02c535-25aa-4989-aaa8-c616d4cec2ce" />

<img width="1280" height="720" alt="finished exit" src="https://github.com/user-attachments/assets/8cbf7a57-fa08-4920-896c-29b591ed282c" />

Finally, for the basic corridors, it was the room that would contain the stairs, the capture point that's side-specific and the first floor entrance into the dome. I used linear stairs to make the basic stairs, but it felt empty, it needed something to break it apart, there was no cover on the stairs. So my solution was to add more stairs. I copy and pasted the stairs I had just placed, and made the steps much bigger, about 200 units tall, while decreasing the amount of steps to 3. This resulted in a nice piece of cover that separated the stairs. Players coming up can hide behind it for cover, and players guarding the flag upstairs have the height advantage and walk on the bigger stairs.

<img width="1280" height="720" alt="Linear_Stair trick" src="https://github.com/user-attachments/assets/8db13e1d-dcc3-4be8-a45b-b415827dd7ba" />


***


### The intersections on the second floor

This is where I'll likely see the second most amount of combat, outside of the dome itself. It's where both teams will meet to try and fight for domination over the second floor of the dome. I wanted it to be a tight combat space, compared to the corridors around it. So I used a cylinder, and extruded one side outward to from the connection to the second floor of the dome. After that, since it's 'hollow' button actually makes it a donut, I used the same trick I did on the dome, therefore making it hollow. 

Further, to give it a more closed combat space, I made another cylinder and put it in the middle of the hollow cylinder the players will be inside of. Making it just big enough so you can't see all the way down the corridor's from the middle, but also just small enough that if you were standing at the very edge, you can. 

To finish this middle bit off, I didn't want the players on the other side of the map to be able to shoot straight through, so I added a box 300 tall and wide, extended it to 800, and then using the modelling tools provided, made one side only 100 wide. Giving the players in the cylinder some cover. Further, with this cover not reaching all the way up, it allows the players to throw grenades over the top. 


***


### Teleporters and Setting Spawns

By this point, I realised there isn't any stairs or even a corridor to get to the other friendly spawn. With the walking being a bit slower than I'd like, if there was a corridor there, it'd be a small trek, hurting players overall. So, to make up with this, I added teleporters. The main problem here is that I made the first floor and second floor, but from each opposing side, (see image below) so I'll have to link the teleporters after. 

<img width="720" height="720" alt="Half_view" src="https://github.com/user-attachments/assets/b2aa64db-28d3-4f96-8b6e-7d7634b79ca1" />