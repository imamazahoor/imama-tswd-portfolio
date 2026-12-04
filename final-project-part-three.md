| [home page](https://imamazahoor.github.io/imama-tswd-portfolio/) | [data viz examples](dataviz-examples) | [critique by design](critique-by-design) | [final project I](final-project-part-one) | [final project II](final-project-part-two) | [final project III](final-project-part-three) |

# The final data story
[Miles From Care: Where Pennsylvania's Safety Net Has Gaps](https://storymaps.arcgis.com/stories/24063f289eb148979b79e030bbcf1b30)

# Changes made since Part II
1. I changed my focus from Somerset County to Union and Snyder counties. In Part II, I flagged 14 counties with high uninsured rates and few clinics and I planned to explain why some of them only look underserved. When I added Amish population data, I found that Somerset County's Amish community could account for up to a third of its uninsured residents. I tested all 14 counties against three explanations (Plain communities, clinics just across the county line, and very small populations). Only Union and Snyder passed all three checks. I still kept Somerset in the story as an example of a county that looks underserved but may not be.
2. I tested possible locations across Union and Snyder and measured how each option would change the distance to the nearest clinic for every census tract. The best option was a full-time clinic in Lewisburg and a part-time site or mobile unit stop in Middleburg. Together, these sites would cut the average distance from 17.4 to 6.7 miles. I show this with a before-and-after Swipe map.
3. I also fixed design problems from my user interviews and own review:
   a. I rebuilt the scatterplot: the x-axis starts at 4%, the median lines are darker and labeled, and the high need, low access area is shaded.
   
   b. I moved my charts into the sidecar text panels so the map stays on screen and the story doesn't break.

   c. I renamed map layers and fields so the legends read in plain language and changed the outline of the 14 counties to red to match the scatterplot.

## The audience
My main audience is people who decide where clinics go, such as health center leaders, county health departments, and funders. I want them to see which areas most need a new clinic and where it should go. My secondary audience is general readers who may not know what safety net clinics are or what gaps they have.

Since my primary and secondary audiences are at different levels of familiarity, I tried to interview people with and without prior knowledge. For example, one interviewee didn't know what safety net clinics were but could still follow the story, so I kept a short definition at the start. Another asked about the logistics of a new clinic, including distance, access, and services, so I added what the clinic should offer and why I chose these towns. A third asked me to connect the recommendation back to the burden I describe at the start, so I added a section on why distance matters and tied the before-and-after results back to it.

## Final design decisions
1. I switched from Shorthand to ArcGIS StoryMaps in Part II because I wanted a smooth zoom from the state level down to the counties while my data stayed visible. StoryMaps moves smoothly between slides that use the same web map.
2. My Tableau embeds shrank in StoryMaps and charts outside the sidecar broke the flow. I made the final charts in Python and placed them in the sidecar panels as images.
3. I finalized a color system, for example using blue for uninsured rates and oranges for distance. I used the same colors in maps and charts so readers can connect them.
4. Chart titles now state the main point.
5. I used straight-line distances and treated each census tract equally. I list both as limitations in the story.

## References
1. U.S. Health Resources and Services Administration. (2024). Health Center Program Uniform Data System (UDS) data [Data set]. data.HRSA.gov.
2. U.S. Health Resources and Services Administration. (n.d.). Health Center Service Delivery and Look-Alike Sites [Data set]. data.HRSA.gov.
3. U.S. Census Bureau. (2025). Small Area Health Insurance Estimates (SAHIE): 2023.
4. U.S. Census Bureau. (2026). Small Area Health Insurance Estimates (SAHIE): 2024 [Data set].
5. U.S. Census Bureau. (2026). TIGER/Line Shapefiles: Pennsylvania census tracts [Data set].
6. Young Center for Anabaptist and Pietist Studies, Elizabethtown College. (2026). Amish population by state and county, 2026.
7. Esri. ArcGIS StoryMaps and ArcGIS Online (basemap: Light Gray Canvas).
8. Cover image by congerdesign from Pixabay
9. Tools: Python (pandas, geopandas, matplotlib), Tableau Public, ArcGIS Online.

## AI acknowledgements
No AI was used in this assignment.

# Final thoughts
My biggest takeaway from this project was to question what the data first seems to show. Somerset looked like the clearest example of a gap but one more dataset changed that. Checking why a county looks underserved made my story more accurate and gave it a stronger ending. I also learned how much small design choices matter. User testing showed problems I didn't see myself such as hard-to-read median lines and charts that broke the flow.
