# Class: Elimination

[Tournament](../wiki/Tournament).Elimination

Class representing an elimination tournament.

## Hierarchy

- [`Tournament`](../wiki/Tournament.Tournament)

  ↳ **`Elimination`**

## Table of contents

### Constructors

- [constructor](../wiki/Tournament.Elimination#constructor)

### Properties

- [consolation](../wiki/Tournament.Elimination#consolation)
- [currentRound](../wiki/Tournament.Elimination#currentround)
- [double](../wiki/Tournament.Elimination#double)
- [format](../wiki/Tournament.Elimination#format)
- [id](../wiki/Tournament.Elimination#id)
- [matches](../wiki/Tournament.Elimination#matches)
- [name](../wiki/Tournament.Elimination#name)
- [playerLimit](../wiki/Tournament.Elimination#playerlimit)
- [players](../wiki/Tournament.Elimination#players)
- [pointsForDraw](../wiki/Tournament.Elimination#pointsfordraw)
- [pointsForWin](../wiki/Tournament.Elimination#pointsforwin)
- [sorting](../wiki/Tournament.Elimination#sorting)
- [startTime](../wiki/Tournament.Elimination#starttime)
- [status](../wiki/Tournament.Elimination#status)

### Methods

- [addPlayer](../wiki/Tournament.Elimination#addplayer)
- [removePlayer](../wiki/Tournament.Elimination#removeplayer)
- [result](../wiki/Tournament.Elimination#result)
- [standings](../wiki/Tournament.Elimination#standings)
- [startEvent](../wiki/Tournament.Elimination#startevent)

## Constructors

### constructor

• **new Elimination**(`opt`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `opt` | `Object` |
| `opt.consolation?` | `boolean` |
| `opt.double?` | `boolean` |
| `opt.format` | ``"single elimination"`` \| ``"double elimination"`` \| ``"swiss"`` \| ``"round robin"`` \| ``"double round robin"`` |
| `opt.id` | `string` |
| `opt.name` | `string` |
| `opt.playerLimit?` | `number` |
| `opt.pointsForDraw?` | `number` |
| `opt.pointsForWin?` | `number` |
| `opt.sorting?` | ``"none"`` \| ``"ascending"`` \| ``"descending"`` |

#### Overrides

[Tournament](../wiki/Tournament.Tournament).[constructor](../wiki/Tournament.Tournament#constructor)

#### Defined in

[Tournament.ts:1338](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L1338)

## Properties

### consolation

• **consolation**: `boolean`

If there is a third place consolation match. Only used in elimination formats/playoffs.

**`default`** false

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[consolation](../wiki/Tournament.Tournament#consolation)

#### Defined in

[Tournament.ts:87](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L87)

___

### currentRound

• **currentRound**: `number`

Current round of the tournament.

**`default`** 0

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[currentRound](../wiki/Tournament.Tournament#currentround)

#### Defined in

[Tournament.ts:111](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L111)

___

### double

• **double**: `boolean`

Whether or not to do double elimination.

**`default`** false

#### Defined in

[Tournament.ts:1330](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L1330)

___

### format

• **format**: ``"single elimination"`` \| ``"double elimination"`` \| ``"swiss"`` \| ``"round robin"`` \| ``"double round robin"``

Format for the first stage of the tournament.

**`default`** 'single elimination'

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[format](../wiki/Tournament.Tournament#format)

#### Defined in

[Tournament.ts:75](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L75)

___

### id

• **id**: `string`

Unique ID of the tournament.

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[id](../wiki/Tournament.Tournament#id)

#### Defined in

[Tournament.ts:63](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L63)

___

### matches

• **matches**: [`Match`](../wiki/Match.Match)[]

Array of all matches in the tournament.

**`default`** []

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[matches](../wiki/Tournament.Tournament#matches)

#### Defined in

[Tournament.ts:126](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L126)

___

### name

• **name**: `string`

Name of the tournament.

**`default`** 'New Tournament'

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[name](../wiki/Tournament.Tournament#name)

#### Defined in

[Tournament.ts:69](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L69)

___

### playerLimit

• **playerLimit**: `number`

Maximum number of players allowed to register for the tournament. If equal to 0, then there is no maximum.

**`default`** 0

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[playerLimit](../wiki/Tournament.Tournament#playerlimit)

#### Defined in

[Tournament.ts:93](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L93)

___

### players

• **players**: [`Player`](../wiki/Player.Player)[]

Array of all players in the tournament.

**`default`** []

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[players](../wiki/Tournament.Tournament#players)

#### Defined in

[Tournament.ts:120](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L120)

___

### pointsForDraw

• **pointsForDraw**: `number`

Number of points assigned to a drawn match.

**`default`** 0.5

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[pointsForDraw](../wiki/Tournament.Tournament#pointsfordraw)

#### Defined in

[Tournament.ts:105](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L105)

___

### pointsForWin

• **pointsForWin**: `number`

Number of points assigned to a match win.

**`default`** 1

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[pointsForWin](../wiki/Tournament.Tournament#pointsforwin)

#### Defined in

[Tournament.ts:99](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L99)

___

### sorting

• **sorting**: ``"none"`` \| ``"ascending"`` \| ``"descending"``

If players are sorted by a seed value, and the direction in which to sort them.

**`default`** 'none'

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[sorting](../wiki/Tournament.Tournament#sorting)

#### Defined in

[Tournament.ts:81](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L81)

___

### startTime

• **startTime**: `Date`

Creation date and time of the tournament.

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[startTime](../wiki/Tournament.Tournament#starttime)

#### Defined in

[Tournament.ts:114](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L114)

___

### status

• **status**: ``"registration"`` \| ``"active"`` \| ``"playoffs"`` \| ``"aborted"`` \| ``"finished"``

The current status of the tournament.

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[status](../wiki/Tournament.Tournament#status)

#### Defined in

[Tournament.ts:129](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L129)

## Methods

### addPlayer

▸ **addPlayer**(`opt`): [`Player`](../wiki/Player.Player)

Create a new player and add them to the tournament.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `opt` | `Object` | User-defined options for a new player. |
| `opt.alias` | `string` | - |
| `opt.id?` | `string` | - |
| `opt.seed?` | `number` | - |

#### Returns

[`Player`](../wiki/Player.Player)

The newly created player.

#### Defined in

[Tournament.ts:1400](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L1400)

___

### removePlayer

▸ **removePlayer**(`id`): [`Player`](../wiki/Player.Player)

Remove a player from the tournament.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | ID of the player to remove. |

#### Returns

[`Player`](../wiki/Player.Player)

The player that was removed.

#### Defined in

[Tournament.ts:1428](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L1428)

___

### result

▸ **result**(`res`): `void`

Record a result for the tournament.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `res` | `Object` | Match ID and array containing player one's games won and player two's games won. |
| `res.match` | `string` | - |
| `res.result` | [`number`, `number`] | - |

#### Returns

`void`

#### Defined in

[Tournament.ts:1386](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L1386)

___

### standings

▸ **standings**(`active?`): [`Player`](../wiki/Player.Player)[]

Get the current standings of the tournament.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `active?` | `boolean` | If only active players are included in standings (default is true). |

#### Returns

[`Player`](../wiki/Player.Player)[]

Sorted array of players

#### Inherited from

[Tournament](../wiki/Tournament.Tournament).[standings](../wiki/Tournament.Tournament#standings)

#### Defined in

[Tournament.ts:171](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L171)

___

### startEvent

▸ **startEvent**(): `void`

Starts the tournament.

#### Returns

`void`

#### Defined in

[Tournament.ts:1363](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L1363)
