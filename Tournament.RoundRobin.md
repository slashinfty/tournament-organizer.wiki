# Class: RoundRobin

[Tournament](../wiki/Tournament).RoundRobin

Class representing a round-robin pairing tournament.

## Hierarchy

- [`Tournament`](../wiki/Tournament.Tournament)

  ↳ **`RoundRobin`**

## Table of contents

### Constructors

- [constructor](../wiki/Tournament.RoundRobin#constructor)

### Properties

- [bestOf](../wiki/Tournament.RoundRobin#bestof)
- [consolation](../wiki/Tournament.RoundRobin#consolation)
- [currentRound](../wiki/Tournament.RoundRobin#currentround)
- [cut](../wiki/Tournament.RoundRobin#cut)
- [double](../wiki/Tournament.RoundRobin#double)
- [format](../wiki/Tournament.RoundRobin#format)
- [id](../wiki/Tournament.RoundRobin#id)
- [matches](../wiki/Tournament.RoundRobin#matches)
- [name](../wiki/Tournament.RoundRobin#name)
- [playerLimit](../wiki/Tournament.RoundRobin#playerlimit)
- [players](../wiki/Tournament.RoundRobin#players)
- [playoffs](../wiki/Tournament.RoundRobin#playoffs)
- [pointsForDraw](../wiki/Tournament.RoundRobin#pointsfordraw)
- [pointsForWin](../wiki/Tournament.RoundRobin#pointsforwin)
- [sorting](../wiki/Tournament.RoundRobin#sorting)
- [startTime](../wiki/Tournament.RoundRobin#starttime)
- [status](../wiki/Tournament.RoundRobin#status)
- [tiebreakers](../wiki/Tournament.RoundRobin#tiebreakers)

### Methods

- [addPlayer](../wiki/Tournament.RoundRobin#addplayer)
- [enterResult](../wiki/Tournament.RoundRobin#enterresult)
- [eraseResult](../wiki/Tournament.RoundRobin#eraseresult)
- [nextRound](../wiki/Tournament.RoundRobin#nextround)
- [removePlayer](../wiki/Tournament.RoundRobin#removeplayer)
- [standings](../wiki/Tournament.RoundRobin#standings)
- [startEvent](../wiki/Tournament.RoundRobin#startevent)

## Constructors

### constructor

• **new RoundRobin**(`opt`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `opt` | `Object` |
| `opt.bestOf?` | `number` |
| `opt.consolation?` | `boolean` |
| `opt.cut?` | `Object` |
| `opt.cut.limit` | `number` |
| `opt.cut.type` | ``"none"`` \| ``"rank"`` \| ``"points"`` |
| `opt.double?` | `boolean` |
| `opt.format` | ``"single elimination"`` \| ``"double elimination"`` \| ``"swiss"`` \| ``"round robin"`` \| ``"double round robin"`` |
| `opt.id` | `string` |
| `opt.name` | `string` |
| `opt.playerLimit?` | `number` |
| `opt.playoffs?` | ``"single elimination"`` \| ``"double elimination"`` \| ``"none"`` |
| `opt.pointsForDraw?` | `number` |
| `opt.pointsForWin?` | `number` |
| `opt.sorting?` | ``"none"`` \| ``"ascending"`` \| ``"descending"`` |
| `opt.tiebreakers?` | [``"median buchholz"`` \| ``"solkoff"`` \| ``"sonneborn berger"`` \| ``"cumulative"`` \| ``"versus"`` \| ``"game win percentage"`` \| ``"opponent game win percentage"`` \| ``"opponent match win percentage"`` \| ``"opponent opponent match win percentage"``] |

#### Overrides

[Tournament](../wiki/Tournament.Tournament).[constructor](../wiki/Tournament.Tournament#constructor)

#### Defined in

[Tournament.ts:974](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L974)

## Properties

### bestOf

• **bestOf**: `number`

Number of possible games for a match.

**`default`** 1

#### Defined in

[Tournament.ts:941](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L941)

___

### consolation

• **consolation**: `boolean`

If there is a third place consolation match. Only used in elimination formats/playoffs.

**`default`** false

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[consolation](../wiki/Tournament.Tournament#consolation)

#### Defined in

[Tournament.ts:87](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L87)

___

### currentRound

• **currentRound**: `number`

Current round of the tournament.

**`default`** 0

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[currentRound](../wiki/Tournament.Tournament#currentround)

#### Defined in

[Tournament.ts:111](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L111)

___

### cut

• **cut**: `Object`

How to cut for playoffs.

**`default`** {type: 'none', limit: 0}

#### Type declaration

| Name | Type |
| :------ | :------ |
| `limit` | `number` |
| `type` | ``"none"`` \| ``"rank"`` \| ``"points"`` |

#### Defined in

[Tournament.ts:947](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L947)

___

### double

• **double**: `boolean`

If the tournament is double round-robin or not.

**`default`** false

#### Defined in

[Tournament.ts:956](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L956)

___

### format

• **format**: ``"single elimination"`` \| ``"double elimination"`` \| ``"swiss"`` \| ``"round robin"`` \| ``"double round robin"``

Format for the first stage of the tournament.

**`default`** 'single elimination'

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[format](../wiki/Tournament.Tournament#format)

#### Defined in

[Tournament.ts:75](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L75)

___

### id

• **id**: `string`

Unique ID of the tournament.

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[id](../wiki/Tournament.Tournament#id)

#### Defined in

[Tournament.ts:63](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L63)

___

### matches

• **matches**: [`Match`](../wiki/Match)[]

Array of all matches in the tournament.

**`default`** []

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[matches](../wiki/Tournament.Tournament#matches)

#### Defined in

[Tournament.ts:126](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L126)

___

### name

• **name**: `string`

Name of the tournament.

**`default`** 'New Tournament'

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[name](../wiki/Tournament.Tournament#name)

#### Defined in

[Tournament.ts:69](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L69)

___

### playerLimit

• **playerLimit**: `number`

Maximum number of players allowed to register for the tournament. If equal to 0, then there is no maximum.

**`default`** 0

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[playerLimit](../wiki/Tournament.Tournament#playerlimit)

#### Defined in

[Tournament.ts:93](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L93)

___

### players

• **players**: [`Player`](../wiki/Player)[]

Array of all players in the tournament.

**`default`** []

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[players](../wiki/Tournament.Tournament#players)

#### Defined in

[Tournament.ts:120](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L120)

___

### playoffs

• **playoffs**: ``"single elimination"`` \| ``"double elimination"`` \| ``"none"``

Format for the playoffs.

**`default`** 'none'

#### Defined in

[Tournament.ts:935](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L935)

___

### pointsForDraw

• **pointsForDraw**: `number`

Number of points assigned to a drawn match.

**`default`** 0.5

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[pointsForDraw](../wiki/Tournament.Tournament#pointsfordraw)

#### Defined in

[Tournament.ts:105](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L105)

___

### pointsForWin

• **pointsForWin**: `number`

Number of points assigned to a match win.

**`default`** 1

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[pointsForWin](../wiki/Tournament.Tournament#pointsforwin)

#### Defined in

[Tournament.ts:99](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L99)

___

### sorting

• **sorting**: ``"none"`` \| ``"ascending"`` \| ``"descending"``

If players are sorted by a seed value, and the direction in which to sort them.

**`default`** 'none'

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[sorting](../wiki/Tournament.Tournament#sorting)

#### Defined in

[Tournament.ts:81](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L81)

___

### startTime

• **startTime**: `Date`

Creation date and time of the tournament.

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[startTime](../wiki/Tournament.Tournament#starttime)

#### Defined in

[Tournament.ts:114](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L114)

___

### status

• **status**: ``"registration"`` \| ``"active"`` \| ``"playoffs"`` \| ``"aborted"`` \| ``"finished"``

The current status of the tournament.

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[status](../wiki/Tournament.Tournament#status)

#### Defined in

[Tournament.ts:129](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L129)

___

### tiebreakers

• **tiebreakers**: [``"median buchholz"`` \| ``"solkoff"`` \| ``"sonneborn berger"`` \| ``"cumulative"`` \| ``"versus"`` \| ``"game win percentage"`` \| ``"opponent game win percentage"`` \| ``"opponent match win percentage"`` \| ``"opponent opponent match win percentage"``]

Tiebreakers that will be used for the tournament in order of precedence.

**`default`** ['sonneborn berger', 'versus']

#### Defined in

[Tournament.ts:962](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L962)

## Methods

### addPlayer

▸ **addPlayer**(`opt`): [`Player`](../wiki/Player)

Create a new player and add them to the tournament.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `opt` | `Object` | User-defined options for a new player. |
| `opt.alias` | `string` | - |
| `opt.id?` | `string` | - |
| `opt.seed?` | `number` | - |

#### Returns

[`Player`](../wiki/Player)

The newly created player.

#### Defined in

[Tournament.ts:1221](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L1221)

___

### enterResult

▸ **enterResult**(`match`, `result`): `void`

Record a result for the tournament.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `match` | `string` | ID for the match being reported. |
| `result` | [`number`, `number`, number?] | Array containing player one's game wins, player two's game wins, and (optionally) the number of draws. |

#### Returns

`void`

#### Defined in

[Tournament.ts:1145](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L1145)

___

### eraseResult

▸ **eraseResult**(`match`): `void`

Erase the result of a reported match.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `match` | `string` | ID for the match to reset. |

#### Returns

`void`

#### Defined in

[Tournament.ts:1164](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L1164)

___

### nextRound

▸ **nextRound**(): `void`

Create the next round of the tournament.

#### Returns

`void`

#### Defined in

[Tournament.ts:1067](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L1067)

___

### removePlayer

▸ **removePlayer**(`id`): [`Player`](../wiki/Player)

Remove a player from the tournament.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | ID of the player to remove. |

#### Returns

[`Player`](../wiki/Player)

The player that was removed.

#### Defined in

[Tournament.ts:1249](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L1249)

___

### standings

▸ **standings**(`active?`): [`Player`](../wiki/Player)[]

Get the current standings of the tournament.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `active?` | `boolean` | If only active players are included in standings (default is true). |

#### Returns

[`Player`](../wiki/Player)[]

Sorted array of players

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[standings](../wiki/Tournament.Tournament#standings)

#### Defined in

[Tournament.ts:171](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L171)

___

### startEvent

▸ **startEvent**(): `void`

Starts the tournament.

#### Returns

`void`

#### Defined in

[Tournament.ts:1026](https://github.com/slashinfty/tournament-organizer/blob/486b7d4/src/Tournament.ts#L1026)
