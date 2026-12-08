.. _hdl-data-types:

**********************************
Accessing HDL Data Types in cocotb
**********************************

Every object in your design that cocotb can see is available as an attribute of the :term:`DUT`,
for example ``dut.counter`` or ``dut.u_fifo.wr_ptr``.
What you can do with such an object depends on its HDL data type.
This page lists, for common VHDL and Verilog data types,
which kind of :term:`simulator object` cocotb gives you,
what Python type you get when reading its :attr:`~cocotb.handle.ValueObjectBase.value`,
and how to reach the parts of composite types like records and arrays.

The simulator object classes are described in detail in the :mod:`cocotb.handle` reference.

.. note::
    Simulators report data types to cocotb in different ways, and some cannot give cocotb access to every type.
    The tables below describe what cocotb does when the simulator reports a type in full.
    See :ref:`hdl-data-types-simulators` for the differences we know about.


Reading and writing values
==========================

Objects that hold a value are read and written through their :attr:`~cocotb.handle.ValueObjectBase.value` attribute:

.. code-block:: python

    current = dut.counter.value  # read
    dut.counter.value = 5  # write

Objects that are containers, like VHDL records, have no :attr:`!value`.
Instead, you access the objects inside them.

Constants, VHDL generics, and Verilog parameters are read-only:
their :attr:`~cocotb.handle.ValueObjectBase.is_const` is ``True``,
and assigning to their :attr:`!value` raises :exc:`TypeError`.


VHDL
====

.. list-table::
    :header-rows: 1
    :widths: 30 25 15 30

    * - VHDL type
      - cocotb object
      - ``.value`` type
      - Notes
    * - ``std_logic``, ``std_ulogic``, ``bit``
      - :class:`~cocotb.handle.LogicObject`
      - :class:`~cocotb.types.Logic`
      - Write a :class:`~cocotb.types.Logic`, ``0``/``1``, or a :class:`str` like ``"Z"``.
    * - ``std_logic_vector``, ``unsigned``, ``signed``, ``sfixed``, ``bit_vector``
        (see :class:`~cocotb.handle.LogicArrayObject` for the full list)
      - :class:`~cocotb.handle.LogicArrayObject`
      - :class:`~cocotb.types.LogicArray`
      - Write an :class:`int`, a :class:`str` with one character per bit, like ``"00000101"`` for an 8-bit vector, or a :class:`~cocotb.types.LogicArray`.
        ``dut.vec[i]`` is the single bit at HDL index ``i``.
    * - ``integer``, ``natural``, and other integer subtypes
      - :class:`~cocotb.handle.IntegerObject`
      - :class:`int`
      -
    * - ``boolean``
      - :class:`~cocotb.handle.IntegerObject`
      - :class:`int`
      - ``0`` is ``false``, ``1`` is ``true``.
    * - ``character``
      - :class:`~cocotb.handle.IntegerObject`
      - :class:`int`
      - The character code, for example ``65`` for ``'A'``.
    * - Enumeration types, for example ``type state_t is (IDLE, RUN, DONE)``
      - :class:`~cocotb.handle.EnumObject`
      - :class:`int`
      - The position of the literal in the type declaration, starting at ``0``:
        ``RUN`` is ``1``.
    * - ``real``
      - :class:`~cocotb.handle.RealObject`
      - :class:`float`
      -
    * - ``string``
      - :class:`~cocotb.handle.FixedStringObject`
      - :class:`bytes`
      - Write :class:`bytes`, for example ``"hello".encode("ascii")``.
        A value longer than the string raises :exc:`ValueError`.
    * - Records
      - :class:`~cocotb.handle.HierarchyObject`
      - No :attr:`!value`
      - Access the fields as attributes: ``dut.my_rec.my_field.value``.
        Each field is a simulator object of the field's own type.
    * - Other array types,
        for example ``array (0 to 3) of std_logic_vector(7 downto 0)``
      - :class:`~cocotb.handle.ArrayObject`
      - :class:`~cocotb.types.Array`
      - ``dut.arr[i]`` is the element at HDL index ``i``.
        Write the whole array with a :class:`list` of element values.
        A multidimensional array is an array of arrays: ``dut.arr[i][j]``.
        An array of records has no :attr:`!value`; use ``dut.arr[i].my_field.value``.
    * - ``time`` and other physical types
      - Not accessible
      -
      -


Verilog and SystemVerilog
=========================

.. list-table::
    :header-rows: 1
    :widths: 30 25 15 30

    * - Verilog type
      - cocotb object
      - ``.value`` type
      - Notes
    * - Single-bit ``reg``, ``wire``, ``logic``, ``bit``
      - :class:`~cocotb.handle.LogicObject`
      - :class:`~cocotb.types.Logic`
      - Write a :class:`~cocotb.types.Logic`, ``0``/``1``, or a :class:`str` like ``"Z"``.
    * - Packed vectors, for example ``logic [7:0]``, ``reg signed [7:0]``, or ``logic [3:0][7:0]``
      - :class:`~cocotb.handle.PackedArrayObject`
      - :class:`~cocotb.types.LogicArray`
      - Write an :class:`int`, a :class:`str` with one character per bit, like ``"00000101"`` for an 8-bit vector, or a :class:`~cocotb.types.LogicArray`.
        ``dut.vec[i]`` is the element of the outermost packed dimension at HDL index ``i``.
    * - ``int``, ``shortint``, ``longint``, ``byte``, ``integer``
      - :class:`~cocotb.handle.IntegerObject`
      - :class:`int`
      - Some simulators present the 4-state ``integer`` as a packed vector instead.
    * - ``time``
      - :class:`~cocotb.handle.PackedArrayObject`
      - :class:`~cocotb.types.LogicArray`
      - A 64-bit vector.
    * - ``real``, ``shortreal``
      - :class:`~cocotb.handle.RealObject`
      - :class:`float`
      -
    * - ``string``
      - :class:`~cocotb.handle.StringObject`
      - :class:`bytes`
      - Write :class:`bytes`, for example ``"hello".encode("ascii")``.
    * - Enumerations
      - :class:`~cocotb.handle.EnumObject`
      - :class:`int`
      -
    * - Packed structs and unions
      - :class:`~cocotb.handle.PackedStructObject`,
        :class:`~cocotb.handle.PackedUnionObject`
      - :class:`~cocotb.types.LogicArray`
      - The whole struct or union is read and written as one vector.
        Individual members are not accessible: take the bits you need from the value.
    * - Unpacked structs
      - :class:`~cocotb.handle.HierarchyObject`
      - No :attr:`!value`
      - Access the members as attributes: ``dut.my_struct.my_member.value``.
        Each member is a simulator object of the member's own type.
    * - Unpacked arrays, for example ``reg [7:0] mem [0:3]``
      - :class:`~cocotb.handle.ArrayObject`
      - :class:`~cocotb.types.Array`
      - ``dut.mem[i]`` is the element at HDL index ``i``.
        Write the whole array with a :class:`list` of element values.


Indexing a vector's handle vs. its value
========================================

Indexing the simulator object uses the indices from the HDL declaration.
The :class:`~cocotb.types.LogicArray` you get from :attr:`!value` is always indexed from ``n-1`` down to ``0``,
however the vector is declared:

.. code-block:: vhdl

    signal vec : std_logic_vector(0 to 7);

.. code-block:: python

    dut.vec.range  # Range(0, 'to', 7)
    dut.vec[0]  # simulator object for the HDL bit vec(0), the leftmost bit
    dut.vec.value.range  # Range(7, 'downto', 0)
    dut.vec.value[0]  # the rightmost bit of the value


.. _hdl-data-types-simulators:

Simulator differences
=====================

These differences were observed with the simulator versions given.
Newer versions may behave differently.

**GHDL** (5.0.1) gives cocotb access through the :term:`VPI`, which has no VHDL-specific types:

* ``integer``, ``character``, and enumerations are :class:`~cocotb.handle.LogicArrayObject`\ s,
  and ``boolean`` is a :class:`~cocotb.handle.LogicObject`.
  Generics and constants of these types are read-only :class:`~cocotb.handle.LogicArrayObject`\ s.
* Records, ``real`` signals, ``time``, and multidimensional arrays are not accessible.
* Accessing a ``string`` signal, a ``string`` or ``real`` generic, or an array of integers crashes GHDL.
* Bits of a vector cannot be accessed by index.
* Writes to the elements of an array of vectors have no effect.

**Icarus Verilog** (12.0):

* Signals that are not used anywhere in the design are removed and cannot be found.
* Packed structs, packed unions, enumerations, and multidimensional packed arrays are presented as one-dimensional :class:`~cocotb.handle.PackedArrayObject`\ s.
* Multidimensional unpacked arrays are presented as one-dimensional :class:`~cocotb.handle.ArrayObject`\ s.
* ``string`` variables are not accessible.
* Parameters of type ``integer`` or with a packed range are read-only :class:`~cocotb.handle.LogicArrayObject`\ s.

See also the reported issues for :ref:`Icarus Verilog <sim-icarus-issues>`, :ref:`GHDL <sim-ghdl-issues>`, and :ref:`NVC <sim-nvc-issues>`.
