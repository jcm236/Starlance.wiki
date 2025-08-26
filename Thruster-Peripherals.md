```lua
getThrusterType() -> String
```

Current thruster types:
- `air_thruster`
- `creative_thruster` (no peripheral yet)
- `powerful_thruster`
- `thruster`


***


```lua
getMode() -> TODO
```
TODO

***

```lua
setMode([String, Number]) -> void
```
Can take a String (name of mode), or a Number (ordinal of mode).

Throws an error if thruster mode toggling is disabled in the server config.

Throws an error if thruster mode name/ordinal is invalid.

***

```lua
getPeripheralMode() -> boolean
```

TODO

***

```lua
setPeripheralMode(boolean) -> void
```

TODO

***

```lua
getPower() -> double
```

TODO

***

```lua
setPower(double) -> void
```

TODO

***

```lua
getThrusters() -> double
```

The number of thrusters handled by this brain peripheral

***

```lua
getTotalMaxThrottle() -> double
```

The total throttle all thrusters handled by this brain peripheral could apply

***

```lua
getTotalThrottle() -> double
```

The total throttle all thrusters handled by this brain peripheral _are_ applying

***

```lua
getEachMaxThrottle() -> double
```

TODO

***

```lua
getEachThrottle() -> double
```

TODO