Our college screen pixel density is: ~92 dpi

iPhone screen is ~2.3 inches across which is ~210 pixel at 92 dpi
iPhone screen is ~4.1 inches high which is ~380 pixels at 92 dpi

To run Kivy and create an iphone screen size:
~~~
set KIVY_DPI=92
set KIVY_METRICS_DENSITY=2
python main.py --size 210x380
~~~

~~~
python main.py --size 750x1334
~~~