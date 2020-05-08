Welcome to the GHDL wiki!

Although the core of GHDL is written in *Ada* (which isn't very popular), other languages are used in the project:
- **C++** is used for interfacing with LLVM and GCC backends, and also for the Yosys plugin (see [ghdl-yosys-plugin](https://github.com/ghdl/ghdl-yosys-plugin)).
- **C** is used for some low-level routines.
- **Python** is used for some internal tools. There also a Python API that is used in the language server (see subdir [python](https://github.com/ghdl/ghdl/tree/master/python)).
- **TypeScript** is used in the VSCode extension of the language server (see [ghdl-language-server](https://github.com/ghdl/ghdl-language-server)).
- **Shell** scripts are used to build vendor libraries, to build packages/artifacts, and for CI.
- **reStructuredText**, **Markdown**, **HTML**/**CSS**/**JavaScript** and **LaTeX** are used for documentation.
- **VHDL** is used to write examples and [Minimal (non-)Working Examples (MWE)](https://en.wikipedia.org/wiki/Minimal_working_example).
- **Verilog** can be used to instantiate primitives and for mixed-language synthesis through [ghdl-yosys-plugin](https://github.com/ghdl/ghdl-yosys-plugin).

What could be done?
===================

If you'd like to contribute, please see [Contributing](https://ghdl.readthedocs.io/en/latest/contribute.html). Then, you can try to pick any [issue](https://github.com/ghdl/ghdl/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc). Note that you can filter them by [labels](https://github.com/ghdl/ghdl/labels). Precisely, there is [Good First Issue](https://github.com/ghdl/ghdl/labels/Good%20First%20Issue) to mark the ones that are expected to be easy. Some of the [repos](https://github.com/ghdl?type=source) have pinned issues too.

See also [[Ideas: GSOC]] and [[Ideas: Documentation]].

The manual contains a brief description of the [internals of GHDL](https://ghdl.readthedocs.io/en/latest/internals/Overview.html).

Do not hesitate to ask questions either by creating an issue to by chatting on Gitter.

Roadmap
-------

The following is a vague list of ideas that core developers would like to work on in the future:

- Language support
  - Full support of VHDL-2008
  - Support of VHDL-2019
- Performance (improving simulation speed)
- Style checks for VHDL
- Graphical tools
  - Waveform viewers with debugging, such as [GTKWave](https://github.com/gtkwave/gtkwave) or [PulseView](https://github.com/umarcor/pulseview/tree/ghdl/ghdl)
