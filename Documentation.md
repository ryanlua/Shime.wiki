# Shime

Shimmer is a class required from the Shime module that allows you to easily create a shimmer effect on any GuiObject. It behaves similarly to CoreGui's Shimmer module.

## Summary

### Constructors

| new(parent: [`GuiObject`](https://create.roblox.com/docs/reference/engine/classes/GuiObject)) |
| :--- |
| Returns a [`table`](https://create.roblox.com/docs/reference/engine/libraries/table) containing `Shimmer`'s metatable. Shimmers using default parameters. |

| new(parent: [`GuiObject`](https://create.roblox.com/docs/reference/engine/classes/GuiObject), time: [`number`](https://create.roblox.com/docs/scripting/luau/numbers)?, style: [`EasingStyle`](https://create.roblox.com/docs/reference/engine/enums/EasingStyle?), direction: [`EasingDirection`](https://create.roblox.com/docs/reference/engine/enums/EasingDirection)?, repeatCount: [`number`](https://create.roblox.com/docs/scripting/luau/numbers)?, reverses: [`boolean`](https://create.roblox.com/docs/scripting/luau/booleans)?, delay: [`number`](https://create.roblox.com/docs/scripting/luau/numbers)?) |
| :--- |
| Returns a [`table`](https://create.roblox.com/docs/reference/engine/libraries/table) containing `Shimmer`'s metatable. Shimmers using specified parameters. |

### Properties

| Property | Details |
| --- | --- |
| IsCompleted: [`boolean`](https://create.roblox.com/docs/scripting/luau/booleans) | This read-only property will return true when the `Shimmer` has completed. |
| IsPaused: [`boolean`](https://create.roblox.com/docs/scripting/luau/booleans) | This read-only property will return true when the `Shimmer` is not playing. |
| IsPlaying: [`boolean`](https://create.roblox.com/docs/scripting/luau/booleans) | This read-only property will return true when the `Shimmer` is playing. |

### Methods

| Stop(): `void` |
| :--- |
| The Stop function halts `Shimmer`. If [`Shimmer:Play()`](#play-void) is called again the `Shimmer` will resume interpolating towards their destination but take the full length of the time to do so. |

| Pause(): `void` |
| :--- |
| The Pause function halts `Shimmer`. If you call [`Shimmer:Play()`](#play-void) again, the shimmer resumes playback from the moment it was paused. |

| Play(): `void` |
| :--- |
The Play function starts `Shimmer`. Note that if a shimmer has already begun calling Play will have no effect unless the shimmer has finished or has been stopped (either by [`Shimmer:Stop()`](#stop-void) or [`Shimmer:Pause()`](#pause-void)). |

## Constructors

### new

Creates a new `Shimmer` from the provided parameters.

#### Parameters

| Parameter | Details |
| :--- | :--- |
| parent: [`GuiObject`](https://create.roblox.com/docs/reference/engine/classes/GuiObject) | |
| time: [`number`](https://create.roblox.com/docs/scripting/luau/numbers) | Default Value: "1" |
| style: [`EasingStyle`](https://create.roblox.com/docs/reference/engine/enums/EasingStyle) | Default Value: "EasingStyle.Linear" |
| direction: [`EasingDirection`](https://create.roblox.com/docs/reference/engine/enums/EasingDirection) | Default Value: "EasingDirection.In" |
| repeatCount: [`number`](https://create.roblox.com/docs/scripting/luau/numbers) | Default Value: "-1" |
| reverses: [`boolean`](https://create.roblox.com/docs/scripting/luau/booleans) | Default Value: "false" |
| delay: [`number`](https://create.roblox.com/docs/scripting/luau/numbers) | Default Value: "0" |

## Properties

### IsCompleted <sub>[boolean](https://create.roblox.com/docs/scripting/luau/booleans)</sub>

<kbd>HIDDEN</kbd> <kbd>READ ONLY</kbd> <kbd>NOT REPLICATED</kbd> <kbd>READ PARALLEL</kbd>

This read-only property will return true when the `Shimmer` has completed.

This property can only be true when [`Shimmer.IsPlaying`](#isplaying-boolean) is false.

As IsCompleted is read only it can not be used to stop the Shimmer, [`Shimmer.Stop()`](#stop-void) must be used instead.

#### Code Samples

This code sample contains demonstrates when the Shimmer.IsPlaying and Shimmer.IsPaused properties will be true or false.

A shimmer is created and played. Every 1 second the shimmer is paused then played again. The IsPlaying and IsPaused properties are then printed to the output.

```lua
-- Require the Shime module
local Shime = require(script.Parent.Shime)

-- Create a new Shimmer and play it
local shimmer = Shime.new(script.Parent)
shimmer:Play()

-- Loop shimmers play and pause every 1 second
while true do
	task.wait(1)
	if shimmer.IsPlaying then
		-- Pause the shimmer and print IsPaused
		shimmer:Pause()
		print("shimmer.IsPaused: " .. tostring(shimmer.IsPaused))
	elseif shimmer.IsPaused then
		-- Play the shimmer and print IsPlaying
		shimmer:Play()
		print("shimmer.IsPlaying: " .. tostring(shimmer.IsPlaying))
	end
end
```

### IsPaused <sub>[boolean](https://create.roblox.com/docs/scripting/luau/booleans)</sub>

<kbd>HIDDEN</kbd> <kbd>READ ONLY</kbd> <kbd>NOT REPLICATED</kbd> <kbd>READ PARALLEL</kbd>

This read-only property will return true when the `Shimmer` is not playing.

This property can only be true when [`Shimmer.IsPlaying`](#isplaying-boolean) is false.

As IsPaused is read only it can not be used to pause the Shimmer, [`Shimmer.Pause()`](#pause-void) must be used instead.

#### Code Samples

This code sample contains demonstrates when the Shimmer.IsPlaying and Shimmer.IsPaused properties will be true or false.

A shimmer is created and played. Every 1 second the shimmer is paused then played again. The IsPlaying and IsPaused properties are then printed to the output.

```lua
-- Require the Shime module
local Shime = require(script.Parent.Shime)

-- Create a new Shimmer and play it
local shimmer = Shime.new(script.Parent)
shimmer:Play()

-- Loop shimmers play and pause every 1 second
while true do
	task.wait(1)
	if shimmer.IsPlaying then
		-- Pause the shimmer and print IsPaused
		shimmer:Pause()
		print("shimmer.IsPaused: " .. tostring(shimmer.IsPaused))
	elseif shimmer.IsPaused then
		-- Play the shimmer and print IsPlaying
		shimmer:Play()
		print("shimmer.IsPlaying: " .. tostring(shimmer.IsPlaying))
	end
end
```

### IsPlaying <sub>[boolean](https://create.roblox.com/docs/scripting/luau/booleans)</sub>

<kbd>HIDDEN</kbd> <kbd>READ ONLY</kbd> <kbd>NOT REPLICATED</kbd> <kbd>READ PARALLEL</kbd>

This read-only property will return true when the `Shimmer` is playing.

This property can only be true when [`Shimmer.IsPaused`](#ispaused-boolean) is false.

As IsPlaying is read only it can not be used to play the Shimmer, [`Shimmer.Play()`](#play-void) must be used instead.

#### Code Samples

This code sample contains demonstrates when the Shimmer.IsPlaying and Shimmer.IsPaused properties will be true or false.

A shimmer is created and played. Every 1 second the shimmer is paused then played again. The IsPlaying and IsPaused properties are then printed to the output.

```lua
-- Require the Shime module
local Shime = require(script.Parent.Shime)

-- Create a new Shimmer and play it
local shimmer = Shime.new(script.Parent)
shimmer:Play()

-- Loop shimmers play and pause every 1 second
while true do
	task.wait(1)
	if shimmer.IsPlaying then
		-- Pause the shimmer and print IsPaused
		shimmer:Pause()
		print("shimmer.IsPaused: " .. tostring(shimmer.IsPaused))
	elseif shimmer.IsPaused then
		-- Play the shimmer and print IsPlaying
		shimmer:Play()
		print("shimmer.IsPlaying: " .. tostring(shimmer.IsPlaying))
	end
end
```

## Methods

### Stop <sub>void</sub>

Stops the `Shimmer`. Sets [`Shimmer.IsPlaying`](#isplaying-boolean) to false.

#### Returns

```lua
void
```

#### Code Samples

This sample gives a simple demonstration of what each of the Shimmer functions (Shimmer.Play, Shimmer.Stop and Shimmer.Pause).

```lua
-- Require the Shime module
local Shime = require(script.Parent.Shime)

-- Create a new Shimmer and play it
local shimmer = Shime.new(script.Parent)
shimmer:Play()

-- Pause the Shimmer when the mouse enters the GuiObject
script.Parent.MouseEnter:Connect(function()
	shimmer:Pause()
end)

-- Stop the Shimmer when the mouse leaves the GuiObject
script.Parent.MouseButton1Click:Connect(function()
	shimmer:Stop()
end)
```

### Pause <sub>void</sub>

Pauses the `Shimmer`. Sets [`Shimmer.IsPlaying`](#isplaying-boolean) to false.

#### Returns

```lua
void
```

#### Code Samples

This sample gives a simple demonstration of what each of the Shimmer functions (Shimmer.Play, Shimmer.Stop and Shimmer.Pause).

```lua
-- Require the Shime module
local Shime = require(script.Parent.Shime)

-- Create a new Shimmer and play it
local shimmer = Shime.new(script.Parent)
shimmer:Play()

-- Pause the Shimmer when the mouse enters the GuiObject
script.Parent.MouseEnter:Connect(function()
	shimmer:Pause()
end)

-- Stop the Shimmer when the mouse leaves the GuiObject
script.Parent.MouseButton1Click:Connect(function()
	shimmer:Stop()
end)
```

### Play <sub>void</sub>

Plays the `Shimmer`. Sets [`Shimmer.IsPlaying`](#isplaying-boolean) to true.

#### Returns

```lua
void
```

#### Code Samples

This sample gives a simple demonstration of what each of the Shimmer functions (Shimmer.Play, Shimmer.Stop and Shimmer.Pause).

```lua
-- Require the Shime module
local Shime = require(script.Parent.Shime)

-- Create a new Shimmer and play it
local shimmer = Shime.new(script.Parent)
shimmer:Play()

-- Pause the Shimmer when the mouse enters the GuiObject
script.Parent.MouseEnter:Connect(function()
	shimmer:Pause()
end)

-- Stop the Shimmer when the mouse leaves the GuiObject
script.Parent.MouseButton1Click:Connect(function()
	shimmer:Stop()
end)
```
