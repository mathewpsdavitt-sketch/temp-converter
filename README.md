# temp-converter

Tiny, dependency-free Python helpers for converting temperatures between
Celsius, Fahrenheit, and Kelvin.

## Usage

```python
from convert import celsius_to_fahrenheit, fahrenheit_to_celsius

celsius_to_fahrenheit(100)   # 212.0
fahrenheit_to_celsius(32)    # 0.0
```

## Functions

- `celsius_to_fahrenheit(celsius)`
- `fahrenheit_to_celsius(fahrenheit)`
- `celsius_to_kelvin(celsius)`
- `kelvin_to_celsius(kelvin)`

## Running tests

```bash
python -m unittest discover
```
