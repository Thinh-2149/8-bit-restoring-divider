# 8-Bit Unsigned Restoring Divider in SystemVerilog

[Open the interactive lab](https://thinh-2149.github.io/systemverilog-restoring-divider/)

start latches unsigned operands when idle. Eight more edges produce quotient and remainder. done pulses for one edge. A zero divisor completes immediately with the error flag set and numeric outputs cleared.

## Reproduce

Run from this project directory. Fixtures contain 712 input and expected-output cases.

```sh
iverilog -g2012 -s test -o simulation rtl.sv test.sv
vvp simulation
yosys -p 'read_verilog -sv rtl.sv; synth -top circuit; check -assert; stat'
```

The testbench produces trace.vcd and trace.tsv. Run the simulator first, then run `node build.cjs` and open `dist/index.html` to view the lab with its recorded RTL samples. Opening `lab.html` directly enables the browser model for local use.
