
## Installation

Shime is simple and straightforward, you will need the require Shime's module script as a variable and then you can use constructors such as [`Shime.new()`](Documentation#new) to create a new Shimmer object. Below are two methods to install Shime.

### Require from Roblox (Recommended)

1. Require the Shime module in your script like below when you want to use Shime.

```lua
local Shime = require(1234567890)
```

### Download from GitHub & Install in Studio

> **Warning** This installation method will not allow for automatic updates including security updates. It is recommended to use the [Require from Roblox](#require-from-roblox-recommended) method. Only use this method if you are planning to use a modified version of Shime.

1. Download the Shime module from [Releases](https://github.com/RyanLua/Shime/releases).

2. Place the Shime module in [`ReplicatedStorage`](https://create.roblox.com/docs/reference/engine/classes/ReplicatedStorage).

3. Require the Shime module in your script like below when you want to use Shime.

```lua
local Shime = require(game.ReplicatedStorage.Shime)
```

## Usage

The below code samples will show you how to use Shime and it's constructors, methods, and functions. To learn more about Shime, you can read the [Documentation](Documentation).

The examples below expect the `script.Parent` to be a [`GuiObject`](https://create.roblox.com/docs/reference/engine/classes/GuiObject) and that you have the Shime module in [ReplicatedStorage](https://create.roblox.com/docs/reference/engine/classes/ReplicatedStorage), to learn about how to add the module to [ReplicatedStorage](https://create.roblox.com/docs/reference/engine/classes/ReplicatedStorage) go to [**Installation > Download from GitHub & Install in Studio**](#download-from-github--install-in-studio). If you are using Shime from Roblox, you will need to change the `require` line to `local Shime = require(1234567890)` where `1234567890` is the ID of the Shime module.

### Creating a Shimmer

To create a Shimmer, you need to create a new `Shimmer` object. You can do this by calling the Shime module like a function. The below script will create a new Shimmer object and store it in a variable called `shimmer` and add it to the `script.Parent` then play it using [`Shimmer:Play()`](Documentation#play).

```lua
-- Require the Shime module
local Shime = require(game.ReplicatedStorage.Shime)

-- Create a new Shimmer and play it
local shimmer = Shime.new(script.Parent)
shimmer:Play()
```

### Creating a Shimmer with a Custom Animation

Shime allows you to create a Shimmer with a custom animation using the [`Shimmer.new()`](Documentation#new) methods and specifying the parameters which are based closely off the [TweenBase](https://create.roblox.com/docs/reference/engine/classes/TweenBase) class. The below script will create a new Shimmer object and store it in a variable called `shimmer` and add it to the `script.Parent` then play it using [`Shimmer:Play()`](Documentation#play). The Shimmer will use a custom animation that will be played when the Shimmer is played.

```lua
-- Require the Shime module
local Shime = require(game.ReplicatedStorage.Shime)

local time = 1 -- Time for shimmer animation
local style = Enum.EasingStyle.Linear -- Easing style for shimmer animation
local direction = Enum.EasingDirection.InOut -- Easing direction for easing style
local repeatCount = -1 -- Repeat amount for shimmer (negative number means infinite)
local reverse = false -- Reverse direction of shimmer when it reaches the end
local delayTime = 0 -- Delay between each shimmer

-- Create a new Shimmer and play it
local shimmer = Shime.new(script.Parent, time, style, direction, repeatCount, reverse, delayTime)
shimmer:Play()
```

### Pausing & Stopping a Shimmer

To pause a Shimmer, you need to call the [`Shimmer.Pause()`](Documentation#pause) function which can be paused again to toggle the playback state. The below script will create a new Shimmer object and store it in a variable called `shimmer` and add it to the `script.Parent` then play it. When the mouse enters the GuiObject the Shimmer will be paused using `Shimmer.Pause` and when the mouse leaves the GuiObject the Shimmer will be stopped.

```lua
-- Require the Shime module
local Shime = require(game.ReplicatedStorage.Shime)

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

### Reading Shimmer Properties

Shimmer has a few properties that you can use to get information about the Shimmer mostly related to the Shimmer's state. The below script will create a new Shimmer object and store it in a variable called `shimmer` and add it to the `script.Parent` then play it. Every 1 second the `shimmer` is paused then played again. The IsPlaying and IsPaused properties are then printed to the output.

```lua
-- Require the Shime module
local Shime = require(game.ReplicatedStorage.Shime)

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
