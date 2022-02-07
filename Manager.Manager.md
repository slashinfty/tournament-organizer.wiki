# Class: Manager

[Manager](../wiki/Manager).Manager

Class representing an event manager.

## Table of contents

### Constructors

- [constructor](../wiki/Manager.Manager#constructor)

### Properties

- [tournaments](../wiki/Manager.Manager#tournaments)

### Methods

- [deleteTournament](../wiki/Manager.Manager#deletetournament)
- [loadTournament](../wiki/Manager.Manager#loadtournament)
- [newTournament](../wiki/Manager.Manager#newtournament)

## Constructors

### constructor

• **new Manager**()

#### Defined in

[Manager.ts:10](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Manager.ts#L10)

## Properties

### tournaments

• **tournaments**: ([`Elimination`](../wiki/Tournament.Elimination) \| [`Swiss`](../wiki/Tournament.Swiss) \| [`RoundRobin`](../wiki/Tournament.RoundRobin))[]

Array of tournaments being managed.

#### Defined in

[Manager.ts:8](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Manager.ts#L8)

## Methods

### deleteTournament

▸ **deleteTournament**(`id`): [`Elimination`](../wiki/Tournament.Elimination) \| [`Swiss`](../wiki/Tournament.Swiss) \| [`RoundRobin`](../wiki/Tournament.RoundRobin)

Remove a tournament from the manager.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | ID of the tournament to be removed. |

#### Returns

[`Elimination`](../wiki/Tournament.Elimination) \| [`Swiss`](../wiki/Tournament.Swiss) \| [`RoundRobin`](../wiki/Tournament.RoundRobin)

The deleted tournament.

#### Defined in

[Manager.ts:112](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Manager.ts#L112)

___

### loadTournament

▸ **loadTournament**(`tournament`): [`Elimination`](../wiki/Tournament.Elimination) \| [`Swiss`](../wiki/Tournament.Swiss) \| [`RoundRobin`](../wiki/Tournament.RoundRobin)

Reload a saved tournament.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tournament` | [`Structure`](../wiki/Tournament.Structure) | The tournament (object) to be reloaded. |

#### Returns

[`Elimination`](../wiki/Tournament.Elimination) \| [`Swiss`](../wiki/Tournament.Swiss) \| [`RoundRobin`](../wiki/Tournament.RoundRobin)

The reloaded tournament.

#### Defined in

[Manager.ts:76](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Manager.ts#L76)

___

### newTournament

▸ **newTournament**(`opt?`): [`Elimination`](../wiki/Tournament.Elimination) \| [`Swiss`](../wiki/Tournament.Swiss) \| [`RoundRobin`](../wiki/Tournament.RoundRobin)

Create a new tournament.

#### Parameters

| Name | Type |
| :------ | :------ |
| `opt?` | `object` |

#### Returns

[`Elimination`](../wiki/Tournament.Elimination) \| [`Swiss`](../wiki/Tournament.Swiss) \| [`RoundRobin`](../wiki/Tournament.RoundRobin)

New tournament.

#### Defined in

[Manager.ts:19](https://github.com/slashinfty/tournament-organizer/blob/629a099/src/Manager.ts#L19)
