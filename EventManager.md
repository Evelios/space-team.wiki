The event manager facilitates storing and triggering events created by different subjects. Classes are able to be publishers and share events with other classes called listeners. The listeners will subscribe to events published by that class that is being observed. The listener will be able to store their own callback so they can run their custom logic based off different event triggers. This is all handled by the event manager.

This event manager follows the [Observer Design Pattern](https://refactoring.guru/design-patterns/observer).

```py
class EventManager:
    def subscribe(self, event_type: Hashable, listener: Any, ) -> None:
    def unsubscribe(self, event_type, listener) -> None:
    def notify(self, event: Hashable, data: Any) -> None:
```

* `EventManager`
  * `self.listeners: Dict[(Event, Any), List[Callable]]`