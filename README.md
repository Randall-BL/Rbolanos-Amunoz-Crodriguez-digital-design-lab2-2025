# Laboratorio 2: ALU parametrizable

Laboratorio del curso Taller de Diseño Digital, Instituto Tecnológico de Costa Rica. Es una ALU de N bits (4 por defecto) en SystemVerilog para una FPGA Cyclone V.

- **Pregunta 1:**
  - **Operaciones:** suma, resta, multiplicación por productos parciales, división, módulo, AND, OR y XOR.
  - **Banderas:** N, Z, C y V.
  - **Entrada y salida:** la operación se elige con los botones de la tarjeta y el resultado se muestra en display de 7 segmentos.
  - **Pruebas:** testbench en `ALU_tb.sv`.
- **Pregunta 2:** la misma ALU entre registros de entrada y de salida, con restricciones de tiempo (`SDC1.sdc`), para medir la frecuencia máxima de operación. Agrega desplazamientos a la izquierda y a la derecha.

Cada carpeta tiene su proyecto `ALU.qpf` para abrirlo en Quartus Prime.

## Equipo

Randall-BL y ChrisRC7. Randall hizo el sumador completo, el multiplicador, la resta, el selector de operaciones, el módulo principal y el testbench de la ALU.
