Az autónak egy virtuális tesztpályán kell végigmennie, amelyhez modellezni a világot. A teszt pálya az alábbihoz hasonló lesz (de ez akár meg is változhat).

![](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/test_world.png)

A fenti világ elemekből épül föl, amelyek között vannak egyenes útszakaszok, kanyarok (45° és 90°), T elágazás, gyalogos átkelő, közúti táblák, parkolók és fák. Mindezt [egy XML írja le](https://github.com/SzFMV2017-Tavasz/documentation/blob/master/resources/test_world.xml).

Az út elemek viszonyítási pontjait a következők: 

![](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/90right.png) ![](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/90left.png) 

![](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/45right.png) ![](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/45left.png)

![](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/6right.png) ![](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/6left.png)

![](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/tjunctionright.png)
![](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/tjunctionleft.png)

![](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/straight.png)
![](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/rotary.png)

![2_crossroad_1](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/2_crossroad_1.png)
![2_crossroad_2](https://raw.githubusercontent.com/SzFMV2017-Tavasz/documentation/master/2_crossroad_2.png)

A többi elemtőlesetében a nem a bal felső sarok.

A világhoz szükséges elemek [megtalálhatóak itt](https://github.com/SzFMV2017-Tavasz/documentation/tree/master/resources). Ezeket célszerű a `src/main/resources` mappába elhelyezni, és a kiadott példa szerint hivatkozni. Ugyanakkor *felhívnám a figyelmet*, hogy a kiadott példában található `bosch1.png` nem méretarányos az úthoz képest, így ajánlatos a fent linkelt helyről választani autót, illetve autókat (NPC-k).

Ezen kívül az egyenes útelem pl. 352x352 pixeles, míg az XML-ből 350x350 számítható ki. A ráhagyás a folytonos illesztés végett van (és más elemeknél is előfordul), ezt a megjelenítést végző csapatnak érdemes észben tartania.