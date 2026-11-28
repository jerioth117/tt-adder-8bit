## How it works

Sumador de 8 bits tipo ripple carry. Suma el número A (ui_in[7:0]) con el número B (uio_in[7:0]) y entrega el resultado en uo_out[7:0]. Está hecho con 8 sumadores completos en cadena, donde el acarreo de cada uno pasa al siguiente. Es lógica combinacional: no usa reloj ni reset. El acarreo final no sale por ningún pin.

Proyecto original: Ripple Carry Adder 8 bit de Jason Kaufmann (Tiny Tapeout 07), replicado para el IEEE Open Silicon Bootcamp 2026.

## How to test

Pon un número de 8 bits en ui_in (A) y otro en uio_in (B). En uo_out debe aparecer A + B. Por ejemplo, A = 20 y B = 30 dan 50. Si la suma pasa de 255, solo salen los 8 bits bajos.

## External hardware

Ninguno.
