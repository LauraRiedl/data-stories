# Laura Riedl

**Data Storytelling & Information Visualization**

I build data stories end to end, from research to a working front end, and I study
empirically which narrative form actually holds which audience.

M.Sc. Interaction Research and Design, University of Bamberg
Master's thesis at the Chair of Information Visualization

---

## The Mood Atlas of Music

A data story about 26,230 songs, told in three formats.

Every track in this catalogue carries measured values for mood, energy, danceability and
popularity. Ask the data about feeling and the fastest answer is an average, and the
average is exactly where the feeling disappears. Aggregate the six genres and they all
huddle between 0.40 and 0.60 on the mood scale, close enough that a single thumb could
cover them on the chart. On paper, music feels almost nothing.

The emotions live at the edges. Songs that barely cling to the scale sit alongside tracks
that practically overdose on joy. And the five most popular titles in the entire catalogue
belong to neither camp: they sit in the neutral middle, which makes mood and popularity
near strangers in this data.

### One story, three narrative structures

Segel and Heer describe three hybrid narrative structures between full author control and
free exploration. All three prototypes were built with identical content and an identical
visual language. The only variable is how much control the audience gets.

Source: Segel, E., & Heer, J. (2010). Narrative visualization: Telling stories with data. IEEE transactions on visualization and computer graphics, 16(6), 1139-1148.

**Martini Glass**

Guide first, then let go: a fixed narrative path that opens into free exploration.
https://masterarbeit-visualisierungen.vercel.app/martini

**Interactive Slideshow**

An author-driven sequence of scenes, with interaction available inside each scene.
https://masterarbeit-visualisierungen.vercel.app/slideshow

**Drill-Down Story**

An overview as the entry point; the reader decides which chapter to open, and in which
order.
https://masterarbeit-visualisierungen.vercel.app/drilldown

### Implementation

I developed the concept, analysed the data, built the narrative structure and designed the
visuals; the code I wrote with Claude.

* **Svelte** and **D3.js**, deployed on Vercel
* Over 26,000 data points rendered performantly in the browser; overplotting solved through
  aggregation, colour encoding and targeted highlighting
* Scrollytelling with scene-bound transitions, interactive filters and full-text search
  across the entire catalogue, radar charts for individual tracks, clickable drill-down
  navigation
* Chart choices follow principles of graphical perception: position encoding before area
  and angle

### Research question

The three prototypes are the object of study in my master's thesis. In an experimental
online study (3×2 between-subjects) I compare which format produces measurably higher
engagement among Generation Y and Generation Z.

> **Note:** Data collection is still running, so you may see a banner pointing to the
> survey. It is aimed at study participants. If you arrived here through my application,
> please ignore it and simply have a look around.

---

## Contact

laura.rdl@outlook.de
