# Interface: Structure

[Tournament](../wiki/Tournament).Structure

Defines the properties that could be included in a tournament. Primarily used for loading tournaments and using tiebreakers. All definitions are found in [Tournament classes](../wiki/Tournament#classes).

## Implemented by

- [`Tournament`](../wiki/Tournament.Tournament)

## Table of contents

### Properties

- [bestOf](../wiki/Tournament.Structure#bestof)
- [consolation](../wiki/Tournament.Structure#consolation)
- [currentRound](../wiki/Tournament.Structure#currentround)
- [cut](../wiki/Tournament.Structure#cut)
- [double](../wiki/Tournament.Structure#double)
- [format](../wiki/Tournament.Structure#format)
- [id](../wiki/Tournament.Structure#id)
- [matches](../wiki/Tournament.Structure#matches)
- [name](../wiki/Tournament.Structure#name)
- [playerLimit](../wiki/Tournament.Structure#playerlimit)
- [players](../wiki/Tournament.Structure#players)
- [playoffs](../wiki/Tournament.Structure#playoffs)
- [pointsForDraw](../wiki/Tournament.Structure#pointsfordraw)
- [pointsForWin](../wiki/Tournament.Structure#pointsforwin)
- [rounds](../wiki/Tournament.Structure#rounds)
- [sorting](../wiki/Tournament.Structure#sorting)
- [startTime](../wiki/Tournament.Structure#starttime)
- [status](../wiki/Tournament.Structure#status)
- [tiebreakers](../wiki/Tournament.Structure#tiebreakers)

## Properties

### bestOf

• `Optional` **bestOf**: `number`

#### Defined in

[Tournament.ts:26](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L26)

___

### consolation

• **consolation**: `boolean`

#### Defined in

[Tournament.ts:15](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L15)

___

### currentRound

• **currentRound**: `number`

#### Defined in

[Tournament.ts:19](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L19)

___

### cut

• `Optional` **cut**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `limit` | `number` |
| `type` | ``"none"`` \| ``"rank"`` \| ``"points"`` |

#### Defined in

[Tournament.ts:27](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L27)

___

### double

• `Optional` **double**: `boolean`

#### Defined in

[Tournament.ts:42](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L42)

___

### format

• **format**: ``"single elimination"`` \| ``"double elimination"`` \| ``"swiss"`` \| ``"round robin"`` \| ``"double round robin"``

#### Defined in

[Tournament.ts:13](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L13)

___

### id

• **id**: `string`

#### Defined in

[Tournament.ts:11](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L11)

___

### matches

• **matches**: [`Match`](../wiki/Match)[]

#### Defined in

[Tournament.ts:22](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L22)

___

### name

• **name**: `string`

#### Defined in

[Tournament.ts:12](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L12)

___

### playerLimit

• **playerLimit**: `number`

#### Defined in

[Tournament.ts:16](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L16)

___

### players

• **players**: [`Player`](../wiki/Player)[]

#### Defined in

[Tournament.ts:21](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L21)

___

### playoffs

• `Optional` **playoffs**: ``"single elimination"`` \| ``"double elimination"`` \| ``"none"``

#### Defined in

[Tournament.ts:25](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L25)

___

### pointsForDraw

• **pointsForDraw**: `number`

#### Defined in

[Tournament.ts:18](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L18)

___

### pointsForWin

• **pointsForWin**: `number`

#### Defined in

[Tournament.ts:17](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L17)

___

### rounds

• `Optional` **rounds**: `number`

#### Defined in

[Tournament.ts:24](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L24)

___

### sorting

• **sorting**: ``"none"`` \| ``"ascending"`` \| ``"descending"``

#### Defined in

[Tournament.ts:14](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L14)

___

### startTime

• **startTime**: `Date`

#### Defined in

[Tournament.ts:20](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L20)

___

### status

• **status**: ``"registration"`` \| ``"active"`` \| ``"playoffs"`` \| ``"aborted"`` \| ``"finished"``

#### Defined in

[Tournament.ts:23](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L23)

___

### tiebreakers

• `Optional` **tiebreakers**: [``"median buchholz"`` \| ``"solkoff"`` \| ``"sonneborn berger"`` \| ``"cumulative"`` \| ``"versus"`` \| ``"game win percentage"`` \| ``"opponent game win percentage"`` \| ``"opponent match win percentage"`` \| ``"opponent opponent match win percentage"``]

#### Defined in

[Tournament.ts:31](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Tournament.ts#L31)
