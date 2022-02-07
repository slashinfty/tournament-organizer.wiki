# Class: Tournament

[Tournament](../wiki/Tournament).Tournament

Class representing a tournament. All tournaments that are created will be a subclass of this.

## Hierarchy

- **`Tournament`**

  ↳ [`Swiss`](../wiki/Tournament.Swiss)

  ↳ [`RoundRobin`](../wiki/Tournament.RoundRobin)

  ↳ [`Elimination`](../wiki/Tournament.Elimination)

## Implements

- [`Structure`](../wiki/Tournament.Structure)

## Table of contents

### Constructors

- [constructor](../wiki/Tournament.Tournament#constructor)

### Properties

- [consolation](../wiki/Tournament.Tournament#consolation)
- [currentRound](../wiki/Tournament.Tournament#currentround)
- [format](../wiki/Tournament.Tournament#format)
- [id](../wiki/Tournament.Tournament#id)
- [matches](../wiki/Tournament.Tournament#matches)
- [name](../wiki/Tournament.Tournament#name)
- [playerLimit](../wiki/Tournament.Tournament#playerlimit)
- [players](../wiki/Tournament.Tournament#players)
- [pointsForDraw](../wiki/Tournament.Tournament#pointsfordraw)
- [pointsForWin](../wiki/Tournament.Tournament#pointsforwin)
- [sorting](../wiki/Tournament.Tournament#sorting)
- [startTime](../wiki/Tournament.Tournament#starttime)
- [status](../wiki/Tournament.Tournament#status)

### Methods

- [standings](../wiki/Tournament.Tournament#standings)

## Constructors

### constructor

• **new Tournament**(`opt`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `opt` | `Object` |
| `opt.consolation?` | `boolean` |
| `opt.format` | ``"single elimination"`` \| ``"double elimination"`` \| ``"swiss"`` \| ``"round robin"`` \| ``"double round robin"`` |
| `opt.id` | `string` |
| `opt.name` | `string` |
| `opt.playerLimit?` | `number` |
| `opt.pointsForDraw?` | `number` |
| `opt.pointsForWin?` | `number` |
| `opt.sorting?` | ``"none"`` \| ``"ascending"`` \| ``"descending"`` |

#### Defined in

[Tournament.ts:131](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L131)

## Properties

### consolation

• **consolation**: `boolean`

If there is a third place consolation match. Only used in elimination formats/playoffs.

**`default`** false

#### Implementation of

[Structure](../wiki/Tournament.Structure).[consolation](../wiki/Tournament.Structure#consolation)

#### Defined in

[Tournament.ts:87](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L87)

___

### currentRound

• **currentRound**: `number`

Current round of the tournament.

**`default`** 0

#### Implementation of

[Structure](../wiki/Tournament.Structure).[currentRound](../wiki/Tournament.Structure#currentround)

#### Defined in

[Tournament.ts:111](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L111)

___

### format

• **format**: ``"single elimination"`` \| ``"double elimination"`` \| ``"swiss"`` \| ``"round robin"`` \| ``"double round robin"``

Format for the first stage of the tournament.

**`default`** 'single elimination'

#### Implementation of

[Structure](../wiki/Tournament.Structure).[format](../wiki/Tournament.Structure#format)

#### Defined in

[Tournament.ts:75](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L75)

___

### id

• **id**: `string`

Unique ID of the tournament.

#### Implementation of

[Structure](../wiki/Tournament.Structure).[id](../wiki/Tournament.Structure#id)

#### Defined in

[Tournament.ts:63](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L63)

___

### matches

• **matches**: [`Match`](../wiki/Match.Match)[]

Array of all matches in the tournament.

**`default`** []

#### Implementation of

[Structure](../wiki/Tournament.Structure).[matches](../wiki/Tournament.Structure#matches)

#### Defined in

[Tournament.ts:126](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L126)

___

### name

• **name**: `string`

Name of the tournament.

**`default`** 'New Tournament'

#### Implementation of

[Structure](../wiki/Tournament.Structure).[name](../wiki/Tournament.Structure#name)

#### Defined in

[Tournament.ts:69](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L69)

___

### playerLimit

• **playerLimit**: `number`

Maximum number of players allowed to register for the tournament. If equal to 0, then there is no maximum.

**`default`** 0

#### Implementation of

[Structure](../wiki/Tournament.Structure).[playerLimit](../wiki/Tournament.Structure#playerlimit)

#### Defined in

[Tournament.ts:93](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L93)

___

### players

• **players**: [`Player`](../wiki/Player.Player)[]

Array of all players in the tournament.

**`default`** []

#### Implementation of

[Structure](../wiki/Tournament.Structure).[players](../wiki/Tournament.Structure#players)

#### Defined in

[Tournament.ts:120](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L120)

___

### pointsForDraw

• **pointsForDraw**: `number`

Number of points assigned to a drawn match.

**`default`** 0.5

#### Implementation of

[Structure](../wiki/Tournament.Structure).[pointsForDraw](../wiki/Tournament.Structure#pointsfordraw)

#### Defined in

[Tournament.ts:105](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L105)

___

### pointsForWin

• **pointsForWin**: `number`

Number of points assigned to a match win.

**`default`** 1

#### Implementation of

[Structure](../wiki/Tournament.Structure).[pointsForWin](../wiki/Tournament.Structure#pointsforwin)

#### Defined in

[Tournament.ts:99](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L99)

___

### sorting

• **sorting**: ``"none"`` \| ``"ascending"`` \| ``"descending"``

If players are sorted by a seed value, and the direction in which to sort them.

**`default`** 'none'

#### Implementation of

[Structure](../wiki/Tournament.Structure).[sorting](../wiki/Tournament.Structure#sorting)

#### Defined in

[Tournament.ts:81](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L81)

___

### startTime

• **startTime**: `Date`

Creation date and time of the tournament.

#### Implementation of

[Structure](../wiki/Tournament.Structure).[startTime](../wiki/Tournament.Structure#starttime)

#### Defined in

[Tournament.ts:114](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L114)

___

### status

• **status**: ``"registration"`` \| ``"active"`` \| ``"playoffs"`` \| ``"aborted"`` \| ``"finished"``

The current status of the tournament.

#### Implementation of

[Structure](../wiki/Tournament.Structure).[status](../wiki/Tournament.Structure#status)

#### Defined in

[Tournament.ts:129](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L129)

## Methods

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

#### Defined in

[Tournament.ts:171](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L171)
