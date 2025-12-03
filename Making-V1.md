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


### Making the corridors and spawns



