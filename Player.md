# Class: Player

Class representing a player.

## Table of contents

### Constructors

- [constructor](../wiki/Player#constructor)

### Properties

- [active](../wiki/Player#active)
- [alias](../wiki/Player#alias)
- [bsn](../wiki/Player#bsn)
- [gameCount](../wiki/Player#gamecount)
- [gamePoints](../wiki/Player#gamepoints)
- [id](../wiki/Player#id)
- [initialByes](../wiki/Player#initialbyes)
- [matchCount](../wiki/Player#matchcount)
- [matchPoints](../wiki/Player#matchpoints)
- [pairUpDown](../wiki/Player#pairupdown)
- [pairingBye](../wiki/Player#pairingbye)
- [results](../wiki/Player#results)
- [seed](../wiki/Player#seed)
- [tiebreakers](../wiki/Player#tiebreakers)

## Constructors

### constructor

• **new Player**(`opt`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `opt` | `Object` |
| `opt.alias` | `string` |
| `opt.id` | `string` |
| `opt.initialByes?` | `number` |
| `opt.seed?` | `number` |

#### Defined in

[Player.ts:94](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L94)

## Properties

### active

• **active**: `boolean`

If the player is actively in the tournament.

**`default`** true

#### Defined in

[Player.ts:62](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L62)

___

### alias

• **alias**: `string`

Name of the player.

#### Defined in

[Player.ts:8](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L8)

___

### bsn

• **bsn**: `number`

In-bracket sequence number, used for Swiss pairings.

**`default`** 0

#### Defined in

[Player.ts:56](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L56)

___

### gameCount

• **gameCount**: `number`

Number of games played.

**`default`** 0

#### Defined in

[Player.ts:44](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L44)

___

### gamePoints

• **gamePoints**: `number`

Number of game points.

**`default`** 0

#### Defined in

[Player.ts:50](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L50)

___

### id

• **id**: `string`

Unique ID of the player.

#### Defined in

[Player.ts:5](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L5)

___

### initialByes

• **initialByes**: `number`

Number of initial byes for a player in a Swiss tournament.

**`default`** 0

#### Defined in

[Player.ts:20](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L20)

___

### matchCount

• **matchCount**: `number`

Number of matches played.

**`default`** 0

#### Defined in

[Player.ts:32](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L32)

___

### matchPoints

• **matchPoints**: `number`

Number of match points.

**`default`** 0

#### Defined in

[Player.ts:38](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L38)

___

### pairUpDown

• **pairUpDown**: `boolean`

If the player has been paired up/down in a Swiss tournament.

**`default`** false

#### Defined in

[Player.ts:32](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Player.ts#L32)

___

### pairingBye

• **pairingBye**: `boolean`

If the player has received a pairing bye.

**`default`** false

#### Defined in

[Player.ts:26](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L26)

___

### results

• **results**: { `gamePoints`: `number` ; `games`: `number` ; `match`: `string` ; `matchPoints`: `number` ; `opponent`: `string` ; `outcome`: ``"win"`` \| ``"loss"`` \| ``"draw"`` \| ``"bye"`` ; `round`: `number`  }[]

Results from each match.

**`default`** []

#### Defined in

[Player.ts:68](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L68)

___

### seed

• **seed**: `number`

Seed value for the player, if players are to be sorted.

**`default`** 0

#### Defined in

[Player.ts:14](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L14)

___

### tiebreakers

• **tiebreakers**: `Object`

Tiebreaker values for Swiss and round-robin tournaments.

**`default`** {medianBuchholz: 0, solkoff: 0, sonnebornBerger: 0, cumulative: 0, oppCumulative: 0, matchWinPct: 0, oppMatchWinPct: 0, oppOppMatchWinPct: 0, gameWinPct: 0, oppGameWinPct: 0}

#### Type declaration

| Name | Type |
| :------ | :------ |
| `cumulative` | `number` |
| `gameWinPct` | `number` |
| `matchWinPct` | `number` |
| `medianBuchholz` | `number` |
| `oppCumulative` | `number` |
| `oppGameWinPct` | `number` |
| `oppMatchWinPct` | `number` |
| `oppOppMatchWinPct` | `number` |
| `solkoff` | `number` |
| `sonnebornBerger` | `number` |

#### Defined in

[Player.ts:81](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Player.ts#L81)
