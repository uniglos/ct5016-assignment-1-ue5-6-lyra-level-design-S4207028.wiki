The first certainty I had to do was to make the foundations of the map, following Node Map V2, but I did make small adjustments as I went along, which will be documented here.

<img width="1280" height="720" alt="Making the dome" src="https://github.com/user-attachments/assets/8eadbdb8-b34d-4615-a0f7-9cc6e70ef27a" />

Firstly, the dome. After debating with myself for about half an hour, I wanted my centre area to be a dome. Though it was circular in the node map, I hadn't properly decided by then. However, a dome for a space station doesn't just make sense, it comes with gameplay benefits. Firstly, no one can hide in a corner as players come in, they need to be behind the dedicated cover I'll make. Secondly, the middle platform I've created will have an easier time spotting players in a dome as they come in, their FoV will naturally be narrowed. 

This does come with challenges when making it however, circular shapes are notoriously a challenge in any digital 3D software, Unreal Engine is no different. To help relieve some difficulties in the future, I placed the sphere at 0, 0, 0 in it's world location, that way, copying items from one side to the other, will be a simple case of making a positive number a negative.

Yet, my first challenge came when placing the spherical geometry, unlike it's cube counterpart, it does not have a button to make it hollow. Thus, I copy and pasted the sphere, made it about .2 times smaller and made it a subtractive brush. Creating the inside of my dome. The entrances to the sphere were made with subtractive cubes that are 300~ units tall and 200 units wide.

The catwalk, stairs and cylindrical platform in the middle were then all made using the primitive geometry provided by UE5  