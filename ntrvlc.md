_Pronounced "Intervallic"_
***
[[/images/ntrvlc.png|ntrvlc module]]

Four 8-step sequences with an incorporated equi-likely quantizer. Each of the four sequences has an independent clock input and a separate output, along with a common polyphonic output. Only sequences with a connected clock input will be sent to the poly out.

If the quantizer does not have any notes active, the module will output raw voltage.

Voltage range can be set in the context menu.

### Stack button
If the stack button is on, the first active sequencer will work normally, but each subsequent sequence will be built on top of the last one, adding or subtracting from the previous (quantized*) voltage. If it's off, each sequencer will function independently.

_*if the quantizer is on_