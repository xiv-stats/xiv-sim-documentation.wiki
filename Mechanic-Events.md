Mechanic events are various things that a mechanic can do. This can range from damaging players inside an AOE, to spawning more mechanics, to making bosses move to a certain location, etc.

### Table of Contents  
1. [Spawning Objects](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#spawning-objects)
   - [SpawnMechanicEvent](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#spawnmechanicevent)
   - [SpawnTargetedEvents](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#spawntargetedevents)
   - [SpawnTethersBetweenPlayers](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#spawntethersbetweenplayers)
   - [SpawnTethersToPlayers](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#spawntetherstoplayers)
   - [SpawnVisualObject](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#spawnvisualobject)
   - [SpawnEnemy](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#spawnenemy)
2. [General Events](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#general-events)
   - [WaitEvent](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#waitevent)
   - [ExecuteMultipleEvents](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#executemultipleevents)
   - [ExecuteMultipleEventsParallel](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#executemultipleeventsparallel)
   - [EndMechanic](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#endmechanic)
   - [ClearMechanicsWithTag](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#clearmechanicswithtag)
   - [PausePersistentEvent](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#pausepersistentevent)
3. [Conditional Events](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#conditional-events)
   - [CheckNumberOfPlayers](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#checknumberofplayers)
   - [CheckMechanicDepth](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#checkmechanicdepth)
   - [CheckMechanicTimer](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#checkmechanictimer)
   - [ResetMechanicTimer](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#resetmechanictimer)
4. [Random Events](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#random-events)
   - [ExecuteRandomEventSequence](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#executerandomeventsequence)
   - [ReshuffleMechanicPoolIds](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#reshufflemechanicpoolids)
   - [ReshufflePlayerIds](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#reshuffleplayerids)
   - [ExecuteRandomEvents](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#executerandomevents)
5. [Apply Damage/Debuffs/etc](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#apply-damagedebuffsetc)
   - [ApplyEffectToPlayers](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#applyeffecttoplayers)
   - [ApplyEffectToTargetOnly](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#applyeffecttotargetonly)
   - [ModifyMechanicEvent](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#modifymechanicevent)
6. [Enemy Controls](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#enemy-controls)
   - [WaitForAggro](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#waitforaggro)
   - [SetEnemyMovement](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#setenemymovement)
   - [SetEnemyBaseSpeed](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#setenemybasespeed)
   - [StartCastBar](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Mechanic-Events#startcastbar)

# Spawning Objects

### SpawnMechanicEvent

This event will spawn a mechanic at some position and rotation.

| Property Name | Default Value | Description |
| --- | --- | --- |
| `referenceMechanicName` | N/A | The mechanic to spawn, from the [`referenceMechanicProperties`](https://github.com/xiv-stats/xiv-sim-documentation/wiki#reference-mechanic-properties). |
| `position` | `(0,0)` | The position to spawn the mechanic at. |
| `rotation` | `0` | The rotation to spawn the mechanic at (degrees clockwise from north) |
| `isPositionRelative` | `false` | If the event is executed by another (parent) mechanic, then this determines whether to use the position relative to the parent or not. |
| `isRotationRelative` | `false` | This determines whether to use the rotation relative to the parent or not. |
| `resetMechanicDepth` | `false` | Mechanics by default are spawned with a depth counter that is 1 greater than the parent mechanic's depth. If this is true, it will set the depth counter of the newly spawned mechanic to 0. |

---

### SpawnTargetedEvents

This event takes a [*targeting scheme*](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Targeting-Schemes) and will spawn a copy of the mechanic for each player returned by the targeting scheme.

| Property Name | Default Value | Description |
| --- | --- | --- |
| `referenceMechanicName` | N/A | Same as [SpawnMechanicEvent](#spawnmechanicevent). |
| `position` | `(0,0)` | Same as [SpawnMechanicEvent](#spawnmechanicevent). |
| `rotation` | `0` | Same as [SpawnMechanicEvent](#spawnmechanicevent). |
| `isPositionRelative` | `false` | Same as [SpawnMechanicEvent](#spawnmechanicevent). |
| `isRotationRelative` | `false` | Same as [SpawnMechanicEvent](#spawnmechanicevent). |
| `resetMechanicDepth` | `false` | Same as [SpawnMechanicEvent](#spawnmechanicevent). |
| `targetingScheme` | N/A | A [targeting scheme](TargetingScheme.md) that specifies which players to target. |
| `spawnOnTarget` | `false` | If true, this will use the target player as the "parent" for the spawn position/rotation, rather than the parent mechanic. |

> **NOTE:** This event will set the target of the spawned mechanics to the players obtained from the targeting scheme. However, those mechanics will also need to have `isTargeted` and `followSpeed` set if you want the spawned mechanic to move/aim at the player.

> **NOTE 2:** The `spawnOnTarget` property is useful to have false in various situations. For example, if you want a set of protean waves to aim at players, all of those protean waves should originate from the same position, rather than on each player individually.

---

### SpawnTethersBetweenPlayers

---

### SpawnTethersToPlayers

---

### SpawnVisualObject

---

### SpawnEnemy


---

# General Events

### WaitEvent
Waits for a certain amount of time. This is primarily used inside a [`ExecuteMultipleEvents`](#executemultipleevents) event in order to have it pause for a certain amount of time before executing more events.

| Property Name | Default Value | Description |
| --- | --- | --- |
| `timeToWait` | `0` | The amount of time to wait (seconds). |

> **NOTE:** When spawning an child mechanic that performs a wait event, that wait event will only affect the child. It will not cause the parent mechanic that spawned the mechanic to pause.

---

### ExecuteMultipleEvents

Executes multiple events in sequence. Will wait for the current event to finish executing before proceeding to the next event. This event can be nested with itself and [`ExecuteMultipleEventsParallel`](#executemultipleeventsparallel).

| Property Name | Default Value | Description |
| --- | --- | --- |
| `events` | N/A | A list of mechanic events to execute. |

> **NOTE:** Most mechanic events will return immediately. If the mechanic list does not contain one of the following event types, then there is no significant difference between this and the parallel version:
> - [`WaitEvent`](#waitevent)
> - [`ExecuteMultipleEvents`](#executemultipleevents) (itself)
> - [`ExecuteRandomEventSequence`](#executerandomeventsequence), 
> - [`WaitForAggro`](#waitforaggro).

---

### ExecuteMultipleEventsParallel

Executes multiple events in parallel. Will **NOT** wait for the current event to finish executing before proceeding to the next event. This event can be nested with itself and [`ExecuteMultipleEvents`](#executemultipleevents). A use case for this would be when you have two timelines defined, and you want to execute both timelines at the same time.

| Property Name | Default Value | Description |
| --- | --- | --- |
| `events` | N/A | A list of mechanic events to execute. |

---

### EndMechanic

Causes the mechanic to destroy itself immediately. This is usually used in persistent events to end them early (twister puddle exploding, etc).

(This event does not have any properties.)

---

### ClearMechanicsWithTag

Causes all currently running mechanics that have the specified tag to destroy themselves immediately. This is useful for cleaning up persistent mechanics at phase transitions (removing e9s tiles/brambles, etc).

| Property Name | Default Value | Description |
| --- | --- | --- |
| `mechanicTag` | `null` | The same `mechanicTag` that is specified in the [mechanic properties](https://github.com/xiv-stats/xiv-sim-documentation/wiki#mechanic-properties). Not specifying this will cause untagged mechanics to destroy themselves. |

---

### PausePersistentEvent

Pauses a persistent event for some time. In some cases, you might have a conditional event that is constantly checked, and it will spawn a mechanic if the condition is failed. For example, tiles in e9s will spawn a death square if 2 people enter it. For this case, the pause event can be used to prevent additional death squares from spawning until the initial death square expires.

| Property Name | Default Value | Description |
| --- | --- | --- |
| `duration` | `0` | The amount of time to pause for (seconds). |

---


# Conditional Events


### CheckNumberOfPlayers

Checks to see if the number of players matches a certain expression, and executes an event based on the outcome.

| Property Name | Default Value | Description |
| --- | --- | --- |
| `expressionFormat` | N/A | The expression to compare for. This is used as a format string, where the `"{0}"` in the string is replaced with the number of players who are standing in the AOE. (See notes for more details) |
| `ignoreInvincible` | `false` | If true, the condition will exclude recently revived players that have the "Invincibility" status (e9s tiles). |
| `successEvent` | `null` | An event to execute if the condition is satisfied. (If unspecified does nothing.) |
| `failEvent` | `null` | An event to execute if the condition is failed. (If unspecified does nothing.) |

> **NOTE:** As an example, an `expressionFormat` with the value `"{0} = 1"` will check if there is exactly 1 player in the AOE. The following operators are supported:
> - Comparisons: `=`, `>=`, `<=`, `>`, `<`, `<>`
> - Arithmetic: `+`, `-`, `*`, `/`, `%`
> - Boolean: `AND`, `OR`, `NOT`
> - Grouping: `(`, `)`

> **NOTE 2:** The expression must return a boolean value.
---

### CheckMechanicDepth

Checks to see if the [mechanic depth](#mechanicdepth) value matches a certain expression, and executes an event based on the outcome. This is useful for a mechanic like exaflares, where you can have each puddle mechanic spawn itself in an offset position, but you only want to spawn a total of *x* puddles.

| Property Name | Default Value | Description |
| --- | --- | --- |
| `expressionFormat` | N/A | Same as [CheckNumberOfPlayers](#checknumberofplayers), except `"{0}"` is replaced with the mechanic depth value. |
| `successEvent` | `null` | Same as [CheckNumberOfPlayers](#checknumberofplayers). |
| `failEvent` | `null` | Same as [CheckNumberOfPlayers](#checknumberofplayers). |

---

### CheckMechanicTimer

Checks to see if the mechanic timer matches a certain expression, and executes an event based on the outcome. The mechanic timer stores the amount of time since the mechanic has spawned, or the time since the most recent [`ResetMechanicTimer`](#resetmechanictimer-) done by the mechanic. One use case would be e9s tiles, where you reset the mechanic timer based on a [`CheckNumberOfPlayers`](#checknumberofplayers) event, and spawn a death square if the mechanic timer exceeds a certain value.

| Property Name | Default Value | Description |
| --- | --- | --- |
| `expressionFormat` | N/A | Same as [CheckNumberOfPlayers](#checknumberofplayers), except `"{0}"` is replaced with the mechanic timer value. |
| `successEvent` | `null` | Same as [CheckNumberOfPlayers](#checknumberofplayers). |
| `failEvent` | `null` | Same as [CheckNumberOfPlayers](#checknumberofplayers). |

---

### ResetMechanicTimer

Resets the mechanic timer to 0. Used in conjunction with [`CheckMechanicTimer`](#checkmechanictimer).

(This event does not have any properties.)

---

# Random Events

There are many situations where you might need to target 4 random players with mechanic A, and the *other* 4 players with mechanic B. Or you want to randomly do one of mechanic A/B first, and later on, do the other mechanic.

In order to fully support these situations, each player and mechanic event has an internal randomized id which is pregenerated (and refreshed at controlled times). This way, you can have full control over how randomness works, without having to deal with storing previously generated random numbers inside variables, etc.

---

### ExecuteRandomEventSequence

Executes a specific mechanic from the specified mechanic pool. The mechanic pool is sorted by the internal randomized id.

| Property Name | Default Value | Description |
| --- | --- | --- |
| `mechanicPoolName` | N/A | The mechanic pool used to choose a mechanic, from the [`referenceMechanicProperties`](https://github.com/xiv-stats/xiv-sim-documentation/wiki#reference-mechanic-properties). |
| `mechanicIndex` | `0` | An index into the pool, to pick which mechanic you want to execute. |

> **NOTE:** As an example, the above situation where you want to pick one of mechanic A/B at random first, and then the other one later can be done as follows:
>  1. Create a mechanic pool containing mechanics A/B.
>  2. Inside your timeline, create an `ExecuteRandomEventSequence` with this pool and index 0, which will result in one of the mechanics being executed at random.
>  3. Later on, create another `ExecuteRandomEventSequence` with the same pool and index 1, which will result in the other mechanic being executed.

---

### ReshuffleMechanicPoolIds

Refreshes the internal random ids for a specific mechanic pool.

| Property Name | Default Value | Description |
| --- | --- | --- |
| `mechanicPoolName` | N/A | Same as [ExecuteRandomEventSequence](#executerandomeventsequence). |

---

### ReshufflePlayerIds

Refreshes the internal random ids for all players [(more info)](https://github.com/xiv-stats/xiv-sim-documentation/wiki/Targeting-Schemes#pseudo-random-targeting).

(This event does not have any properties.)

---

### ExecuteRandomEvents

A convenience event for executing a random subset of events in a specific mechanic pool. This is useful for situations like heavensfall towers, where you have 16 possible tower locations and only want to spawn 8 of them.

| Property Name | Default Value | Description |
| --- | --- | --- |
| `mechanicPoolName` | N/A | Same as [ExecuteRandomEventSequence](#executerandomeventsequence). |
| `numberToSpawn` | `1` | How many mechanics in the pool to spawn. |

> **NOTE:** *This will ignore the internal random id and be completely random every time.*
---


# Apply Damage/Debuffs/etc


### ApplyEffectToPlayers

---
### ApplyEffectToTargetOnly

---
# Enemy Controls