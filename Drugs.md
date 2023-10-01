Here you can find a list of all default drugs and seeds.

* [Drugs](#drugs)<br>Default drugs.
* [Seeds](#seeds)<br>Default plants.

***

## Drugs

* [Cocaine](#cocaine)

### Cocaine

Addiction able: ja<br>
Addiction Points: 10<br>
Reduction: 1<br>
Reduction interval: 10min<br>
Overdose: 3<br>
Overdose interval: 10min<br>

#### Effects

| Effect | Duration | Level | Probability |
|:-------|:--------:|:-----:|:-----------:|
| Speed  | 600-700  |  1-2  |    100%     |

*Duration in Ticks*

#### Effects-Consume

| Points | Effect   | Duration | Level | Probability |
|:------:|:---------|:--------:|:-----:|:-----------:|
|   15   | Speed    | 600-700  |  1-2  |    100%     |
|        |          |          |       |             |
|   30   | Weakness | 600-700  |  1-2  |     30%     |

*Duration in Ticks*

#### Effects-Deprivation

| Points | Effect   | Duration | Level | Probability |
|:------:|:---------|:--------:|:-----:|:-----------:|
|   15   | Weakness | 600-700  |  1-2  |     30%     |
|        |          |          |       |             |
|   30   | Speed    | 600-700  |  1-2  |     30%     |
|   30   | Slowness | 600-700  |  1-2  |     30%     |

*Duration in Ticks*

#### Server-Commands

- 'say %player% has %drug% consumed!'

#### Player-Commands

- 'say I have %drug% consumed!'

#### Titel

Title: 'You have %drug% consumed'<br>
Message: 'You have %drug% consumed'

***

## Seeds

* [Cocaine seeds](#cocaine-seeds)

### Cocaine seeds

Same: 'drugsadder:coca_seeds'<br>
Growth Time: 60sec<br>
Onetime Harvest: yes<br>

#### Allowed Tools

|         Tool          | Damage |
|:---------------------:|:------:|
|     minecraft:air     |   0    |
| minecraft:diamond_hoe |   1    |

#### Harvest

|         Item          | Amount | Probability |
|:---------------------:|:------:|:-----------:|
| drugsadder:coca_leaf  |   1    |    100%     |
| drugsadder:coca_seeds |   1    |     10%     |

***