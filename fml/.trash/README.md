# Hybrid thermal model in OpenFlexo FML

This is a deliberately small FML version of the Java hybrid example:

1. Advance a first-order thermal model by one explicit-Euler step.
2. Add a residual correction to the simulated temperature.

`residualCorrection` is passed into `step` as an input. It stands in for the
output of an ML model; this example does not implement or run a neural network,
Modelica, or PyTorch.

The FML model is in [HybridThermal.fml](HybridThermal.fml). The accompanying
FML-script [RunHybridThermal.fmlscript](RunHybridThermal.fmlscript) instantiates
it, runs one step, and checks the intermediate and hybrid temperatures. It uses
the same test-resource-center URI convention as the OpenFlexo FML guide, so
make the model available to the OpenFlexo runtime at that URI before running
the script.

For `power=100 W`, `ambient=20 degC`, `dt=1 s`, and a residual of `-0.5 degC`,
the step gives approximately `981.4 degC` from the thermal model and
`980.9 degC` after the correction.
