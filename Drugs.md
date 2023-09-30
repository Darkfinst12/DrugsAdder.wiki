Here you can find a list of all default drugs and seeds.

* [Drugs](#drugs)<br>Default drugs.
* [Seeds](#seeds)<br>Default plants.

***

## Drogen

* [Kokain](#Kokain)

### Kokain

Addiction able: ja<br>
Addiction Points: 10<br>
Reduction: 1<br>
Reduction interval: 10min<br>
Overdose: 3<br>
Overdose interval: 10min<br>

#### Effects

| Effect |  Dauer  | Level | Probability |
|:-------|:-------:|:-----:|:-----------:|
| Speed  | 600-700 |  1-2  |    100%     |

*Dauer in Ticks*

#### Effects-Consume

| Points | Effect   |  Dauer  | Level | Probability |
|:------:|:---------|:-------:|:-----:|:-----------:|
|   15   | Speed    | 600-700 |  1-2  |    100%     |
|        |          |         |       |             |
|   30   | Weakness | 600-700 |  1-2  |     30%     |

*Dauer in Ticks*

#### Effects-Deprivation

| Points | Effect   | Duration | Level | Probability |
|:------:|:---------|:--------:|:-----:|:-----------:|
|   15   | Weakness | 600-700  |  1-2  |     30%     |
|        |          |          |       |             |
|   30   | Speed    | 600-700  |  1-2  |     30%     |
|   30   | Slowness | 600-700  |  1-2  |     30%     |

*Dauer in Ticks*

#### Server-Befehle

- 'say %player% has %drug% consumed!'

#### Spieler-Befehle

- 'say I have %drug% consumed!'

#### Titel

Title: 'You have %drug% consumed'<br>
Message: 'You have %drug% consumed'

***

## Samen

* [Kokain samen](#Kokain-Samen)

### Kokain samen

Same: 'drugsadder:coca_seeds'<br>
Wachstumszeit: 60sec<br>
Einmalige Ernte: ja<br>

#### Erlaubte Tools

|         Tool          | Schaden |
|:---------------------:|:-------:|
|     minecraft:air     |    0    |
| minecraft:diamond_hoe |    1    |

#### Ernte

|         Item          | Anzahl | Probability |
|:---------------------:|:------:|:-----------:|
| drugsadder:coca_leaf  |   1    |    100%     |
| drugsadder:coca_seeds |   1    |     10%     |

***