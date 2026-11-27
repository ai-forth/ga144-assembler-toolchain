# First task: assemble a GA144 program

Your first task is to assemble the included Fibonacci example and inspect the
result.  This works without a GA144 board and confirms that the Python
toolchain can parse source, link the serial-support library, and produce code
for multiple nodes.

From the repository root, run:

```sh
./ga examples/fibonacci.ga --size --print-simple
```

You should see code allocated to nodes `608` and `708`.  Node 608 calculates
the Fibonacci sequence; node 708 uses `708serial.ga` to send the values to the
host computer.

Then run the assembler test suite:

```sh
python3 tests/test.py
```

Expected result: `All 29 tests passed.`

## Optional hardware step

With a GA144 eval board connected, identify its serial device and load the
same program:

```sh
./ga examples/fibonacci.ga --port /dev/ttyUSB0
```

Replace `/dev/ttyUSB0` with the board's actual device.  The program sends the
first 15 Fibonacci numbers over serial.  Do not run this command against an
unknown serial device.

## Next task

Read `examples/708serial.ga`, change the value-generation code in node 608,
and use `--size` and `--print-simple` to compare the resulting node RAM image.
