# Bousse, Erwan and Leroy, Dorian and Combemale, Benoit and Wimmer, Manuel and Baudry, Benoit. Omniscient Debugging for xDSLs (SoSyM 2018)

Pattern for Debugging, relying on an *instrumented version* of the execution engine.
- The execution engine is responsible for applying the semantics;
- It interrupts the execution at appropriate points to _send notifications_ to _ execution listeners_
This has the advantage of plugging generically tools to the execution engine.

*Generic Trace Management Facility*:
- *Trace Metamodel* captures the _execution steps_ and the _model states_;
- *Trace Builder* builds traces during execution;
- *Model State Manager* to store model states during execution