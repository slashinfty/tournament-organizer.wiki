# Class: Match

[Match](../wiki/Match).Match

Class representing a match.

## Table of contents

### Constructors

- [constructor](../wiki/Match.Match#constructor)

### Properties

- [active](../wiki/Match.Match#active)
- [id](../wiki/Match.Match#id)
- [losersPath](../wiki/Match.Match#loserspath)
- [match](../wiki/Match.Match#match)
- [playerOne](../wiki/Match.Match#playerone)
- [playerTwo](../wiki/Match.Match#playertwo)
- [result](../wiki/Match.Match#result)
- [round](../wiki/Match.Match#round)
- [winnersPath](../wiki/Match.Match#winnerspath)

## Constructors

### constructor

• **new Match**(`opt`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `opt` | `Object` |
| `opt.active?` | `boolean` |
| `opt.id` | `string` |
| `opt.losersPath?` | `string` |
| `opt.match` | `number` |
| `opt.playerOne?` | `string` |
| `opt.playerTwo?` | `string` |
| `opt.round` | `number` |
| `opt.winnersPath?` | `string` |

#### Defined in

[Match.ts:53](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Match.ts#L53)

## Properties

### active

• **active**: `boolean`

If the match is currently active and awaiting a result.

**`default`** false

#### Defined in

[Match.ts:29](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Match.ts#L29)

___

### id

• **id**: `string`

Unique ID of the match.

#### Defined in

[Match.ts:5](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Match.ts#L5)

___

### losersPath

• **losersPath**: `string`

ID of the next match for the loser (if it exists) in an elimination tournament/playoffs.

**`default`** null

#### Defined in

[Match.ts:51](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Match.ts#L51)

___

### match

• **match**: `number`

Match number for the round.

#### Defined in

[Match.ts:11](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Match.ts#L11)

___

### playerOne

• **playerOne**: `string`

ID of player one.

**`default`** null

#### Defined in

[Match.ts:17](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Match.ts#L17)

___

### playerTwo

• **playerTwo**: `string`

ID of player two.

**`default`** null

#### Defined in

[Match.ts:23](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Match.ts#L23)

___

### result

• **result**: `Object`

Result of the match.

**`default`** {playerOneWins: 0, playerTwoWins: 0, draws: 0}

#### Type declaration

| Name | Type |
| :------ | :------ |
| `draws` | `number` |
| `playerOneWins` | `number` |
| `playerTwoWins` | `number` |

#### Defined in

[Match.ts:35](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Match.ts#L35)

___

### round

• **round**: `number`

Round number for the match.

#### Defined in

[Match.ts:8](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Match.ts#L8)

___

### winnersPath

• **winnersPath**: `string`

ID of the next match for the winner in an elimination tournament/playoffs.

**`default`** null

#### Defined in

[Match.ts:45](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Match.ts#L45)
