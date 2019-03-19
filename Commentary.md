In the results below, Steam banners are matched based on features from a neural net.

For each game, retrieved banners are shown, from left to right and from top to bottom, sorted by decreasing similarity with the query. Therefore, except for games which are not available in my store region (Europe), the top leftmost banner is also the query.

# Similarity

Feature similarity can be assessed with either cosine similarity or Minkowski distance, which leads to similar results. Indeed, in both cases, the feature matching is sensitive to the layout of the banner: position of the game title, position of the characters, etc.

## Close matches

Here are close matches of game banners, typically if there is a sequel or a remake.

![Half-Life](https://i.imgur.com/QbKMFGq.png)
---
![PAYDAY](https://i.imgur.com/a3pHr0s.png)
---
![Robocraft](https://i.imgur.com/pwWu0xX.png)
---
![Day of Defeat](https://i.imgur.com/j8IZa0e.png)
---
![Half-Life 2 Episode 1](https://i.imgur.com/tT9bBLJ.png)
---
![Abe medallion](https://i.imgur.com/0EEw9t1.png)
---
![Half-Life Green](https://i.imgur.com/vnFm6ql.jpg)
---
![Half-Life Blue](https://i.imgur.com/wbli7eA.jpg)
---
![Bioshock](https://i.imgur.com/3d3XlYn.png)
---
![Amnesia](https://i.imgur.com/evMUslA.png)
---
![Skyrim](https://i.imgur.com/S3STE20.png)

## Funny matches

![EuroTruck](https://i.imgur.com/MeqxAkZ.png)
---
![GTA 4](https://i.imgur.com/Exs6Rjj.png)

## Black-and-white

![Limbo](https://i.imgur.com/4fGhKIm.png)

## Layout

-   Title to the left, character to the right:
![Dota 2](https://i.imgur.com/SIEcGtv.jpg)
---
![Abe](https://i.imgur.com/ZZDRqP3.jpg)
---
![Neverwinter](https://i.imgur.com/8Z4jVzt.png)
---
-   Title to the right, character to the left, framed below the chest, with the head bent, wearing a suit, with a visible elbow bent:
![Hitman](https://i.imgur.com/2nnQKuR.png)
-   Title in the middle, at the bottom, character in the middle:
![PUBG](https://i.imgur.com/sAgyFVH.jpg)
---
![Dirty Bomb](https://i.imgur.com/8JMBuwt.jpg)
-   Title in the middle, at the top, several characters in the middle, at the bottom:
![TF2](https://i.imgur.com/H8K3odB.jpg)
-   Title to the right, two characters (one larger to the left, another smaller at the bottom):
![Half-Life 2](https://i.imgur.com/E8pMDNt.png)
-   Large title on a uniform background:
![Unturned](https://i.imgur.com/queoG7r.png)
---
![Garry](https://i.imgur.com/TdQHXCE.jpg)
---
![Portal](https://i.imgur.com/pcrCtBn.png)
---
![Ricochet](https://i.imgur.com/rVdUHLE.png)
-   Grid:
![GTA 5](https://i.imgur.com/wAvubHI.jpg)
-   Title in the bottom left:
![Borderlands](https://i.imgur.com/h8tEURv.jpg)
---
![Hunter](https://i.imgur.com/Y3LIV47.png)
-   Title on two lines in the middle, with a large logo to its left:
![Rocket League](https://i.imgur.com/hfUPSZV.jpg)
-   Strip at the bottom:
![SMITE](https://i.imgur.com/T72hCF3.jpg)

NB: For Portal, the first two banners are identical but tied to different entries ("appIDs") in the store database.

## Choice of similarity

However, as mentioned [in this StackOverflow post](https://stackoverflow.com/a/21381538):
-   cosine similarity takes into account the angle between feature vectors, 
-   Minkowski distance takes into account both the angle and the magnitue of feature vectors.
This is visible with two aspects:
1.   with Minkowski distance, there might be more consistency in overall banner color and tone, notably with respects to banner background. This could be due to the fact that, among feature vectors with similar direction, Minkowski distance favors feature vectors with similar norm.
2.   with Minkowski distance, there are cases for which the retrieved banners are almost completely black. This should be due to the fact that, if the query has a norm close to zero, then other feature vectors with almost zero norm can be deemed as close, even though they do not have the same direction as the query.

### Layout

Top: cosine similarity. Bottom: Minkowski distance.

-   No character ; title in large capital letters, written in white, in the middle ; blue-toned background:
![Let it die cosine](https://i.imgur.com/jTtrNW3.png) ![Let it die distance](https://i.imgur.com/aFeGvRo.png)
---
-   Title in the middle, written in yellow with a blue jot in the middle and on the "i"  ; character to the right, showing his back, with a sword ; fire in the sky at the top right:

The fire in the top right is visible for Slay the Spire, Runeshards, Monkey Island and Blood Harvest 3. The blue jot is visible for Slay the Spire, Runeshards, and Trine 2 (moon light on the cloud, butterfly on the digit 2).
![Slay the Spire cosine](https://i.imgur.com/ejGO1oJ.png) ![Slay the Spire distance](https://i.imgur.com/81QAgWK.png)
---
-   Title to the left ; character with red color to the right ; blue item to the left:
![Celeste cosine](https://i.imgur.com/wCg61OK.png) ![Celeste distance](https://i.imgur.com/AkNdv65.png)
---
-   Title to the right, on several lines with a horizontal separator ; character to the left ; two jots of light to the left and in the middle at the top ; dark background:
![Elder Scrolls Legends cosine](https://i.imgur.com/wlb8nvG.png) ![Elder Scrolls Legends distance](https://i.imgur.com/gbGUTk8.png)

### Overall tone

Top: cosine similarity. Bottom: Minkowski distance.

![Warface cosine](https://i.imgur.com/NThB6F8.jpg) ![Warface distance](https://i.imgur.com/IeuHpNE.jpg)

### Black banners

Top: cosine similarity. Bottom: Minkowski distance.

![Half-Life 2 Episode 1 cosine](https://i.imgur.com/CW9LN8B.jpg) ![Half-Life 2 Episode 1 distance](https://i.imgur.com/LlrFmHY.png)
---
![Tomb Raider cosine](https://i.imgur.com/4GjXFJJ.png) ![Tomb Raider distance](https://i.imgur.com/Y7RRFcY.png)
---
![CoD cosine](https://i.imgur.com/cCYU7j9.png) ![CoD distance](https://i.imgur.com/KBfuzt8.png)

### Interesting matches with Minkowski distance

![Dota 2 distance](https://i.imgur.com/2OexkY5.png)
---
![Monster Hunter World distance](https://i.imgur.com/uwIViAH.png)
---
![Half Life 2 Lost Coast](https://i.imgur.com/QAVpW1H.jpg)

Fire effect in the background, mostly with Minkowski distance
Top: cosine similarity. Bottom: Minkowski distance.
![Dead by Deadlight cosine](https://i.imgur.com/6cI3w0l.jpg) ![Dead by Deadlight distance](https://i.imgur.com/UqU3yJK.jpg)

Shadow puppets, only with Minkowski distance.
Top: cosine similarity. Bottom: Minkowski distance.
![Insurgency cosine](https://i.imgur.com/6XCdsE8.png) ![Insurgency distance](https://i.imgur.com/lZ07KTA.png)

### Missed sequel

Top: cosine similarity. Bottom: Minkowski distance.

Amnesia:
![Amnesia cosine](https://i.imgur.com/P9kL6wQ.png) ![Amnesia distance](https://i.imgur.com/7PvGvlZ.png)

### Weird matches

Top: cosine similarity. Bottom: Minkowski distance.

![GTA 4 cosine](https://i.imgur.com/NHHWFYl.jpg) ![GTA 4 distance](https://i.imgur.com/YBIhfsa.jpg)

# Pooling

Features can be either concatenated, or merged via a pooling process (average or maximum pooling).

With pooling, results are harder to interpret, because the similarity between the retrieved banners is less obvious.

Indeed, results obtained wih pooling show less sensitivity to banner layout. For instance, symmetrical layouts can be matched: the query could have a character on the left and the title on the right, while a few retrieved banners could present the title on the left and a character on the right. This is due to the fact that, if features with positional information are merged, then the precise positional information is lost.

In some cases, e.g. with Portal 2, it seems that the feature matching is more robust to slight image changes (brightness, contrast) with pooling. In other cases, e.g. with Skyrim, the feature matching appears less robust to scaling.

Overall, it seems that pooling:
-   allows to give more importance to content compared to layout,
-   leads to more varied results.

## Robustness

### Cosine similarity

#### Average pooling

Top: no pooling. Bottom: average pooling.

More robustness:
![Portal 2 no pooling](https://i.imgur.com/xiB8MeP.png) ![Portal 2 average pooling](https://i.imgur.com/3dimAqD.png)

Slightly less robustness:
![Amnesia no pooling](https://i.imgur.com/RZD45Rw.png) ![Amnesia average pooling](https://i.imgur.com/T4Pq9QB.png)
---
![Bioshock no pooling](https://i.imgur.com/9CWMX9J.png) ![Bioshock average pooling](https://i.imgur.com/snuJdmf.png)

#### Max pooling

Top: no pooling. Bottom: max pooling.

Less robustness:
![Amnesia no pooling](https://i.imgur.com/RZD45Rw.png) ![Amnesia max pooling](https://i.imgur.com/i2kkZDN.png)
---
![Bioshock no pooling](https://i.imgur.com/9CWMX9J.png) ![Bioshock max pooling](https://i.imgur.com/9A1hvOJ.png)
---
![Skyrim no pooling](https://i.imgur.com/JCIuIKP.png) ![Skyrim max pooling](https://i.imgur.com/5TOmJxM.png)

### Minkowski distance

Amnesia and its sequel are not matched.

### Average pooling

Top: no pooling. Bottom: average pooling.

More robustness:
![Portal 2 no pooling](https://i.imgur.com/klkN4wu.png) ![Portal 2 average pooling](https://i.imgur.com/o4b7XZH.png)

Less robustness:
![Bioshock no pooling](https://i.imgur.com/VKnHL8m.png) ![Bioshock average pooling](https://i.imgur.com/LNS83gP.jpg)

#### Max pooling

Top: no pooling. Bottom: max pooling.

Slightly less robustness:
![Bioshock no pooling](https://i.imgur.com/VKnHL8m.png) ![Bioshock max pooling](https://i.imgur.com/VfKv6PS.jpg)
---
![Skyrim no pooling](https://i.imgur.com/XRQcerF.png) ![Skyrim max pooling](https://i.imgur.com/Q4llJEI.png)


## Interesting matches

### Cosine similarity

#### Average pooling

Grid:
![GTA 5](https://i.imgur.com/dc20v7X.png)
---
Character with similar guns:
![Loadout](https://i.imgur.com/SURzTAz.png)
---
Green tone and word "Dead":
![Left 4 Dead](https://i.imgur.com/bWkIGP2.png)
---
Capitalist and Scrooge McDuck:
![Adventure Capitalist](https://i.imgur.com/vFf9GUj.png)
---
Three characters:
![Day of Defeat](https://i.imgur.com/jFHPKop.jpg)
---
Both Hitman games:
![Hitman](https://i.imgur.com/X7UyHat.png)
---
Animals in front of a landscape with a cloudy background:
![Hunter](https://i.imgur.com/cJQGCGp.jpg)

#### Max pooling

War planes:
![War thunder](https://i.imgur.com/pCAPPsx.png)
---
Blue headlights of the truck:
![EuroTruck](https://i.imgur.com/v5W5SoT.png)
---
ARK games:
![ARK](https://i.imgur.com/WqDzpKI.png)
---
Deer:
![Hunter](https://i.imgur.com/hYZigKy.png)
---
Capital:
![Adventure Capitalist](https://i.imgur.com/fQWvApl.png)

### Minkowski distance

#### Average pooling

War planes:
![War thunder average pooling](https://i.imgur.com/isWIltZ.png)

Blurry orange background:
![Witcher 2 average pooling](https://i.imgur.com/zR3ShNm.png)

Smoke effect:
Top: no pooling. Bottom: average pooling.
![CS no pooling](https://i.imgur.com/DuWx25y.png) ![CS average pooling](https://i.imgur.com/dBAQwZp.png)

Top: no pooling. Bottom: average pooling.
![Witcher 3 no pooling](https://i.imgur.com/zHOX18T.png) ![Witcher 3 average pooling](https://i.imgur.com/OiZwiUi.png)

#### Max pooling

![Witcher 2 max pooling](https://i.imgur.com/3JZwuqZ.png)
---
![CS max pooling](https://i.imgur.com/w4XbW8p.png)
---
![Witcher 3 max pooling](https://i.imgur.com/oEEHhQd.png)

Good matches
![ARK Survival](https://i.imgur.com/6kbIqsN.png)
---
![ARK](https://i.imgur.com/yGNzMXB.png)
---
![Hitman](https://i.imgur.com/BKafdhv.png)

Buildings:
![Cities Skylines](https://i.imgur.com/apBySie.png)
Cars:
![Wallpaper Engine](https://i.imgur.com/IYnY4zI.png)
Grid:
![GTA 5](https://i.imgur.com/gHoIGj5.jpg)
Smoke / clouds:
![Skyrim](https://i.imgur.com/590x0ek.png)
