In the results below, Steam banners are matched based on features from a neural net.

For each game, retrieved banners are shown, from left to right and from top to bottom, sorted by decreasing similarity with the query. Therefore, except for games which are not available in my store region (Europe), the top leftmost banner is also the query.

# Similarity

Feature similarity can be assessed with either cosine similarity or Minkowski distance, which leads to similar results. Indeed, in both cases, the feature matching is sensitive to the layout of the banner: position of the game title, position of the characters, etc.

## Close matches

Here are close matches of game banners, typically if there is a sequel or a remake.

![Half-Life](img/QbKMFGq.png)
---
![PAYDAY](img/a3pHr0s.png)
---
![Robocraft](img/pwWu0xX.png)
---
![Day of Defeat](img/j8IZa0e.png)
---
![Half-Life 2 Episode 1](img/tT9bBLJ.png)
---
![Abe medallion](img/0EEw9t1.png)
---
![Half-Life Green](img/vnFm6ql.jpg)
---
![Half-Life Blue](img/wbli7eA.jpg)
---
![Bioshock](img/3d3XlYn.png)
---
![Amnesia](img/evMUslA.png)
---
![Skyrim](img/S3STE20.png)

## Funny matches

![EuroTruck](img/MeqxAkZ.png)
---
![GTA 4](img/Exs6Rjj.png)

## Black-and-white

![Limbo](img/4fGhKIm.png)

## Layout

-   Title to the left, character to the right:

![Dota 2](img/SIEcGtv.jpg)
---
![Abe](img/ZZDRqP3.jpg)
---
![Neverwinter](img/8Z4jVzt.png)
---

-   Title to the right, character to the left, framed below the chest, with the head bent, wearing a suit, with a visible elbow bent:

![Hitman](img/2nnQKuR.png)

-   Title in the middle, at the bottom, character in the middle:

![PUBG](img/sAgyFVH.jpg)
---
![Dirty Bomb](img/8JMBuwt.jpg)

-   Title in the middle, at the top, several characters in the middle, at the bottom:

![TF2](img/H8K3odB.jpg)

-   Title to the right, two characters (one larger to the left, another smaller at the bottom):

![Half-Life 2](img/E8pMDNt.png)

-   Large title on a uniform background:

![Unturned](img/queoG7r.png)
---
![Garry](img/TdQHXCE.jpg)
---
![Portal](img/pcrCtBn.png)
---
![Ricochet](img/rVdUHLE.png)

-   Grid:

![GTA 5](img/wAvubHI.jpg)

-   Title in the bottom left:

![Borderlands](img/h8tEURv.jpg)
---
![Hunter](img/Y3LIV47.png)

-   Title on two lines in the middle, with a large logo to its left:

![Rocket League](img/hfUPSZV.jpg)

-   Strip at the bottom:

![SMITE](img/T72hCF3.jpg)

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

![Let it die cosine](img/jTtrNW3.png)
---
![Let it die distance](img/aFeGvRo.png)

-   Title in the middle, written in yellow with a blue jot in the middle and on the "i"  ; character to the right, showing his back, with a sword ; fire in the sky at the top right:

The fire in the top right is visible for Slay the Spire, Runeshards, Monkey Island and Blood Harvest 3. The blue jot is visible for Slay the Spire, Runeshards, and Trine 2 (moon light on the cloud, butterfly on the digit 2).

![Slay the Spire cosine](img/ejGO1oJ.png)
---
![Slay the Spire distance](img/81QAgWK.png)

-   Title to the left ; character with red color to the right ; blue item to the left:

![Celeste cosine](img/wCg61OK.png)
---
![Celeste distance](img/AkNdv65.png)

-   Title to the right, on several lines with a horizontal separator ; character to the left ; two jots of light to the left and in the middle at the top ; dark background:

![Elder Scrolls Legends cosine](img/wlb8nvG.png)
---
![Elder Scrolls Legends distance](img/gbGUTk8.png)

### Overall tone

Top: cosine similarity. Bottom: Minkowski distance.

![Warface cosine](img/NThB6F8.jpg)
---
![Warface distance](img/IeuHpNE.jpg)

### Black banners

Top: cosine similarity. Bottom: Minkowski distance.

![Half-Life 2 Episode 1 cosine](img/CW9LN8B.jpg)
---
![Half-Life 2 Episode 1 distance](img/LlrFmHY.png)
---
![Tomb Raider cosine](img/4GjXFJJ.png)
---
![Tomb Raider distance](img/Y7RRFcY.png)
---
![CoD cosine](img/cCYU7j9.png)
---
![CoD distance](img/KBfuzt8.png)

### Interesting matches with Minkowski distance

![Dota 2 distance](img/2OexkY5.png)
---
![Monster Hunter World distance](img/uwIViAH.png)
---
![Half Life 2 Lost Coast](img/QAVpW1H.jpg)

Fire effect in the background, mostly with Minkowski distance
Top: cosine similarity. Bottom: Minkowski distance.

![Dead by Deadlight cosine](img/6cI3w0l.jpg)
---
![Dead by Deadlight distance](img/UqU3yJK.jpg)

Shadow puppets, only with Minkowski distance.
Top: cosine similarity. Bottom: Minkowski distance.

![Insurgency cosine](img/6XCdsE8.png)
---
![Insurgency distance](img/lZ07KTA.png)

### Missed sequel

Top: cosine similarity. Bottom: Minkowski distance.

Amnesia:

![Amnesia cosine](img/P9kL6wQ.png)
---
![Amnesia distance](img/7PvGvlZ.png)

### Weird matches

Top: cosine similarity. Bottom: Minkowski distance.

![GTA 4 cosine](img/NHHWFYl.jpg)
---
![GTA 4 distance](img/YBIhfsa.jpg)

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

![Portal 2 no pooling](img/xiB8MeP.png)
---
![Portal 2 average pooling](img/3dimAqD.png)

Slightly less robustness:

![Amnesia no pooling](img/RZD45Rw.png)
---
![Amnesia average pooling](img/T4Pq9QB.png)
---
![Bioshock no pooling](img/9CWMX9J.png)
---
![Bioshock average pooling](img/snuJdmf.png)

#### Max pooling

Top: no pooling. Bottom: max pooling.

Less robustness:

![Amnesia no pooling](img/RZD45Rw.png)
---
![Amnesia max pooling](img/i2kkZDN.png)
---
![Bioshock no pooling](img/9CWMX9J.png)
---
![Bioshock max pooling](img/9A1hvOJ.png)
---
![Skyrim no pooling](img/JCIuIKP.png)
---
![Skyrim max pooling](img/5TOmJxM.png)

### Minkowski distance

Amnesia and its sequel are not matched.

### Average pooling

Top: no pooling. Bottom: average pooling.

More robustness:

![Portal 2 no pooling](img/klkN4wu.png)
---
![Portal 2 average pooling](img/o4b7XZH.png)

Less robustness:

![Bioshock no pooling](img/VKnHL8m.png)
---
![Bioshock average pooling](img/LNS83gP.jpg)

#### Max pooling

Top: no pooling. Bottom: max pooling.

Slightly less robustness:

![Bioshock no pooling](img/VKnHL8m.png)
---
![Bioshock max pooling](img/VfKv6PS.jpg)
---
![Skyrim no pooling](img/XRQcerF.png)
---
![Skyrim max pooling](img/Q4llJEI.png)


## Interesting matches

### Cosine similarity

#### Average pooling

Grid:

![GTA 5](img/dc20v7X.png)

Character with similar guns:

![Loadout](img/SURzTAz.png)

Green tone and word "Dead":

![Left 4 Dead](img/bWkIGP2.png)

Capitalist and Scrooge McDuck, both with a top hat:

![Adventure Capitalist](img/vFf9GUj.png)

Three characters:

![Day of Defeat](img/jFHPKop.jpg)

Both Hitman games:

![Hitman](img/X7UyHat.png)

Animals in front of a landscape with a cloudy background:

![Hunter](img/cJQGCGp.jpg)

Cars:

![Wallpaper Engine](img/UIyah2F.jpg)

#### Max pooling

War planes:

Caveat: for this game query, the banner is randomized, once with a tank, once with a war plane.

![War thunder](img/pCAPPsx.png)

Blue headlights of the truck:

![EuroTruck](img/v5W5SoT.png)

ARK games:

![ARK](img/WqDzpKI.png)

Deer:

![Hunter](img/hYZigKy.png)

Capital:

![Adventure Capitalist](img/fQWvApl.png)

### Minkowski distance

#### Average pooling

War planes:

Caveat: for this game query, the banner is randomized, once with a tank, once with a war plane.

![War thunder average pooling](img/A6wFsck.jpg)

Blurry orange background:

![Witcher 2 average pooling](img/3fVjYS9.jpg)

Smoke effect:
Top: no pooling. Bottom: average pooling.

![CS no pooling](img/3evsE7C.png)
---
![CS average pooling](img/xwmjeDU.png)

Top: no pooling. Bottom: average pooling.

![Witcher 3 no pooling](img/1xahsBT.jpg)
---
![Witcher 3 average pooling](img/FdEywA3.jpg)

#### Max pooling

![Witcher 2 max pooling](img/rSmqCXf.jpg)
---
![CS max pooling](img/7MaoWAg.jpg)
---
![Witcher 3 max pooling](img/P1hyl6n.jpg)

Good matches

![ARK Survival](img/YrKKRth.png)
---
![ARK](img/apV9axX.png)
---
![Hitman](img/jgSwpHC.png)

Buildings:

![Cities Skylines](img/1dazB07.png)

Cars:

![Wallpaper Engine](img/ekCGHqD.jpg)

Grid:

![GTA 5](img/Bc8rD5W.jpg)

Smoke / clouds / grotto:

![Skyrim](img/c4WZNqT.jpg)
