# Requests

## Init

* Lines : Array [
0: [ {x: 0, y: 1}, {x: 1, y: 2}, ...],
1: [ {x: 1, y: 2}, ....],
....
]
* Modes: ['root', 'fsBonus', 'choiseBonus', 'fsBonusGold', ...]
* SessionID: Number
* Balance: {
betLevel: [ ],
coinValue: [ ],
currency: 'USD',
scoreCents: Number,
scoreCoins: Number
}
* Settings: null (в разработке),
* Session: {
...
}
* symbols [{symbol:j, name: Jack}, {symbol:q, name: Queen}.......]
* firstScreen: [ ['j', 'q', 'iA'. 'wild', 'scatter'], [ ], [ ], [ ], [ ] ] // 5 x 5


## Roll

* Mode: 'root',
* nextRoll: 'fsBonus',
* balance: {
betLevel: 2,
coinValue: 5,
currency: 'USD',
scoreCents: Number,
scoreCoins: Number,
totalWinCents: 150,
totalWinCoins: 25
}
* screen: [ ['j', 'q', 'iA'. 'wild', 'sccater'], [ ], [ ], [ ], [ ] ] // 5 x 5
* winLines: [
{count: 3, symbol: 'j', name: 'Jack', line: 4, win: 25},
...
]
* fsBonus: {
level: 2, multi: 3, countFS: 14, totalFSWinCoins: 150, totalFSWinCents: 25 
}
* choiseBonus: {
level: 3, multi: 2, totalChoiseWinCoins: 150, totalChoiseWinCents: 25, 
}