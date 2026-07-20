Taintgrind can be made to generate SMT-Libv2 formulae to solve for alternative input values whenever tainted conditional branches and load/store addresses are encountered via the --smt2=yes option.

Using the sign32.c example, run with

        [valgrind-x.xx.x] ./inst/bin/valgrind --tool=taintgrind --smt2=yes ~/sign32

Save to a trace file with

        [valgrind-x.xx.x] ./inst/bin/valgrind --tool=taintgrind --smt2=yes --trace-file=/tmp/sign32.trace ~/sign32

Use z3 (https://github.com/Z3Prover/z3) to solve for alternative input values with

	> python3 ./tools/tnt_solve_branches.py --z3 z3 /tmp/sign32.trace

Which should give

    branch seq 27: sat
    model 1:
      hex: 00000000
      c-escaped: \\x00\\x00\\x00\\x00
      [0] 0x00 addr=0x1ffefffa00 symbol=src_byte_0_1ffefffa00
      [1] 0x00 addr=0x1ffefffa01 symbol=src_byte_1_1ffefffa01
      [2] 0x00 addr=0x1ffefffa02 symbol=src_byte_2_1ffefffa02
      [3] 0x00 addr=0x1ffefffa03 symbol=src_byte_3_1ffefffa03
    branch seq 38: sat
    model 1:
      hex: 00000080
      c-escaped: \\x00\\x00\\x00\\x80
      [0] 0x00 addr=0x1ffefffa00 symbol=src_byte_0_1ffefffa00
      [1] 0x00 addr=0x1ffefffa01 symbol=src_byte_1_1ffefffa01
      [2] 0x00 addr=0x1ffefffa02 symbol=src_byte_2_1ffefffa02
      [3] 0x80 addr=0x1ffefffa03 symbol=src_byte_3_1ffefffa03
    summary: sat=2 unsat=0 unknown=0 total=2

The two alternative values for myint are 0x00000000 and 0x80000000 (or -2147483648 as a signed 32-bit int).
