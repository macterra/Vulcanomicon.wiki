# prisoners dilemma 

The prisoners' dilemma is a two-player game with four payouts: the reward if both players co-operate, the punishment if both defect, or the temptation and sucker if one defects and one co-operates respectively.

| payout       | value |
|--------------|---|
| R reward     | 2 |
| P punishment | 1 |
| T temptation | 3 |
| S sucker     | 0 |

The dilemma is that no matter how what move the other player makes you are always better off by defecting. But if you both defect then you are both worse off than if you both co-operate.

|               | defect | cooperate |
|---------------|--------|-----------|
| **defect**    | 1/1    | 3/0       |
| **cooperate** | 0/3    | 2/2       |

## empathy, apathy, antipathy

One possible way to resolve the dilemma is to add empathy to the game. In this version each player can value the other player's payout in addition to their own. Technically empathy can be modeled with a factor that varies between -1 and +1 which can be interpreted as a range between maximum antipathy (hatred) and maximum empathy (love). The product of the player's empathy factor and the other player's payout is added to the player's own payout to arrive at a final score. 

Let's consider 5 simple cases for the empathy factor: +1.0, +0.5, 0.0, -0.5, -1.0. The middle case, 0, corresponds to maximum apathy and is identical to the classical prisoners' dilemma.

| empathy=+1.0  | defect | cooperate |
|---------------|--------|-----------|
| **defect**    | 1/1 = 2   | 3/0 = 3 |
| **cooperate** | 0/3 = 3   | 2/2 = 4 |

| empathy=+0.5  | defect | cooperate |
|---------------|--------|-----------|
| **defect**    | 1/1 = 1.5  | 3/0 = 3  |
| **cooperate** | 0/3 = 1.5  | 2/2 = 3  |

| empathy=+0.0  | defect | cooperate |
|---------------|--------|-----------|
| **defect**    | 1/1 = 1  | 3/0 = 3  |
| **cooperate** | 0/3 = 0  | 2/2 = 2  |

| empathy=-0.5  | defect | cooperate |
|---------------|--------|-----------|
| **defect**    | 1/1 =  0.5 | 3/0 = 3  |
| **cooperate** | 0/3 = -1.5 | 2/2 = 1  |

| empathy=-1.0  | defect | cooperate |
|---------------|--------|-----------|
| **defect**    | 1/1 =  0  | 3/0 = 3  |
| **cooperate** | 0/3 = -3  | 2/2 = 0  |

Notice that the indifference point for these payout values is empathy=0.5, the player gets the same score whether they cooperate or defect.

```
S + ET = P + EP
ET - EP = P - S
E(T - P) = P - S
E = (P-S)/(T-P) = (1-0)/(3-1) = 0.5 = minimum empathy to cooperate
```

