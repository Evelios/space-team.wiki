The Pin Manager is a publisher who handles subscribing and unsubscribing to pin events.

| Pins  | GPIO  | Pin Type |
|-------|-------|----------|
| DIO 1 | 1-16  | Digital  |
| DIO 2 | 17-32 | Digital  |
| DIO 3 | 33-46 | Digital  |
| DIO 3 | 47-48 | Analog   |
| DIO 4 | 49-64 | Digital  |
| AIO   | 1-16  | Analog   |


## `PinManager`

* `def set_pin_mode(self, gpio: int, mode: int) -> None:`
* `def digital_read(self, gpio: int) -> int:`
* `def analog_read(self, gpio: int) -> int:`
