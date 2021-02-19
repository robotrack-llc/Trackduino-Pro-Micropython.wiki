[English version](./ReferencableVariable)

---

# Класс `ReferencableVariable`

Этот класс позволяет оперировать переменными так, будто вы передаете их по указателю.

## Использование

```python
>>> a = ReferencableVariable(4)
>>> a.get()
4
>>> b = a
>>> b.set(128)
>>> a.get()
128
>>> c = b
>>> c.set(64)
>>> a.get()
64
```

## Конструктор

`class trackduino.common.ReferencableVariable(value)`

### Параметры

- `value` : Начальное значение переменной.

## Методы

### `ReferencableVariable.get()`

Аксессор для получения хранимого значения.

### `ReferencableVariable.set(value)`

Аксессор для установления хранимого значения в значение `value`.

### Параметры

- `value` : Новое значение переменной.

## Свойства

### `ReferencableVariable.value`

Свойство `value` используется для получения и установления хранимого значения.

#### Использование

```python
>>> refvar.value = 4
>>> refvar.value
4
>>> refvar.value = 8
>>> refvar.value
8
```
