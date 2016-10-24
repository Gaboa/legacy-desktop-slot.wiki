# Смена логики API  Gameservice

Просьба с новым API создать отдельную службу devslotv2

## Основное:

* Мы убираем в ответе полностью SlotWheels и теперь присылаем просто 2х мерный массив экрана с символами.
* в тех местах где у нас были строки (например WinLines) – заменяем в джейсоне объектами или массивами.

## Поля, которые должны выдавать Get запросы:
**_Initialise**

* Lines : Array [ 0: [ {x: 0, y: 1}, {x: 1, y: 2}, ...], 1: [ {x: 1, y: 2}, ....],  1: [ {x: 0, y: 1}, {x: 1, y: 2}, ...], 1: [ {x: 1, y: 2}, ....],.... ] – координаты выигрышных линий (обращаю внимание - в виде массива и объектов внутри а не строк)
* Modes: ['root', 'fsBonus', 'choiseBonus', 'fsBonusGold', ...] – все названия модов игры (!!! двери теперь называются choiseBonus)
* SessionID: Number
* Balance: { betLevel: [ ], coinValue: [ ], currency: 'USD', scoreCents: Number, scoreCoins: Number } – сюда пишем все, что касается баланса и изменений баланса
* Settings: null (в разработке), - сохраненные настройки игрока (пока просто присылай null)
* SavedSession: { ... } – данные по прерванной сессии (если ее нет то null)
* symbols [{symbol:j, name: Jack}, {symbol:q, name: Queen}.......] – словарь всех символов
* firstScreen: [ ['j', 'q', 'iA'. 'wild', 'scatter'], [ j', 'q', 'iA'. 'wild', 'scatter'], [j', 'q', 'iA'. 'wild', 'scatter' ],[ j', 'q', 'iA'. 'wild', 'scatter'], [j', 'q', 'iA'. 'wild', 'scatter' ] ] // 5 x 5 – присылаем первый экран в сиде двухмерного массива 5х5 
j
q
iK
iJ
iQ
j
iQ
iK
iJ
j
iK
q
j
iJ
iQ
j
q
iK
iQ
iQ
j
q
iK
iJ
iQ
 Это типа основной экран и дополнительно по одной строке сверху и снизу

## _Roll

* Mode: 'root',
* nextRoll: 'fsBonus', - Это типа какой следующий mode у нас будет
* balance: { betLevel: 2, coinValue: 5, currency: 'USD', scoreCents: Number, scoreCoins: Number, totalWinCents: 150, totalWinCoins: 25 }
* screen: [ ['j', 'q', 'iA'. 'wild', 'sccater'], [ ], [ ], [ ], [ ] ] // 5 x 5 – двухмерный массив, с экраном и доп строками сверху и снизу.
(!!! Если у тебя например нет данных прислать последнюю доп строку типа конец барабана – берем данные из начала барабана, т.е. закольцовываем)
* winLines: [ {count: 3, symbol: 'j', name: 'Jack', line: 4, win: 25}, ... ] – это теперь не стринги а массив с объектами
* fsBonus: { level: 2, multi: 3, countFS: 14, totalFSWinCoins: 150, totalFSWinCents: 25 }
* choiseBonus: { level: 3, multi: 2, totalChoiseWinCoins: 150, totalChoiseWinCents: 25, } – это сюда пихаем данные по бонусам
 
### Пример вариантов сделанного JSON от Саши:

_Initialise
{
"Balance":
{
"BetLevel":[1,2,3,4,5,6,7,8,9,10],
"CoinValue":[1,2,5,10,20,50,100],
"Currency":"USD",
"ScoreCents":11155028,
"ScoreCoins":11155028
},
"FirstScreen":
[	
["wild","wild","wild","wild","wild"],
["j","j","k","j","q"],
["k","iQ","q","k","j"],
["q","k","j","q","a"],
["j","j","k","j","q"]
],
"Lines":
[
[{"X":0,"Y":1},{"X":1,"Y":1},{"X":2,"Y":1},{"X":3,"Y":1},{"X":4,"Y":1}],
[{"X":0,"Y":0},{"X":1,"Y":0},{"X":2,"Y":0},{"X":3,"Y":0},{"X":4,"Y":0}],
[{"X":0,"Y":2},{"X":1,"Y":2},{"X":2,"Y":2},{"X":3,"Y":2},{"X":4,"Y":2}],
[{"X":0,"Y":0},{"X":1,"Y":1},{"X":2,"Y":2},{"X":3,"Y":1},{"X":4,"Y":0}],
[{"X":0,"Y":2},{"X":1,"Y":1},{"X":2,"Y":0},{"X":3,"Y":1},{"X":4,"Y":2}],
[{"X":0,"Y":0},{"X":1,"Y":0},{"X":2,"Y":1},{"X":3,"Y":0},{"X":4,"Y":0}],
[{"X":0,"Y":2},{"X":1,"Y":2},{"X":2,"Y":1},{"X":3,"Y":2},{"X":4,"Y":2}],
[{"X":0,"Y":1},{"X":1,"Y":0},{"X":2,"Y":0},{"X":3,"Y":0},{"X":4,"Y":1}],
[{"X":0,"Y":1},{"X":1,"Y":2},{"X":2,"Y":2},{"X":3,"Y":2},{"X":4,"Y":1}],
[{"X":0,"Y":2},{"X":1,"Y":1},{"X":2,"Y":1},{"X":3,"Y":1},{"X":4,"Y":2}],
[{"X":0,"Y":0},{"X":1,"Y":1},{"X":2,"Y":1},{"X":3,"Y":1},{"X":4,"Y":0}],
[{"X":0,"Y":0},{"X":1,"Y":1},{"X":2,"Y":1},{"X":3,"Y":1},{"X":4,"Y":2}],
[{"X":0,"Y":2},{"X":1,"Y":1},{"X":2,"Y":1},{"X":3,"Y":1},{"X":4,"Y":0}],
[{"X":0,"Y":0},{"X":1,"Y":0},{"X":2,"Y":1},{"X":3,"Y":2},{"X":4,"Y":2}],
[{"X":0,"Y":2},{"X":1,"Y":2},{"X":2,"Y":1},{"X":3,"Y":0},{"X":4,"Y":0}],
[{"X":0,"Y":0},{"X":1,"Y":0},{"X":2,"Y":0},{"X":3,"Y":1},{"X":4,"Y":2}],
[{"X":0,"Y":2},{"X":1,"Y":2},{"X":2,"Y":2},{"X":3,"Y":1},{"X":4,"Y":0}],
[{"X":0,"Y":0},{"X":1,"Y":1},{"X":2,"Y":2},{"X":3,"Y":2},{"X":4,"Y":2}],
[{"X":0,"Y":2},{"X":1,"Y":1},{"X":2,"Y":0},{"X":3,"Y":0},{"X":4,"Y":0}],
[{"X":0,"Y":1},{"X":1,"Y":1},{"X":2,"Y":2},{"X":3,"Y":1},{"X":4,"Y":1}],
[{"X":0,"Y":1},{"X":1,"Y":1},{"X":2,"Y":0},{"X":3,"Y":1},{"X":4,"Y":1}]
],
"Modes":["root","doors2","fsBonus"],
"Saved":null,
"SessionID":0,

"Symbols":
[
{"Name":"Jack","Symbol":"j"},
{"Name":"Queen","Symbol":"q"},
{"Name":"King","Symbol":"k"},
{"Name":"Ace","Symbol":"a"},
{"Name":"Young","Symbol":"iJ"},
{"Name":"Old Lady","Symbol":"iQ"},
{"Name":"German","Symbol":"iK"},
{"Name":"Queen of Spades","Symbol":"iA"},
{"Name":"Scatter","Symbol":"scatter"},
{"Name":"Wild","Symbol":"wild"},
{"Name":"Stacked Wild","Symbol":"sw"},
{"Name":"fscard","Symbol":"card"}
]
}
_Roll 
{
"Balance":
{
"BetLevel":1,
"CoinValue":1,
"Currency":"USD",
"ScoreCents":11154990,
"ScoreCoins":11154990,
"TotalWinCents":35,
"TotalWinCoins":35
},
"Mode":"root",
"NextMode":"root",
"FreeSpinsLeft":0,
"FreeSpinsWin":0,
"FsBonus":null,
"LinesCount":21,
"Screen":
[
["k","j","j","j","iK"],
["q","k","k","k","q"],
["j","q","q","q","j"],
["k","j","a","j","scatter"],
["a","iJ","iQ","k","wild"]
],
"WinLines":
[
{"Count":5,"Line":11,"Name":"Queen","Symbol":"q","Win":25},
{"Count":4,"Line":12,"Name":"Queen","Symbol":"q","Win":10}
]
}
_Roll pre fs
{
"Balance":
{	
"BetLevel":1,
"CoinValue":1,
"Currency":"USD",
"ScoreCents":11151869,
"ScoreCoins":11151869,
"TotalWinCents":0,
"TotalWinCoins":0
},
"Mode":"root",
"NextMode":"fsBonus",
"FreeSpinsLeft":15,
"FreeSpinsWin":15,
"FsBonus":null,
"LinesCount":21,
"Screen":
[
["k","j","j","q","j"],
["q","k","iQ","sw1","iQ"],
["j","a","a","sw2","scatter"],
["iJ","j","q","sw3","j"],
["k","q","j","j","q"]
],
"WinLines":
[
{"Count":1,"Line":-1,"Name":"Stacked Wild","Symbol":"sw","Win":0}
]
}
_Roll fs
{
"Balance":
{
"BetLevel":1,
"CoinValue":1,
"Currency":"USD",
"ScoreCents":11151836,
"ScoreCoins":11151836,
"TotalWinCents":0,
"TotalWinCoins":0
},
"Mode":"fsBonus",
"NextMode":"fsBonus",
"FreeSpinsLeft":9,
"FreeSpinsWin":0,
"FsBonus":
{
"CountFS":9,
"Level":1,
"Multi":2,
"TotalFSWinCents":156,
"TotalFSWinCoins":156
},
"LinesCount":21,
"Screen":
[
["k","iQ","iJ","j","q"],
["q","a","k","a","j"],
["iK","j","j","q","iJ"],
["iJ","k","q","j","k"],
["j","a","k","a","j"]
],
"WinLines":[]
}
_Roll fs pre end
{
"Balance":
{
"BetLevel":1,
"CoinValue":1,
"Currency":"USD",
"ScoreCents":11151819,
"ScoreCoins":11151819,
"TotalWinCents":50,
"TotalWinCoins":50
},
"Mode":"fsBonus",
"NextMode":"root",
"FreeSpinsLeft":0,
"FreeSpinsWin":0,
"FsBonus":
{
"CountFS":0,
"Level":7,
"Multi":5,
"TotalFSWinCents":656,
"TotalFSWinCoins":656
},
"LinesCount":21,
"Screen":
[
["j","k","iQ","k","q"],
["iQ","a","a","j","j"],
["q","q","q","iJ","k"],
["j","j","j","q","q"],
["k","a","k","iQ","a"]
],
"WinLines":
[
{"Count":3,"Line":1,"Name":"Queen","Symbol":"q","Win":4},
{"Count":3,"Line":3,"Name":"Jack","Symbol":"j","Win":3},
{"Count":3,"Line":17,"Name":"Jack","Symbol":"j","Win":3}
]
}

_Roll pre choice
{
"Balance":
{
"BetLevel":1,
"CoinValue":1,
"Currency":"USD",
"ScoreCents":11151532,
"ScoreCoins":11151532,
"TotalWinCents":63,
"TotalWinCoins":63
},
"Mode":"root",
"NextMode":"doors2",
"FreeSpinsLeft":0,
"FreeSpinsWin":0,
"FsBonus":null,
"LinesCount":21,
"Screen":
[
["k","a","j","j","wild"],
["scatter","q","iQ","scatter","a"],
["j","j","a","a","j"],
["k","scatter","iK","q","q"],
["iJ","q","j","j","k"]
],
"WinLines":
[
{"Count":3,"Line":-1,"Name":"Scatter","Symbol":"scatter","Win":63}
]
}

_Roll choice (x3)
{
"Balance":
{
"BetLevel":0,
"CoinValue":1,
"Currency":"USD",
"ScoreCents":11151536,
"ScoreCoins":11151536,
"TotalWinCents":4,
"TotalWinCoins":4
},
"Mode":"doors2",
"NextMode":"doors2",
"BonusEnd":false,
"CurrentValue":"+4",
"OldValues":[]
}
{
"Balance":
{
"BetLevel":0,
"CoinValue":1,
"Currency":"USD",
"ScoreCents":11151534,
"ScoreCoins":11151534,
"TotalWinCents":2,
"TotalWinCoins":2
},
"Mode":"doors2",
"NextMode":"doors2",
"BonusEnd":false,
"CurrentValue":"+2",
"OldValues":["+4"]
}
{
"Balance":
{
"BetLevel":0,
"CoinValue":1,
"Currency":"USD",
"ScoreCents":11151532,
"ScoreCoins":11151532,
"TotalWinCents":0,
"TotalWinCoins":0
},
"Mode":"doors2",
"NextMode":"root",
"BonusEnd":true,
"CurrentValue":"Exit",
"OldValues":["+4","+2"]
}


