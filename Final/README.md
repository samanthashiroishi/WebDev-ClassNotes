# Final

[Final] (https://samanthashiroishi.github.io/For-Keeping-Final/)
[Repo] (https://github.com/samanthashiroishi/For-Keeping-Final)




[Final Project Documnetation] (https://docs.google.com/presentation/d/1vbwJEnlYFPCCC-bxCYIywsXqaiGHsJV3CbEFJIuoKDQ/edit?usp=sharing)





Documentation of Process
-------------------------
For Keeping is a journal website to save memories. Users can upload their own media and input titles, captions, geographic location, and timing. The site is inspired by my studies in art and psychology, specifically the concepts of space and identity. 

Our memories are often tied to environments, emotions, and people. Thus, I wanted to explore how a digital archive could make these connections more visible. 

I based my final project on the website I made for my midterm. I began by identifying changes I wanted to implement, such as letting users upload their own memories, having those memories appear in random positions, and saving them in local storage so they remain visible and accessible when a user reloads. 

I referenced our past lessons on Bootstrap to create a popup window where users could upload their own images, titles, and captions, as well as our local storage exercise to ensure the information was saved properly. 

Once I figured out these steps, I added a tag-filtering system with the categories comfort, wonder, and savor, which were the three pages I had in my midterm site. I used Bootstrap to do this. I also decided I wanted to add location tags to memories, so I used Leaflet and Stamen Maps.




Explanation of source code
---------------------------

  function overlaps(rectangle, existingRectangles, gap) {

    return existingRectangles.some(function(existing) {

      return !(
        rectangle.right + gap <= existing.left ||
        rectangle.left >= existing.right + gap ||
        rectangle.bottom + gap <= existing.top ||
        rectangle.top >= existing.bottom + gap
      );

    });
  }

-------------------------------------------------------------

        if (!overlaps(rectangle, occupied, gap)) {

          chosenPosition = {
            left: leftPercent,
            top: top,
            width: width
          };

          occupied.push(rectangle);
          break;
        }

To ensure that memories were spawned in random locations but not overlapping, I created a function that treats each memory as a rectangle and checks its boundaries against the positions of previously placed memories. The layout then generates random coordinates and tests each position until it finds one that has enough space. Once it finds a suitable position, it saves those coordinates so the arrangement remains consistent when the page is revisited. This allowed me to create a randomized layout while still maintaining a sense of structure and usability. I wanted the archive to feel more like a collection of objects scattered throughout a space than a traditional image grid.



Issues I ran into
-----------------
I began making the map with Leaflet and OpenStreetMap, but I discovered it only shows up through the GitHub link and not in my files. I later switched to Stamen Maps, but I initially thought it was malfunctioning for a while and struggled to find the bug.

I also struggled a bit with making each memory float around the page using GSAP. Making sure the movement was noticeable but not disruptive took several trial-and-error attempts before I landed on something I liked. 





What I had to learn to finish
------------------------------
I learned many skills while making the final version of For Keeping. I learned how to use local storage and how to implement JavaScript, Bootstrap, and GSAP plugins and animations. 

With these tools/skills, I was able to make the archive more dynamic by letting users add and save their own content. I also learned how browser storage works and how to preserve information between sessions. 





Next Steps
-----------
In the future, I think I will work on making the map more interactive. I am interested in expanding the spatial component so users can explore memories geographically, revisit places, and see how their experiences connect different locations. I would also like to develop more sophisticated filtering, search, and organization so users can revisit memories by date, location, category, or feeling.




