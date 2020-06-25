[English version](./TimerManager)

---

# Класс `TimerManager`

Этот класс управляет выдачей доступных таймеров и каналов для пинов, поддерживающих **ШИМ**.

## Использование

Класс `TimerManager` обернут декоратором `@singleton`, поэтому обращение к нему необходимо проводить с помощью конструктора:

```python
TimerManager()
```

## Конструктор

```python
class plumpx32.common.TimerManager()
```

## Методы

### `TimerManager().set_percent(channel, percent)`

Устанавливает скважность на указанном канале в процентах.

#### Параметры

- `channel` : Объект [`TimerChannel`](http://docs.micropython.org/en/latest/library/pyb.Timer.html#class-timerchannel-setup-a-channel-for-a-timer), на котором необходимо установить скважность;
- `percent` : Процент скважности.

### `TimerManager().get_timer_for_pin(pin)`

Аксессор для получения таймера для выбранного пина.

#### Параметры

- `pin` : Объект [`Pin`](http://docs.micropython.org/en/latest/library/pyb.Pin.html#class-pin-control-i-o-pins), для которого необходимо получить объект [`Timer`](http://docs.micropython.org/en/latest/library/pyb.Timer.html#class-timer-control-internal-timers).

#### Возвращает

- Объект [`Timer`](http://docs.micropython.org/en/latest/library/pyb.Timer.html#class-timer-control-internal-timers) для указанного пина.

#### Исключения

- `ValueError`, если указанный пин не поддерживает **ШИМ**.

### `TimerManager().get_timer_channel_for_timer_on_pin(timer, pin)`

Аксессор для получения канала таймера для указанного таймера на указанном пине.

#### Параметры

- `timer` : Объект [`Timer`](http://docs.micropython.org/en/latest/library/pyb.Timer.html#class-timer-control-internal-timers), созданный на указанном пине.
- `pin` : Объект [`Pin`](http://docs.micropython.org/en/latest/library/pyb.Pin.html#class-pin-control-i-o-pins), для которого необходимо получить объект [`TimerChannel`](http://docs.micropython.org/en/latest/library/pyb.Timer.html#class-timerchannel-setup-a-channel-for-a-timer).

#### Возвращает

- Объект [`TimerChannel`](http://docs.micropython.org/en/latest/library/pyb.Timer.html#class-timerchannel-setup-a-channel-for-a-timer) для указанного таймера на указанном пине.

#### Исключения

- `ValueError`, если указанный пин не поддерживает **ШИМ**.

### `TimerManager().get_timer_channel_for_pin(pin)`

Аксессор для получения канала таймера для указанного пина.

#### Параметры

- `pin` : Объект [`Pin`](http://docs.micropython.org/en/latest/library/pyb.Pin.html#class-pin-control-i-o-pins), для которого необходимо получить объект [`TimerChannel`](http://docs.micropython.org/en/latest/library/pyb.Timer.html#class-timerchannel-setup-a-channel-for-a-timer).

#### Возвращает

- Объект [`TimerChannel`](http://docs.micropython.org/en/latest/library/pyb.Timer.html#class-timerchannel-setup-a-channel-for-a-timer) для указанного пина.

#### Исключения

- `ValueError`, если указанный пин не поддерживает **ШИМ**.
