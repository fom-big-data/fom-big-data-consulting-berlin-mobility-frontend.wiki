# Questions (descriptive)

Identify weaknesses of inner-city public transport and individual traffic by using data visualization.

* basic human needs, e.g. work, live, party
* opportunity costs to change place of living
* spatial distance (space) VS travel distance (time)

---

* **Q:** What is a weakness / white spot in terms of mobility?
* **A:** A place or an area that is not well connected to places or areas _of interest_, e.g. to work at (commercial centers), to travel to other cities from (main station, airport) or to buy stuff (shopping centers)

---

* **Q:** What does (not) well connected mean?
* **A:** A place is not well connected if you need to walk a long distance to the next public transport station OR travel distance to points of interests is relatively long

---

* **Q:** What are points of interest?
* **A:** Places where people need (work, doctors) or want (shopping, leisure) to go on a regular basis

---

* **Q:** What kind of white spots are there?
* **A:** A an arbitrary place which is hard to **get away from** since all public transport station are far away OR 
B a point of interest that has a high travel distance (time) to a public transport station

---

* **Q:** Where are Jelbi stations?

## Approach A - badly connected starting position
* get position of all public transport stations
* estimate how far you can walk in a given time t (what is an acceptable walking distance?)
* plot a heat map highlighting the stations + using bearable walking distance as a radius

## Approach B - badly connected target position
* get position of all public transport stations
* calculate for each point of interest (polygon) the distance to the next station
* paint badly connected ones red, well connected ones green

## Approaches A' and B'
* same as above but with more means of transportation