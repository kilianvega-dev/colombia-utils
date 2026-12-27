# colombia-utils

[English](README.md) · **Español**

Utilidades pequeñas en Python, sin dependencias, para lo que toda aplicación colombiana termina necesitando: **festivos, días hábiles y dígito de verificación del NIT**.

Para quien desarrolla software de facturación, agendamiento, nómina o comercio electrónico en Colombia y está cansado de escribir a mano los festivos del próximo año o copiar la fórmula del dígito de verificación de un foro.

## Qué hace

- **Festivos de cualquier año desde 1984**, calculados según la ley y no copiados de una lista: fechas fijas, los que se corren al lunes por la Ley 51 de 1983 (Ley Emiliani) y los que dependen de la Semana Santa.
- **Días hábiles**: `is_business_day()` y `business_days(inicio, fin)` (lunes a viernes, sin festivos).
- **Dígito de verificación del NIT** con los pesos oficiales de la DIAN.
- Solo usa la biblioteca estándar, Python 3.10+, con pruebas.

## Instalación

Se instala desde [PyPI](https://pypi.org/project/colombia-utils/):

```bash
pip install colombia-utils
```

## Uso

```pycon
>>> from datetime import date
>>> from colombia_utils import holidays, is_holiday, business_days, nit_check_digit
>>> for day, name in holidays(2027)[:3]:
...     print(day, name)
2027-01-01 Año Nuevo
2027-01-11 Reyes Magos
2027-03-22 San José
>>> is_holiday(date(2027, 1, 11))  # Reyes Magos pasa al lunes
True
>>> business_days(date(2027, 3, 1), date(2027, 3, 31))  # Cuenta ambos extremos
20
>>> nit_check_digit("800.197.268")
4

```

Las funciones tienen nombres en inglés y los festivos vienen con su nombre en español. La tabla completa de funciones está en el [README en inglés](README.md#usage).

## Recetas

### ¿Cuál es el siguiente día hábil?

Empieza por el día siguiente a la fecha de referencia. El viernes 8 de enero de 2027 precede a un fin de semana y al lunes festivo de Reyes Magos, así que el siguiente día hábil es el martes 12.

```pycon
>>> from datetime import date, timedelta
>>> from colombia_utils import is_business_day
>>> dia = date(2027, 1, 8) + timedelta(days=1)
>>> while not is_business_day(dia):
...     dia += timedelta(days=1)
>>> print(dia)
2027-01-12

```

### ¿Qué festivos hay en un mes?

Filtra la lista que devuelve `holidays` por el número del mes. Conserva los pares de fecha y nombre: puede haber dos festivos en la misma fecha.

```pycon
>>> from colombia_utils import holidays
>>> for dia, nombre in holidays(2027):
...     if dia.month == 3:
...         print(dia, nombre)
2027-03-22 San José
2027-03-25 Jueves Santo
2027-03-26 Viernes Santo

```

## Licencia

MIT
