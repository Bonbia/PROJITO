# Step 0 - Defining the Problem

I am following the guideline of the project from the local app and the lab description.

In the lab description this is the design inputs that we can modify/Optimise.

```
The following additional design inputs need to be optimised:
- Wall thermal insulation (e.g. thickness of the insulation material)
- Roof thermal insulation
- Window types (Sgl, Dbl, Tpl)
- WWR
- Lighting system (among 3 choices)
- Ventilative cooling (ACH-ventilation – summer) control temperatures
- Ventilative cooling (ACH-ventilation summer) airflow values
- Shading control temperature & GHI
- (mechanical ventilation flow rates for IAQ)
```

_Q: Can we modify the external layer of the building ? --> the outside brick layer_\
_A: We can only modify the Insulation Layer and its thickness_
_Need for the range of the thickness_\
_Q: Can we just select all or Swap the whole build-up ?_\
_A: The Swap the whole build-up is going to change the whole structure of the build that is simulated._

I have define the problem (that will be modify) and got this cell problem:

<details>
<summary>Here</summary>

```
# Define the problem: what to vary (parameters), what to improve (objectives), how EnergyPlus is run.
# Written by the platform from the problem you defined; change it as you like.
# It needs two names from the cell above: idf (the model, bdopt.load_idf) and epw_file (the weather file).
# Every selector is checked against the model when the evaluator is created, with suggestions for a typo.
from bdopt import EnergyPlusEvaluator, FieldSelector, Parameter, Problem, RangeParameter
from bdopt.sampling import lhs

# 8 parameters = 8 columns of `samples`, however many objects each one writes.
parameters = []

# External walls conductivity Brickwork Outer_.1
#   writes 1 Material object, field "Conductivity"
external_walls_conductivity_sel = FieldSelector(
    class_name="Material",
    object_name="Brickwork Outer_.1",
    field_name="Conductivity",
)
parameters.append(Parameter(
    selector=external_walls_conductivity_sel,
    value_descriptor=RangeParameter(0.42, 1.3),
    name="External walls conductivity Brickwork Outer_.1",
))

# External walls conductivity _InsulationEX_.01
#   writes 1 Material object, field "Conductivity"
external_walls_conductivity_2_sel = FieldSelector(
    class_name="Material",
    object_name="_InsulationEX_.01",
    field_name="Conductivity",
)
parameters.append(Parameter(
    selector=external_walls_conductivity_2_sel,
    value_descriptor=RangeParameter(0.017, 0.051),
    name="External walls conductivity _InsulationEX_.01",
))

# External walls conductivity Concrete Block (Medium)_.1
#   writes 1 Material object, field "Conductivity"
external_walls_conductivity_3_sel = FieldSelector(
    class_name="Material",
    object_name="Concrete Block (Medium)_.1",
    field_name="Conductivity",
)
parameters.append(Parameter(
    selector=external_walls_conductivity_3_sel,
    value_descriptor=RangeParameter(0.26, 0.77),
    name="External walls conductivity Concrete Block (Medium)_.1",
))

# External walls conductivity Gypsum Plastering_.013
#   writes 1 Material object, field "Conductivity"
external_walls_conductivity_4_sel = FieldSelector(
    class_name="Material",
    object_name="Gypsum Plastering_.013",
    field_name="Conductivity",
)
parameters.append(Parameter(
    selector=external_walls_conductivity_4_sel,
    value_descriptor=RangeParameter(0.2, 0.6),
    name="External walls conductivity Gypsum Plastering_.013",
))

# Roof conductivity Plasterboard_.013
#   writes 1 Material object, field "Conductivity"
roof_conductivity_plasterboa_sel = FieldSelector(
    class_name="Material",
    object_name="Plasterboard_.013",
    field_name="Conductivity",
)
parameters.append(Parameter(
    selector=roof_conductivity_plasterboa_sel,
    value_descriptor=RangeParameter(0.13, 0.38),
    name="Roof conductivity Plasterboard_.013",
))

# Roof thermal resistance 3_RVAL_3
#   writes 1 Material:NoMass object, field "Thermal Resistance"
roof_thermal_resistance_3_rv_sel = FieldSelector(
    class_name="Material:NoMass",
    object_name="3_RVAL_3",
    field_name="Thermal Resistance",
)
parameters.append(Parameter(
    selector=roof_thermal_resistance_3_rv_sel,
    value_descriptor=RangeParameter(0.09, 0.27),
    name="Roof thermal resistance 3_RVAL_3",
))

# Roof conductivity _InsulationEX_Roof_.01
#   writes 1 Material object, field "Conductivity"
roof_conductivity_insulation_sel = FieldSelector(
    class_name="Material",
    object_name="_InsulationEX_Roof_.01",
    field_name="Conductivity",
)
parameters.append(Parameter(
    selector=roof_conductivity_insulation_sel,
    value_descriptor=RangeParameter(0.02, 0.06),
    name="Roof conductivity _InsulationEX_Roof_.01",
))

# Roof conductivity Asphalt 1_.01
#   writes 1 Material object, field "Conductivity"
roof_conductivity_asphalt_1_sel = FieldSelector(
    class_name="Material",
    object_name="Asphalt 1_.01",
    field_name="Conductivity",
)
parameters.append(Parameter(
    selector=roof_conductivity_asphalt_1_sel,
    value_descriptor=RangeParameter(0.35, 1.1),
    name="Roof conductivity Asphalt 1_.01",
))

# Objectives: meters, summed over the run period, in joules.
# A plain name is minimised; MeterReader(name, direction="max") maximises.
objectives = [
    "Electricity:Facility",
    "DistrictCooling:Facility",
    "DistrictHeating:Facility",
]
problem = Problem(parameters, objectives)

# EnergyPlus writes every Output:Variable the model asks for into its results database, and a detailed model
# asks for hundreds. The objectives are meters, which the evaluator requests by itself, so none of those
# variables is needed: they are removed from the copy that is simulated (idf itself is left as it is).
# An objective that reads a variable, e.g. VariableReader, makes the evaluator request that variable itself.
sim_idf = idf.copy()
sim_idf.remove(sim_idf.by_class("Output:Variable"))
evaluator = EnergyPlusEvaluator(
    problem, sim_idf, epw_file,
    out_dir="/tmp/bdopt_runs",  # run folders on the container's own disk: much faster than a shared folder
    err_dir="outputdir",        # a run that fails is kept here, with EnergyPlus' error file
    processes=2,                # EnergyPlus runs in parallel
)

samples = lhs(problem, 20)  # 20 Latin hypercube samples: a row per design, a column per parameter
# lhs(problem, 20, seed=1) gives the same samples every time, and runs already done are not repeated (the cache lives in /tmp/bdopt_runs, so until the container is recreated).

```

</details>

_Q: What is the use of the problem cell ?_\
_A: It defines all the variable and problem for the modelisation_

First version of the surrogate model with Problem definition : [Surrogate.ipynb](/SurrogateNotebook.ipynb)

After Talking with the teacher and reading the slides information, I modify the problem cell.

<details>
<summary>Here</summary>

```
# Define the problem: what to vary (parameters), what to improve (objectives), how EnergyPlus is run.
# Written by the platform from the problem you defined; change it as you like.
# It needs two names from the cell above: idf (the model, bdopt.load_idf) and epw_file (the weather file).
# Every selector is checked against the model when the evaluator is created, with suggestions for a typo.
from bdopt import EnergyPlusEvaluator, FieldSelector, Parameter, Problem, RangeParameter
from bdopt.sampling import lhs

# 4 parameters = 4 columns of `samples`, however many objects each one writes.
parameters = []

# External walls conductivity _InsulationEX_.01
#   writes 1 Material object, field "Conductivity"
external_walls_conductivity_sel = FieldSelector(
    class_name="Material",
    object_name="_InsulationEX_.01",
    field_name="Conductivity",
)
parameters.append(Parameter(
    selector=external_walls_conductivity_sel,
    value_descriptor=RangeParameter(0.017, 0.1),
    name="External walls conductivity _InsulationEX_.01",
))

# Roof conductivity _InsulationEX_Roof_.01
#   writes 1 Material object, field "Conductivity"
roof_conductivity_insulation_sel = FieldSelector(
    class_name="Material",
    object_name="_InsulationEX_Roof_.01",
    field_name="Conductivity",
)
parameters.append(Parameter(
    selector=roof_conductivity_insulation_sel,
    value_descriptor=RangeParameter(0.02, 0.06),
    name="Roof conductivity _InsulationEX_Roof_.01",
))

# External walls thickness _InsulationEX_.01
#   writes 1 Material object, field "Thickness"
external_walls_thickness_ins_sel = FieldSelector(
    class_name="Material",
    object_name="_InsulationEX_.01",
    field_name="Thickness",
)
parameters.append(Parameter(
    selector=external_walls_thickness_ins_sel,
    value_descriptor=RangeParameter(0.05, 0.15),
    name="External walls thickness _InsulationEX_.01",
))

# Roof thickness _InsulationEX_Roof_.01
#   writes 1 Material object, field "Thickness"
roof_thickness_insulationex_sel = FieldSelector(
    class_name="Material",
    object_name="_InsulationEX_Roof_.01",
    field_name="Thickness",
)
parameters.append(Parameter(
    selector=roof_thickness_insulationex_sel,
    value_descriptor=RangeParameter(0.08, 0.2),
    name="Roof thickness _InsulationEX_Roof_.01",
))

# Objectives: meters, summed over the run period, in joules.
# A plain name is minimised; MeterReader(name, direction="max") maximises.
objectives = [
    "Electricity:Facility",
    "DistrictCooling:Facility",
    "DistrictHeating:Facility",
]
problem = Problem(parameters, objectives)

# EnergyPlus writes every Output:Variable the model asks for into its results database, and a detailed model
# asks for hundreds. The objectives are meters, which the evaluator requests by itself, so none of those
# variables is needed: they are removed from the copy that is simulated (idf itself is left as it is).
# An objective that reads a variable, e.g. VariableReader, makes the evaluator request that variable itself.
sim_idf = idf.copy()
sim_idf.remove(sim_idf.by_class("Output:Variable"))
evaluator = EnergyPlusEvaluator(
    problem, sim_idf, epw_file,
    out_dir="/tmp/bdopt_runs",  # run folders on the container's own disk: much faster than a shared folder
    err_dir="outputdir",        # a run that fails is kept here, with EnergyPlus' error file
    processes=2,                # EnergyPlus runs in parallel
)

samples = lhs(problem, 20)  # 20 Latin hypercube samples: a row per design, a column per parameter
# lhs(problem, 20, seed=1) gives the same samples every time, and runs already done are not repeated (the cache lives in /tmp/bdopt_runs, so until the container is recreated).
```

</details>
After I have define the problem I generate my sample by using the LHS method.
After my point are generated I simulate the output with the evaluator from EnergyPlus.
This evaluation gives me the output I am going to calibrate my surrogate model on.
We can hope that the more point the better it is. (I will try to find a good number of point to run the training on) Once are simulation are done we save it in a csv file so we don t have to run again the evaluation.

I tried to train two models from bdopt Gaussian process and the Multi Layer Perceptron (MLP).

To get the files go to backend/surrogatenb

I have train the GP-model on all the samples as it got better results on the training.

After that I calculated the Pareto Front to get the best design.
I got the IDF and run the simulation with Energy evaluator.

The pipeline is working and I will complexify the DesignProblem to take more parameters.

_Q: I don t know how to chose some parameter that should for me not be simulate (for ex Number of people per area). For me we should know the number and not try to guess it. It is imposed to us and not for us to chose it_\
_A: I guess we can impose it on the design of the building?_

<details>
<summary>Here</summary>

```
# Define the problem: what to vary (parameters), what to improve (objectives), how EnergyPlus is run.
# Written by the platform from the problem you defined; change it as you like.
# It needs two names from the cell above: idf (the model, bdopt.load_idf) and epw_file (the weather file).
# Every selector is checked against the model when the evaluator is created, with suggestions for a typo.
from bdopt import (
    CategoryParameter, EnergyPlusEvaluator, FieldSelector, MultiSelector, Parameter, Problem,
    RangeParameter,
)
from bdopt.sampling import lhs

# The blinds over the windows whose construction changes. A blind given as a shaded construction only fits
# the glazing it was built with; given as a material it fits whichever glazing a sample picks.
# WindowShadingControl, by position in the IDD (the name is field 0):
#   field 4 is "Construction with Shading Name", field 10 is "Shading Device Material Name".
for control, blind in [
    ("11001", "20002"), ("21001", "20002"), ("11002", "20002"), ("11003", "20002"),
]:
    shading = idf.find("WindowShadingControl", control)[0]
    shading.set(10, blind)
    shading.set(4, "")

# 47 parameters = 47 columns of `samples`, however many objects each one writes.
parameters = []

# External walls conductivity _InsulationEX_.01
#   writes 1 Material object, field "Conductivity"
external_walls_conductivity_sel = FieldSelector(
    class_name="Material",
    object_name="_InsulationEX_.01",
    field_name="Conductivity",
)
parameters.append(Parameter(
    selector=external_walls_conductivity_sel,
    value_descriptor=RangeParameter(0.017, 0.1),
    name="External walls conductivity _InsulationEX_.01",
))

# Roof conductivity _InsulationEX_Roof_.01
#   writes 1 Material object, field "Conductivity"
roof_conductivity_insulation_sel = FieldSelector(
    class_name="Material",
    object_name="_InsulationEX_Roof_.01",
    field_name="Conductivity",
)
parameters.append(Parameter(
    selector=roof_conductivity_insulation_sel,
    value_descriptor=RangeParameter(0.02, 0.06),
    name="Roof conductivity _InsulationEX_Roof_.01",
))

# External walls thickness _InsulationEX_.01
#   writes 1 Material object, field "Thickness"
external_walls_thickness_ins_sel = FieldSelector(
    class_name="Material",
    object_name="_InsulationEX_.01",
    field_name="Thickness",
)
parameters.append(Parameter(
    selector=external_walls_thickness_ins_sel,
    value_descriptor=RangeParameter(0.05, 0.15),
    name="External walls thickness _InsulationEX_.01",
))

# Roof thickness _InsulationEX_Roof_.01
#   writes 1 Material object, field "Thickness"
roof_thickness_insulationex_sel = FieldSelector(
    class_name="Material",
    object_name="_InsulationEX_Roof_.01",
    field_name="Thickness",
)
parameters.append(Parameter(
    selector=roof_thickness_insulationex_sel,
    value_descriptor=RangeParameter(0.08, 0.2),
    name="Roof thickness _InsulationEX_Roof_.01",
))

# Windows construction
#   writes 4 FenestrationSurface:Detailed objects, field "Construction Name"
#   The column holds the option itself; problem.json numbered the options:
#     1 = Sgl Clr 6mm - 1001, 2 = Trp LoE (e2=e5=.1) Clr 3mm/13mm Arg - 1002,
#     3 = Dbl LoE (e2=.1) Clr 6mm/13mm Arg - 1003, 4 = Dbl Clr 3mm/13mm Arg,
#     5 = Dbl Clr 3mm/13mm Air, 6 = Dbl Clr 3mm/6mm Air, 7 = Dbl Clr 6mm/6mm Air,
#     8 = Dbl Clr 6mm/13mm Air, 9 = Dbl Clr 6mm/13mm Arg
windows_construction_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f_Wall_5_0_0_0_0_0_Win", "Block1:OfficeXSEX1f_Wall_5_0_0_0_0_0_Win",
        "Block1:OfficeXNWX1f_Wall_3_0_0_0_0_0_Win", "Block1:OfficeXNEX1f_Wall_3_0_0_0_0_0_Win",
    ],
    class_name="FenestrationSurface:Detailed", field_name="Construction Name",
)
windows_construction_options = CategoryParameter([
    "Sgl Clr 6mm - 1001", "Trp LoE (e2=e5=.1) Clr 3mm/13mm Arg - 1002",
    "Dbl LoE (e2=.1) Clr 6mm/13mm Arg - 1003", "Dbl Clr 3mm/13mm Arg", "Dbl Clr 3mm/13mm Air",
    "Dbl Clr 3mm/6mm Air", "Dbl Clr 6mm/6mm Air", "Dbl Clr 6mm/13mm Air", "Dbl Clr 6mm/13mm Arg",
])
parameters.append(Parameter(
    selector=windows_construction_sel,
    value_descriptor=windows_construction_options,
    name="Windows construction",
))

# WindowShadingControl Setpoint 2
#   writes every WindowShadingControl object, field "Setpoint 2"
windowshadingcontrol_setpoin_sel = FieldSelector(
    class_name="WindowShadingControl",
    object_name="*",
    field_name="Setpoint 2",
)
parameters.append(Parameter(
    selector=windowshadingcontrol_setpoin_sel,
    value_descriptor=RangeParameter(60, 180),
    name="WindowShadingControl Setpoint 2",
))

# WindowShadingControl Setpoint
#   writes every WindowShadingControl object, field "Setpoint"
windowshadingcontrol_setpoin_2_sel = FieldSelector(
    class_name="WindowShadingControl",
    object_name="*",
    field_name="Setpoint",
)
parameters.append(Parameter(
    selector=windowshadingcontrol_setpoin_2_sel,
    value_descriptor=RangeParameter(12, 36),
    name="WindowShadingControl Setpoint",
))

# Cooling setpoint 16 Apr–14 Oct, Mon–Fri, summer design day, 05:00–19:00
#   writes 5 Schedule:Compact objects, field "Field 10"
#   Schedule:Compact fields are numbered, not named: field_index=11 is its "Field 10".
cooling_setpoint_16_apr_14_o_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Cooling SP Sch", "Block1:OfficeXSEX1f Cooling SP Sch",
        "Block1:OfficeXNWX1f Cooling SP Sch", "Block1:OfficeXNEX1f Cooling SP Sch",
        "Block1:CorridorX1f Cooling SP Sch",
    ],
    class_name="Schedule:Compact", field_index=11,
)
parameters.append(Parameter(
    selector=cooling_setpoint_16_apr_14_o_sel,
    value_descriptor=RangeParameter(24, 28),
    name="Cooling setpoint 16 Apr–14 Oct, Mon–Fri, summer design day, 05:00–19:00",
))

# Cooling setpoint 16 Apr–14 Oct, Mon–Fri, summer design day, 00:00–05:00
#   writes 5 Schedule:Compact objects, field "Field 8"
#   Schedule:Compact fields are numbered, not named: field_index=9 is its "Field 8".
cooling_setpoint_16_apr_14_o_2_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Cooling SP Sch", "Block1:OfficeXSEX1f Cooling SP Sch",
        "Block1:OfficeXNWX1f Cooling SP Sch", "Block1:OfficeXNEX1f Cooling SP Sch",
        "Block1:CorridorX1f Cooling SP Sch",
    ],
    class_name="Schedule:Compact", field_index=9,
)
parameters.append(Parameter(
    selector=cooling_setpoint_16_apr_14_o_2_sel,
    value_descriptor=RangeParameter(30, 34),
    name="Cooling setpoint 16 Apr–14 Oct, Mon–Fri, summer design day, 00:00–05:00",
))

# Cooling 16 Apr–14 Oct, Mon–Fri, summer design day: end of the 05:00 slot
#   writes 5 Schedule:Compact objects, field "Field 7"
#   Schedule:Compact fields are numbered, not named: field_index=8 is its "Field 7".
#   The column holds the option itself; problem.json numbered the options:
#     1 = Until: 03:00, 2 = Until: 03:30, 3 = Until: 04:00, 4 = Until: 04:30, 5 = Until: 05:00,
#     6 = Until: 05:30, 7 = Until: 06:00, 8 = Until: 06:30, 9 = Until: 07:00
cooling_16_apr_14_oct_mon_fr_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Cooling SP Sch", "Block1:OfficeXSEX1f Cooling SP Sch",
        "Block1:OfficeXNWX1f Cooling SP Sch", "Block1:OfficeXNEX1f Cooling SP Sch",
        "Block1:CorridorX1f Cooling SP Sch",
    ],
    class_name="Schedule:Compact", field_index=8,
)
cooling_16_apr_14_oct_mon_fr_options = CategoryParameter([
    "Until: 03:00", "Until: 03:30", "Until: 04:00", "Until: 04:30", "Until: 05:00", "Until: 05:30",
    "Until: 06:00", "Until: 06:30", "Until: 07:00",
])
parameters.append(Parameter(
    selector=cooling_16_apr_14_oct_mon_fr_sel,
    value_descriptor=cooling_16_apr_14_oct_mon_fr_options,
    name="Cooling 16 Apr–14 Oct, Mon–Fri, summer design day: end of the 05:00 slot",
))

# Cooling 16 Apr–14 Oct, Mon–Fri, summer design day: end of the 19:00 slot
#   writes 5 Schedule:Compact objects, field "Field 9"
#   Schedule:Compact fields are numbered, not named: field_index=10 is its "Field 9".
#   The column holds the option itself; problem.json numbered the options:
#     1 = Until: 17:00, 2 = Until: 17:30, 3 = Until: 18:00, 4 = Until: 18:30, 5 = Until: 19:00,
#     6 = Until: 19:30, 7 = Until: 20:00, 8 = Until: 20:30, 9 = Until: 21:00
cooling_16_apr_14_oct_mon_fr_2_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Cooling SP Sch", "Block1:OfficeXSEX1f Cooling SP Sch",
        "Block1:OfficeXNWX1f Cooling SP Sch", "Block1:OfficeXNEX1f Cooling SP Sch",
        "Block1:CorridorX1f Cooling SP Sch",
    ],
    class_name="Schedule:Compact", field_index=10,
)
cooling_16_apr_14_oct_mon_fr_2_options = CategoryParameter([
    "Until: 17:00", "Until: 17:30", "Until: 18:00", "Until: 18:30", "Until: 19:00", "Until: 19:30",
    "Until: 20:00", "Until: 20:30", "Until: 21:00",
])
parameters.append(Parameter(
    selector=cooling_16_apr_14_oct_mon_fr_2_sel,
    value_descriptor=cooling_16_apr_14_oct_mon_fr_2_options,
    name="Cooling 16 Apr–14 Oct, Mon–Fri, summer design day: end of the 19:00 slot",
))

# Cooling setpoint 16 Apr–14 Oct, Mon–Fri, summer design day, 19:00–24:00
#   writes 5 Schedule:Compact objects, field "Field 12"
#   Schedule:Compact fields are numbered, not named: field_index=13 is its "Field 12".
cooling_setpoint_16_apr_14_o_3_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Cooling SP Sch", "Block1:OfficeXSEX1f Cooling SP Sch",
        "Block1:OfficeXNWX1f Cooling SP Sch", "Block1:OfficeXNEX1f Cooling SP Sch",
        "Block1:CorridorX1f Cooling SP Sch",
    ],
    class_name="Schedule:Compact", field_index=13,
)
parameters.append(Parameter(
    selector=cooling_setpoint_16_apr_14_o_3_sel,
    value_descriptor=RangeParameter(30, 34),
    name="Cooling setpoint 16 Apr–14 Oct, Mon–Fri, summer design day, 19:00–24:00",
))

# Heating setpoint 1 Jan–15 Apr, Mon–Fri, summer design day, 00:00–05:00
#   writes 5 Schedule:Compact objects, field "Field 4"
#   Schedule:Compact fields are numbered, not named: field_index=5 is its "Field 4".
heating_setpoint_1_jan_15_ap_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Heating Setpoint Schedule",
        "Block1:OfficeXSEX1f Heating Setpoint Schedule",
        "Block1:OfficeXNWX1f Heating Setpoint Schedule",
        "Block1:OfficeXNEX1f Heating Setpoint Schedule",
        "Block1:CorridorX1f Heating Setpoint Schedule",
    ],
    class_name="Schedule:Compact", field_index=5,
)
parameters.append(Parameter(
    selector=heating_setpoint_1_jan_15_ap_sel,
    value_descriptor=RangeParameter(14, 18),
    name="Heating setpoint 1 Jan–15 Apr, Mon–Fri, summer design day, 00:00–05:00",
))

# Heating setpoint 1 Jan–15 Apr, Mon–Fri, summer design day, 05:00–19:00
#   writes 5 Schedule:Compact objects, field "Field 6"
#   Schedule:Compact fields are numbered, not named: field_index=7 is its "Field 6".
heating_setpoint_1_jan_15_ap_2_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Heating Setpoint Schedule",
        "Block1:OfficeXSEX1f Heating Setpoint Schedule",
        "Block1:OfficeXNWX1f Heating Setpoint Schedule",
        "Block1:OfficeXNEX1f Heating Setpoint Schedule",
        "Block1:CorridorX1f Heating Setpoint Schedule",
    ],
    class_name="Schedule:Compact", field_index=7,
)
parameters.append(Parameter(
    selector=heating_setpoint_1_jan_15_ap_2_sel,
    value_descriptor=RangeParameter(18, 22),
    name="Heating setpoint 1 Jan–15 Apr, Mon–Fri, summer design day, 05:00–19:00",
))

# Heating setpoint 1 Jan–15 Apr, Mon–Fri, summer design day, 19:00–24:00
#   writes 5 Schedule:Compact objects, field "Field 8"
#   Schedule:Compact fields are numbered, not named: field_index=9 is its "Field 8".
heating_setpoint_1_jan_15_ap_3_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Heating Setpoint Schedule",
        "Block1:OfficeXSEX1f Heating Setpoint Schedule",
        "Block1:OfficeXNWX1f Heating Setpoint Schedule",
        "Block1:OfficeXNEX1f Heating Setpoint Schedule",
        "Block1:CorridorX1f Heating Setpoint Schedule",
    ],
    class_name="Schedule:Compact", field_index=9,
)
parameters.append(Parameter(
    selector=heating_setpoint_1_jan_15_ap_3_sel,
    value_descriptor=RangeParameter(14, 18),
    name="Heating setpoint 1 Jan–15 Apr, Mon–Fri, summer design day, 19:00–24:00",
))

# Heating setpoint 1 Jan–15 Apr, winter design day, 00:00–24:00
#   writes 5 Schedule:Compact objects, field "Field 11"
#   Schedule:Compact fields are numbered, not named: field_index=12 is its "Field 11".
heating_setpoint_1_jan_15_ap_4_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Heating Setpoint Schedule",
        "Block1:OfficeXSEX1f Heating Setpoint Schedule",
        "Block1:OfficeXNWX1f Heating Setpoint Schedule",
        "Block1:OfficeXNEX1f Heating Setpoint Schedule",
        "Block1:CorridorX1f Heating Setpoint Schedule",
    ],
    class_name="Schedule:Compact", field_index=12,
)
parameters.append(Parameter(
    selector=heating_setpoint_1_jan_15_ap_4_sel,
    value_descriptor=RangeParameter(18, 22),
    name="Heating setpoint 1 Jan–15 Apr, winter design day, 00:00–24:00",
))

# Heating setpoint 1 Jan–15 Apr, Sun, Sat, 00:00–24:00
#   writes 5 Schedule:Compact objects, field "Field 14"
#   Schedule:Compact fields are numbered, not named: field_index=15 is its "Field 14".
heating_setpoint_1_jan_15_ap_5_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Heating Setpoint Schedule",
        "Block1:OfficeXSEX1f Heating Setpoint Schedule",
        "Block1:OfficeXNWX1f Heating Setpoint Schedule",
        "Block1:OfficeXNEX1f Heating Setpoint Schedule",
        "Block1:CorridorX1f Heating Setpoint Schedule",
    ],
    class_name="Schedule:Compact", field_index=15,
)
parameters.append(Parameter(
    selector=heating_setpoint_1_jan_15_ap_5_sel,
    value_descriptor=RangeParameter(14, 18),
    name="Heating setpoint 1 Jan–15 Apr, Sun, Sat, 00:00–24:00",
))

# Heating setpoint 1 Jan–15 Apr, holidays, 00:00–24:00
#   writes 5 Schedule:Compact objects, field "Field 17"
#   Schedule:Compact fields are numbered, not named: field_index=18 is its "Field 17".
heating_setpoint_1_jan_15_ap_6_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Heating Setpoint Schedule",
        "Block1:OfficeXSEX1f Heating Setpoint Schedule",
        "Block1:OfficeXNWX1f Heating Setpoint Schedule",
        "Block1:OfficeXNEX1f Heating Setpoint Schedule",
        "Block1:CorridorX1f Heating Setpoint Schedule",
    ],
    class_name="Schedule:Compact", field_index=18,
)
parameters.append(Parameter(
    selector=heating_setpoint_1_jan_15_ap_6_sel,
    value_descriptor=RangeParameter(14, 18),
    name="Heating setpoint 1 Jan–15 Apr, holidays, 00:00–24:00",
))

# Heating setpoint 15 Oct–31 Dec, Mon–Fri, summer design day, 00:00–05:00
#   writes 5 Schedule:Compact objects, field "Field 28"
#   Schedule:Compact fields are numbered, not named: field_index=29 is its "Field 28".
heating_setpoint_15_oct_31_d_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Heating Setpoint Schedule",
        "Block1:OfficeXSEX1f Heating Setpoint Schedule",
        "Block1:OfficeXNWX1f Heating Setpoint Schedule",
        "Block1:OfficeXNEX1f Heating Setpoint Schedule",
        "Block1:CorridorX1f Heating Setpoint Schedule",
    ],
    class_name="Schedule:Compact", field_index=29,
)
parameters.append(Parameter(
    selector=heating_setpoint_15_oct_31_d_sel,
    value_descriptor=RangeParameter(14, 18),
    name="Heating setpoint 15 Oct–31 Dec, Mon–Fri, summer design day, 00:00–05:00",
))

# Heating setpoint 15 Oct–31 Dec, Mon–Fri, summer design day, 05:00–19:00
#   writes 5 Schedule:Compact objects, field "Field 30"
#   Schedule:Compact fields are numbered, not named: field_index=31 is its "Field 30".
heating_setpoint_15_oct_31_d_2_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Heating Setpoint Schedule",
        "Block1:OfficeXSEX1f Heating Setpoint Schedule",
        "Block1:OfficeXNWX1f Heating Setpoint Schedule",
        "Block1:OfficeXNEX1f Heating Setpoint Schedule",
        "Block1:CorridorX1f Heating Setpoint Schedule",
    ],
    class_name="Schedule:Compact", field_index=31,
)
parameters.append(Parameter(
    selector=heating_setpoint_15_oct_31_d_2_sel,
    value_descriptor=RangeParameter(18, 22),
    name="Heating setpoint 15 Oct–31 Dec, Mon–Fri, summer design day, 05:00–19:00",
))

# Heating setpoint 15 Oct–31 Dec, Mon–Fri, summer design day, 19:00–24:00
#   writes 5 Schedule:Compact objects, field "Field 32"
#   Schedule:Compact fields are numbered, not named: field_index=33 is its "Field 32".
heating_setpoint_15_oct_31_d_3_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Heating Setpoint Schedule",
        "Block1:OfficeXSEX1f Heating Setpoint Schedule",
        "Block1:OfficeXNWX1f Heating Setpoint Schedule",
        "Block1:OfficeXNEX1f Heating Setpoint Schedule",
        "Block1:CorridorX1f Heating Setpoint Schedule",
    ],
    class_name="Schedule:Compact", field_index=33,
)
parameters.append(Parameter(
    selector=heating_setpoint_15_oct_31_d_3_sel,
    value_descriptor=RangeParameter(14, 18),
    name="Heating setpoint 15 Oct–31 Dec, Mon–Fri, summer design day, 19:00–24:00",
))

# Heating setpoint 15 Oct–31 Dec, winter design day, 00:00–24:00
#   writes 5 Schedule:Compact objects, field "Field 35"
#   Schedule:Compact fields are numbered, not named: field_index=36 is its "Field 35".
heating_setpoint_15_oct_31_d_4_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Heating Setpoint Schedule",
        "Block1:OfficeXSEX1f Heating Setpoint Schedule",
        "Block1:OfficeXNWX1f Heating Setpoint Schedule",
        "Block1:OfficeXNEX1f Heating Setpoint Schedule",
        "Block1:CorridorX1f Heating Setpoint Schedule",
    ],
    class_name="Schedule:Compact", field_index=36,
)
parameters.append(Parameter(
    selector=heating_setpoint_15_oct_31_d_4_sel,
    value_descriptor=RangeParameter(18, 22),
    name="Heating setpoint 15 Oct–31 Dec, winter design day, 00:00–24:00",
))

# Heating setpoint 15 Oct–31 Dec, Sun, Sat, 00:00–24:00
#   writes 5 Schedule:Compact objects, field "Field 38"
#   Schedule:Compact fields are numbered, not named: field_index=39 is its "Field 38".
heating_setpoint_15_oct_31_d_5_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Heating Setpoint Schedule",
        "Block1:OfficeXSEX1f Heating Setpoint Schedule",
        "Block1:OfficeXNWX1f Heating Setpoint Schedule",
        "Block1:OfficeXNEX1f Heating Setpoint Schedule",
        "Block1:CorridorX1f Heating Setpoint Schedule",
    ],
    class_name="Schedule:Compact", field_index=39,
)
parameters.append(Parameter(
    selector=heating_setpoint_15_oct_31_d_5_sel,
    value_descriptor=RangeParameter(14, 18),
    name="Heating setpoint 15 Oct–31 Dec, Sun, Sat, 00:00–24:00",
))

# Heating setpoint 15 Oct–31 Dec, holidays, 00:00–24:00
#   writes 5 Schedule:Compact objects, field "Field 41"
#   Schedule:Compact fields are numbered, not named: field_index=42 is its "Field 41".
heating_setpoint_15_oct_31_d_6_sel = MultiSelector.from_targets(
    [
        "Block1:OfficeXSWX1f Heating Setpoint Schedule",
        "Block1:OfficeXSEX1f Heating Setpoint Schedule",
        "Block1:OfficeXNWX1f Heating Setpoint Schedule",
        "Block1:OfficeXNEX1f Heating Setpoint Schedule",
        "Block1:CorridorX1f Heating Setpoint Schedule",
    ],
    class_name="Schedule:Compact", field_index=42,
)
parameters.append(Parameter(
    selector=heating_setpoint_15_oct_31_d_6_sel,
    value_descriptor=RangeParameter(14, 18),
    name="Heating setpoint 15 Oct–31 Dec, holidays, 00:00–24:00",
))

# Daylighting:Controls Daylighting Method
#   writes every Daylighting:Controls object, field "Daylighting Method"
#   The column holds the option itself; problem.json numbered the options:
#     1 = SplitFlux, 2 = DElight
daylighting_controls_dayligh_sel = FieldSelector(
    class_name="Daylighting:Controls",
    object_name="*",
    field_name="Daylighting Method",
)
daylighting_controls_dayligh_options = CategoryParameter([
    "SplitFlux", "DElight",
])
parameters.append(Parameter(
    selector=daylighting_controls_dayligh_sel,
    value_descriptor=daylighting_controls_dayligh_options,
    name="Daylighting:Controls Daylighting Method",
))

# Daylighting:Controls Lighting Control Type
#   writes every Daylighting:Controls object, field "Lighting Control Type"
#   The column holds the option itself; problem.json numbered the options:
#     1 = Continuous, 2 = Stepped, 3 = ContinuousOff
daylighting_controls_lightin_sel = FieldSelector(
    class_name="Daylighting:Controls",
    object_name="*",
    field_name="Lighting Control Type",
)
daylighting_controls_lightin_options = CategoryParameter([
    "Continuous", "Stepped", "ContinuousOff",
])
parameters.append(Parameter(
    selector=daylighting_controls_lightin_sel,
    value_descriptor=daylighting_controls_lightin_options,
    name="Daylighting:Controls Lighting Control Type",
))

# Daylighting:Controls Maximum Allowable Discomfort Glare Index
#   writes every Daylighting:Controls object, field "Maximum Allowable Discomfort Glare Index"
daylighting_controls_maximum_sel = FieldSelector(
    class_name="Daylighting:Controls",
    object_name="*",
    field_name="Maximum Allowable Discomfort Glare Index",
)
parameters.append(Parameter(
    selector=daylighting_controls_maximum_sel,
    value_descriptor=RangeParameter(11, 33),
    name="Daylighting:Controls Maximum Allowable Discomfort Glare Index",
))

# Daylighting:Controls Minimum Light Output Fraction for Continuous or ContinuousOff Dimming Control
#   writes every Daylighting:Controls object, field "Minimum Light Output Fraction for Continuous or
#     ContinuousOff Dimming Control"
daylighting_controls_minimum_sel = FieldSelector(
    class_name="Daylighting:Controls",
    object_name="*",
    field_name="Minimum Light Output Fraction for Continuous or ContinuousOff Dimming Control",
)
parameters.append(Parameter(
    selector=daylighting_controls_minimum_sel,
    value_descriptor=RangeParameter(0.05, 0.15),
    name="Daylighting:Controls Minimum Light Output Fraction for Continuous or ContinuousOff Dimming Control",
))

# Daylighting:Controls Minimum Input Power Fraction for Continuous or ContinuousOff Dimming Control
#   writes every Daylighting:Controls object, field "Minimum Input Power Fraction for Continuous or
#     ContinuousOff Dimming Control"
daylighting_controls_minimum_2_sel = FieldSelector(
    class_name="Daylighting:Controls",
    object_name="*",
    field_name="Minimum Input Power Fraction for Continuous or ContinuousOff Dimming Control",
)
parameters.append(Parameter(
    selector=daylighting_controls_minimum_2_sel,
    value_descriptor=RangeParameter(0.05, 0.15),
    name="Daylighting:Controls Minimum Input Power Fraction for Continuous or ContinuousOff Dimming Control",
))

# ZoneControl:Humidistat Dehumidifying Relative Humidity Setpoint Schedule Name
#   writes every ZoneControl:Humidistat object, field "Dehumidifying Relative Humidity Setpoint
#     Schedule Name"
#   The column holds the option itself; problem.json numbered the options:
#     1 = Block1:OfficeXSWX1f Dehumidifying RH Schedule,
#     2 = Block1:OfficeXSEX1f Dehumidifying RH Schedule,
#     3 = Block1:OfficeXNWX1f Dehumidifying RH Schedule,
#     4 = Block1:OfficeXNEX1f Dehumidifying RH Schedule,
#     5 = Block1:CorridorX1f Dehumidifying RH Schedule, 6 = On, 7 = Off, 8 = Work efficiency
zonecontrol_humidistat_dehum_sel = FieldSelector(
    class_name="ZoneControl:Humidistat",
    object_name="*",
    field_name="Dehumidifying Relative Humidity Setpoint Schedule Name",
)
zonecontrol_humidistat_dehum_options = CategoryParameter([
    "Block1:OfficeXSWX1f Dehumidifying RH Schedule",
    "Block1:OfficeXSEX1f Dehumidifying RH Schedule",
    "Block1:OfficeXNWX1f Dehumidifying RH Schedule",
    "Block1:OfficeXNEX1f Dehumidifying RH Schedule", "Block1:CorridorX1f Dehumidifying RH Schedule",
    "On", "Off", "Work efficiency",
])
parameters.append(Parameter(
    selector=zonecontrol_humidistat_dehum_sel,
    value_descriptor=zonecontrol_humidistat_dehum_options,
    name="ZoneControl:Humidistat Dehumidifying Relative Humidity Setpoint Schedule Name",
))

# ZoneControl:Humidistat Humidifying Relative Humidity Setpoint Schedule Name
#   writes every ZoneControl:Humidistat object, field "Humidifying Relative Humidity Setpoint
#     Schedule Name"
#   The column holds the option itself; problem.json numbered the options:
#     1 = Block1:OfficeXSWX1f Humidifying RH Schedule,
#     2 = Block1:OfficeXSEX1f Humidifying RH Schedule,
#     3 = Block1:OfficeXNWX1f Humidifying RH Schedule,
#     4 = Block1:OfficeXNEX1f Humidifying RH Schedule,
#     5 = Block1:CorridorX1f Humidifying RH Schedule, 6 = On, 7 = Off, 8 = Work efficiency
zonecontrol_humidistat_humid_sel = FieldSelector(
    class_name="ZoneControl:Humidistat",
    object_name="*",
    field_name="Humidifying Relative Humidity Setpoint Schedule Name",
)
zonecontrol_humidistat_humid_options = CategoryParameter([
    "Block1:OfficeXSWX1f Humidifying RH Schedule", "Block1:OfficeXSEX1f Humidifying RH Schedule",
    "Block1:OfficeXNWX1f Humidifying RH Schedule", "Block1:OfficeXNEX1f Humidifying RH Schedule",
    "Block1:CorridorX1f Humidifying RH Schedule", "On", "Off", "Work efficiency",
])
parameters.append(Parameter(
    selector=zonecontrol_humidistat_humid_sel,
    value_descriptor=zonecontrol_humidistat_humid_options,
    name="ZoneControl:Humidistat Humidifying Relative Humidity Setpoint Schedule Name",
))

# People Floor Area per Person
#   writes every People object, field "Floor Area per Person"
people_floor_area_per_person_sel = FieldSelector(
    class_name="People",
    object_name="*",
    field_name="Floor Area per Person",
)
parameters.append(Parameter(
    selector=people_floor_area_per_person_sel,
    value_descriptor=RangeParameter(2, 10),
    name="People Floor Area per Person",
))

# People Activity Level Schedule Name
#   writes every People object, field "Activity Level Schedule Name"
#   The column holds the option itself; problem.json numbered the options:
#     1 = Activity Schedule 285, 2 = Activity Schedule 292, 3 = Activity Schedule 299,
#     4 = Activity Schedule 306, 5 = Activity Schedule 313
people_activity_level_schedu_sel = FieldSelector(
    class_name="People",
    object_name="*",
    field_name="Activity Level Schedule Name",
)
people_activity_level_schedu_options = CategoryParameter([
    "Activity Schedule 285", "Activity Schedule 292", "Activity Schedule 299",
    "Activity Schedule 306", "Activity Schedule 313",
])
parameters.append(Parameter(
    selector=people_activity_level_schedu_sel,
    value_descriptor=people_activity_level_schedu_options,
    name="People Activity Level Schedule Name",
))

# Lights Watts per Zone Floor Area
#   writes every Lights object, field "Watts per Zone Floor Area"
lights_watts_per_zone_floor_sel = FieldSelector(
    class_name="Lights",
    object_name="*",
    field_name="Watts per Zone Floor Area",
)
parameters.append(Parameter(
    selector=lights_watts_per_zone_floor_sel,
    value_descriptor=RangeParameter(3.8, 12),
    name="Lights Watts per Zone Floor Area",
))

# OtherEquipment Power per Zone Floor Area
#   writes every OtherEquipment object, field "Power per Zone Floor Area"
otherequipment_power_per_zon_sel = FieldSelector(
    class_name="OtherEquipment",
    object_name="*",
    field_name="Power per Zone Floor Area",
)
parameters.append(Parameter(
    selector=otherequipment_power_per_zon_sel,
    value_descriptor=RangeParameter(5.9, 18),
    name="OtherEquipment Power per Zone Floor Area",
))

# ZoneVentilation:DesignFlowRate Air Changes per Hour
#   writes every ZoneVentilation:DesignFlowRate object, field "Air Changes per Hour"
zoneventilation_designflowra_sel = FieldSelector(
    class_name="ZoneVentilation:DesignFlowRate",
    object_name="*",
    field_name="Air Changes per Hour",
)
parameters.append(Parameter(
    selector=zoneventilation_designflowra_sel,
    value_descriptor=RangeParameter(0.5, 5),
    name="ZoneVentilation:DesignFlowRate Air Changes per Hour",
))

# ZoneVentilation:DesignFlowRate Design Flow Rate Calculation Method
#   writes every ZoneVentilation:DesignFlowRate object, field "Design Flow Rate Calculation Method"
#   The column holds the option itself; problem.json numbered the options:
#     1 = AirChanges/Hour, 2 = Flow/Person, 3 = Flow/Area
zoneventilation_designflowra_2_sel = FieldSelector(
    class_name="ZoneVentilation:DesignFlowRate",
    object_name="*",
    field_name="Design Flow Rate Calculation Method",
)
zoneventilation_designflowra_2_options = CategoryParameter([
    "AirChanges/Hour", "Flow/Person", "Flow/Area",
])
parameters.append(Parameter(
    selector=zoneventilation_designflowra_2_sel,
    value_descriptor=zoneventilation_designflowra_2_options,
    name="ZoneVentilation:DesignFlowRate Design Flow Rate Calculation Method",
))

# ZoneVentilation:DesignFlowRate Maximum Outdoor Temperature
#   writes every ZoneVentilation:DesignFlowRate object, field "Maximum Outdoor Temperature"
zoneventilation_designflowra_3_sel = FieldSelector(
    class_name="ZoneVentilation:DesignFlowRate",
    object_name="*",
    field_name="Maximum Outdoor Temperature",
)
parameters.append(Parameter(
    selector=zoneventilation_designflowra_3_sel,
    value_descriptor=RangeParameter(14, 42),
    name="ZoneVentilation:DesignFlowRate Maximum Outdoor Temperature",
))

# ZoneVentilation:DesignFlowRate Minimum Indoor Temperature
#   writes every ZoneVentilation:DesignFlowRate object, field "Minimum Indoor Temperature"
zoneventilation_designflowra_4_sel = FieldSelector(
    class_name="ZoneVentilation:DesignFlowRate",
    object_name="*",
    field_name="Minimum Indoor Temperature",
)
parameters.append(Parameter(
    selector=zoneventilation_designflowra_4_sel,
    value_descriptor=RangeParameter(12, 36),
    name="ZoneVentilation:DesignFlowRate Minimum Indoor Temperature",
))

# ZoneVentilation:DesignFlowRate Minimum Outdoor Temperature
#   writes every ZoneVentilation:DesignFlowRate object, field "Minimum Outdoor Temperature"
zoneventilation_designflowra_5_sel = FieldSelector(
    class_name="ZoneVentilation:DesignFlowRate",
    object_name="*",
    field_name="Minimum Outdoor Temperature",
)
parameters.append(Parameter(
    selector=zoneventilation_designflowra_5_sel,
    value_descriptor=RangeParameter(4, 15),
    name="ZoneVentilation:DesignFlowRate Minimum Outdoor Temperature",
))

# ZoneVentilation:DesignFlowRate Delta Temperature
#   writes every ZoneVentilation:DesignFlowRate object, field "Delta Temperature"
zoneventilation_designflowra_6_sel = FieldSelector(
    class_name="ZoneVentilation:DesignFlowRate",
    object_name="*",
    field_name="Delta Temperature",
)
parameters.append(Parameter(
    selector=zoneventilation_designflowra_6_sel,
    value_descriptor=RangeParameter(0, 2),
    name="ZoneVentilation:DesignFlowRate Delta Temperature",
))

# ZoneVentilation:DesignFlowRate Maximum Wind Speed
#   writes every ZoneVentilation:DesignFlowRate object, field "Maximum Wind Speed"
zoneventilation_designflowra_7_sel = FieldSelector(
    class_name="ZoneVentilation:DesignFlowRate",
    object_name="*",
    field_name="Maximum Wind Speed",
)
parameters.append(Parameter(
    selector=zoneventilation_designflowra_7_sel,
    value_descriptor=RangeParameter(5, 30),
    name="ZoneVentilation:DesignFlowRate Maximum Wind Speed",
))

# ZoneVentilation:DesignFlowRate Ventilation Type
#   writes every ZoneVentilation:DesignFlowRate object, field "Ventilation Type"
#   The column holds the option itself; problem.json numbered the options:
#     1 = Natural, 2 = Exhaust, 3 = Intake, 4 = Balanced
zoneventilation_designflowra_8_sel = FieldSelector(
    class_name="ZoneVentilation:DesignFlowRate",
    object_name="*",
    field_name="Ventilation Type",
)
zoneventilation_designflowra_8_options = CategoryParameter([
    "Natural", "Exhaust", "Intake", "Balanced",
])
parameters.append(Parameter(
    selector=zoneventilation_designflowra_8_sel,
    value_descriptor=zoneventilation_designflowra_8_options,
    name="ZoneVentilation:DesignFlowRate Ventilation Type",
))

# ZoneVentilation:DesignFlowRate Schedule Name
#   writes every ZoneVentilation:DesignFlowRate object, field "Schedule Name"
#   The column holds the option itself; problem.json numbered the options:
#     1 = _Summer_Ventilation, 2 = Work efficiency
zoneventilation_designflowra_9_sel = FieldSelector(
    class_name="ZoneVentilation:DesignFlowRate",
    object_name="*",
    field_name="Schedule Name",
)
zoneventilation_designflowra_9_options = CategoryParameter([
    "_Summer_Ventilation", "Work efficiency",
])
parameters.append(Parameter(
    selector=zoneventilation_designflowra_9_sel,
    value_descriptor=zoneventilation_designflowra_9_options,
    name="ZoneVentilation:DesignFlowRate Schedule Name",
))

# ZoneInfiltration:DesignFlowRate Air Changes per Hour
#   writes every ZoneInfiltration:DesignFlowRate object, field "Air Changes per Hour"
zoneinfiltration_designflowr_sel = FieldSelector(
    class_name="ZoneInfiltration:DesignFlowRate",
    object_name="*",
    field_name="Air Changes per Hour",
)
parameters.append(Parameter(
    selector=zoneinfiltration_designflowr_sel,
    value_descriptor=RangeParameter(0.05, 0.6),
    name="ZoneInfiltration:DesignFlowRate Air Changes per Hour",
))

# ZoneInfiltration:DesignFlowRate Schedule Name
#   writes every ZoneInfiltration:DesignFlowRate object, field "Schedule Name"
#   The column holds the option itself; problem.json numbered the options:
#     1 = On 24/7, 2 = Work efficiency
zoneinfiltration_designflowr_2_sel = FieldSelector(
    class_name="ZoneInfiltration:DesignFlowRate",
    object_name="*",
    field_name="Schedule Name",
)
zoneinfiltration_designflowr_2_options = CategoryParameter([
    "On 24/7", "Work efficiency",
])
parameters.append(Parameter(
    selector=zoneinfiltration_designflowr_2_sel,
    value_descriptor=zoneinfiltration_designflowr_2_options,
    name="ZoneInfiltration:DesignFlowRate Schedule Name",
))

# ZoneInfiltration:DesignFlowRate Design Flow Rate Calculation Method
#   writes every ZoneInfiltration:DesignFlowRate object, field "Design Flow Rate Calculation Method"
#   The column holds the option itself; problem.json numbered the options:
#     1 = AirChanges/Hour, 2 = Flow/Area
zoneinfiltration_designflowr_3_sel = FieldSelector(
    class_name="ZoneInfiltration:DesignFlowRate",
    object_name="*",
    field_name="Design Flow Rate Calculation Method",
)
zoneinfiltration_designflowr_3_options = CategoryParameter([
    "AirChanges/Hour", "Flow/Area",
])
parameters.append(Parameter(
    selector=zoneinfiltration_designflowr_3_sel,
    value_descriptor=zoneinfiltration_designflowr_3_options,
    name="ZoneInfiltration:DesignFlowRate Design Flow Rate Calculation Method",
))

# Objectives: meters, summed over the run period, in joules.
# A plain name is minimised; MeterReader(name, direction="max") maximises.
objectives = [
    "Electricity:Facility",
    "DistrictCooling:Facility",
    "DistrictHeating:Facility",
]
problem = Problem(parameters, objectives)

# EnergyPlus writes every Output:Variable the model asks for into its results database, and a detailed model
# asks for hundreds. The objectives are meters, which the evaluator requests by itself, so none of those
# variables is needed: they are removed from the copy that is simulated (idf itself is left as it is).
# An objective that reads a variable, e.g. VariableReader, makes the evaluator request that variable itself.
sim_idf = idf.copy()
sim_idf.remove(sim_idf.by_class("Output:Variable"))
evaluator = EnergyPlusEvaluator(
    problem, sim_idf, epw_file,
    out_dir="/tmp/bdopt_runs",  # run folders on the container's own disk: much faster than a shared folder
    err_dir="outputdir",        # a run that fails is kept here, with EnergyPlus' error file
    processes=2,                # EnergyPlus runs in parallel
)

samples = lhs(problem, 20)  # 20 Latin hypercube samples: a row per design, a column per parameter
# lhs(problem, 20, seed=1) gives the same samples every time, and runs already done are not repeated (the cache lives in /tmp/bdopt_runs, so until the container is recreated).
```

</details>

I did some modification on the Problem design to take for account more parameters.

<details>

<summary>Here is a sum up of the parameter that the problem design is using.</summary>

```
The optimization problem consists of 47 decision variables (building model input parameters) and 3 objective functions to be minimized simultaneously. The parameters cover the thermal envelope, HVAC setpoints, equipment, lighting, and ventilation.

---

## 1. Building Thermal Envelope (4 Parameters)

### Exterior Wall Insulation (`_InsulationEX_.01`)
* **Thermal Conductivity (`Conductivity`)**
  * *Type:* Continuous
  * *Range:* $[0.017, 0.10]$ W/m·K
  * *Description:* Defines the insulation property of the exterior vertical wall material. Lower thermal conductivity increases the overall thermal resistance of the wall.
* **Thickness (`Thickness`)**
  * *Type:* Continuous
  * *Range:* $[0.05, 0.15]$ m
  * *Description:* Thickness of the insulation layer applied to the exterior or interior face of the wall assembly.

### Roof Insulation (`_InsulationEX_Roof_.01`)
* **Thermal Conductivity (`Conductivity`)**
  * *Type:* Continuous
  * *Range:* $[0.02, 0.06]$ W/m·K
  * *Description:* Thermal conductivity of the insulation material installed in the roof/attic assembly.
* **Thickness (`Thickness`)**
  * *Type:* Continuous
  * *Range:* $[0.08, 0.20]$ m
  * *Description:* Total thickness of the roof insulation layer.

---

## 2. Windows and Solar Shading (3 Parameters)

* **Glazing Construction (`Windows construction`)**
  * *Type:* Categorical (9 options)
  * *Options:* Single Glazing (6mm Clear), Double Glazing (Air/Argon, 3mm/6mm/13mm, Low-E coating), Triple Glazing (Argon, Low-E).
  * *Description:* Selects the glazing type that determines thermal transmittance ($U$-value), solar heat gain coefficient ($SHGC$ / $g$-value), and visible light transmittance ($\tau_v$).
* **Shading Activation Threshold - Level 1 (`WindowShadingControl Setpoint`)**
  * *Type:* Continuous
  * *Range:* $[12, 36]$ W/m² (or Lux depending on the configured control mode)
  * *Description:* Sets the minimum incident solar radiation threshold above which the movable shading device (blinds) begins to close.
* **Shading Activation Threshold - Level 2 (`WindowShadingControl Setpoint 2`)**
  * *Type:* Continuous
  * *Range:* $[60, 180]$ W/m²
  * *Description:* Upper setpoint for dynamic two-level control of window shading.

---

## 3. Cooling Setpoints (5 Parameters)

### Temperature Setpoints (`ThermostatSetpoint:DualSetpoint`)
* **Occupied Cooling Setpoint (05:00 – 19:00)**
  * *Type:* Continuous
  * *Range:* $[24.0, 28.0]$ °C
  * *Description:* Target indoor air temperature during weekday working hours.
* **Unoccupied Cooling Setpoint Night/Morning (00:00 – 05:00)**
  * *Type:* Continuous
  * *Range:* $[30.0, 34.0]$ °C
  * *Description:* Air conditioning trigger temperature during the night to limit nocturnal overheating of the building.
* **Unoccupied Cooling Setpoint Evening (19:00 – 24:00)**
  * *Type:* Continuous
  * *Range:* $[30.0, 34.0]$ °C
  * *Description:* Temperature setpoint for partial setback/shutoff in the late evening.

### Adjustable Schedule Thresholds
* **End Time for Night/Morning Schedule**
  * *Type:* Categorical (`Until: 03:00`, `Until: 03:30`, ..., `Until: 07:00`)
  * *Description:* Defines the exact transition time between the nighttime regime and the morning occupied regime.
* **End Time for Evening Occupied Schedule**
  * *Type:* Categorical (`Until: 17:00`, `Until: 17:30`, ..., `Until: 21:00`)
  * *Description:* Defines the exact transition time between the daytime occupied setpoint and the evening unoccupied mode.

---

## 4. Heating Setpoints (12 Parameters)

Heating setpoints apply across 5 thermal zones (Offices and Corridor) for two distinct periods of the year.

### Period 1: Winter / Spring (January 1st – April 15th)
1. **Weekdays - Unoccupied Morning Slot (00:00 – 05:00):** Continuous $[14.0, 18.0]$ °C.
2. **Weekdays - Occupied Day Slot (05:00 – 19:00):** Continuous $[18.0, 22.0]$ °C.
3. **Weekdays - Unoccupied Evening Slot (19:00 – 24:00):** Continuous $[14.0, 18.0]$ °C.
4. **Winter Design Day (00:00 – 24:00):** Continuous $[18.0, 22.0]$ °C.
5. **Saturday & Sunday (00:00 – 24:00):** Continuous $[14.0, 18.0]$ °C.
6. **Holidays (00:00 – 24:00):** Continuous $[14.0, 18.0]$ °C.

### Period 2: Autumn / Winter (October 15th – December 31st)
7. **Weekdays - Unoccupied Morning Slot (00:00 – 05:00):** Continuous $[14.0, 18.0]$ °C.
8. **Weekdays - Occupied Day Slot (05:00 – 19:00):** Continuous $[18.0, 22.0]$ °C.
9. **Weekdays - Unoccupied Evening Slot (19:00 – 24:00):** Continuous $[14.0, 18.0]$ °C.
10. **Winter Design Day (00:00 – 24:00):** Continuous $[18.0, 22.0]$ °C.
11. **Saturday & Sunday (00:00 – 24:00):** Continuous $[14.0, 18.0]$ °C.
12. **Holidays (00:00 – 24:00):** Continuous $[14.0, 18.0]$ °C.

---

## 5. Daylighting and Artificial Lighting (6 Parameters)

* **Daylighting Calculation Method (`Daylighting Method`)**
  * *Type:* Categorical (`SplitFlux`, `DElight`)
  * *Description:* Optical calculation algorithm used to determine natural illuminance at the reference point inside the zone.
* **Lighting Control Type (`Lighting Control Type`)**
  * *Type:* Categorical (`Continuous`, `Stepped`, `ContinuousOff`)
  * *Description:* Dimming method for adjusting artificial lighting output based on available daylight.
* **Maximum Discomfort Glare Index (`Discomfort Glare Index`)**
  * *Type:* Continuous
  * *Range:* $[11.0, 33.0]$
  * *Description:* Maximum DGI threshold above which window shades close to reduce visual discomfort.
* **Minimum Light Output Fraction (`Minimum Input Light Fraction`)**
  * *Type:* Continuous
  * *Range:* $[0.05, 0.15]$
  * *Description:* Minimum percentage of light output emitted when dimming reaches its lowest level.
* **Minimum Electrical Power Fraction (`Minimum Input Power Fraction`)**
  * *Type:* Continuous
  * *Range:* $[0.05, 0.15]$
  * *Description:* Minimum percentage of electrical power consumed by fixtures when at the lowest dimming level.
* **Installed Lighting Power Density (`Watts per Zone Floor Area`)**
  * *Type:* Continuous
  * *Range:* $[3.8, 12.0]$ W/m²
  * *Description:* Installed electrical power density for artificial lighting per unit of usable floor area.

---

## 6. Humidity Control (2 Parameters)

* **Dehumidification Setpoint Schedule (`Dehumidification Relative Humidity Schedule`)**
  * *Type:* Categorical
  * *Options:* Zone-specific schedules, `On`, `Off`, `Work efficiency`.
  * *Description:* Defines the temporal profile of maximum allowable relative humidity before activating dehumidification.
* **Humidification Setpoint Schedule (`Humidification Relative Humidity Schedule`)**
  * *Type:* Categorical
  * *Options:* Zone-specific schedules, `On`, `Off`, `Work efficiency`.
  * *Description:* Defines the temporal profile of minimum allowable relative humidity before activating humidification.

---

## 7. Occupancy and Internal Equipment Loads (3 Parameters)

* **Floor Area per Occupant (`Floor Area per Person`)**
  * *Type:* Continuous
  * *Range:* $[2.0, 10.0]$ m²/person
  * *Description:* Occupancy density of the building. Directly affects human body heat gains (sensible and latent heat).
* **Metabolic Activity Schedule (`Activity Level Schedule`)**
  * *Type:* Categorical (5 options: `Activity Schedule 285` to `313`)
  * *Description:* Profile of heat dissipation rate per person (e.g., seated office work vs. standing activity).
* **Equipment Power Density (`Power per Zone Floor Area`)**
  * *Type:* Continuous
  * *Range:* $[5.9, 18.0]$ W/m²
  * *Description:* Internal heat gain rate originating from IT equipment and office plug loads per unit of floor area.

---

## 8. Ventilation and Air Infiltration (12 Parameters)

### Design Ventilation / Passive Cooling (`ZoneVentilation:DesignFlowRate`) (9 parameters)
1. **Air Change Rate (`Air Changes per Hour`):** Continuous $[0.5, 5.0]$ ACH. Volume of fresh air introduced per hour.
2. **Design Flow Rate Calculation Method (`Design Flow Rate Calculation Method`):** Categorical (`AirChanges/Hour`, `Flow/Person`, `Flow/Area`).
3. **Maximum Allowable Outdoor Temperature:** Continuous $[14.0, 42.0]$ °C. Upper outdoor temperature limit above which natural ventilation shuts off.
4. **Minimum Allowable Indoor Temperature:** Continuous $[12.0, 36.0]$ °C. Shutoff threshold to prevent overcooling the zone.
5. **Minimum Allowable Outdoor Temperature:** Continuous $[4.0, 15.0]$ °C. Shutoff threshold during cold outdoor conditions.
6. **Minimum Indoor/Outdoor Temperature Difference ($\Delta T$):** Continuous $[0.0, 2.0]$ °C. Minimum temperature difference required to trigger passive ventilation.
7. **Maximum Allowable Wind Speed:** Continuous $[5.0, 30.0]$ m/s. Threshold to close openings in case of strong winds.
8. **Ventilation Type (`Ventilation Type`):** Categorical (`Natural`, `Exhaust`, `Intake`, `Balanced`).
9. **Activation Schedule (`Schedule Name`):** Categorical (`_Summer_Ventilation`, `Work efficiency`).

### Envelope Infiltration (`ZoneInfiltration:DesignFlowRate`) (3 parameters)
10. **Infiltration Air Change Rate (`Air Changes per Hour`):** Continuous $[0.05, 0.60]$ ACH. Defines uncontrolled air tightness of the building envelope.
11. **Infiltration Schedule (`Schedule Name`):** Categorical (`On 24/7`, `Work efficiency`).
12. **Infiltration Flow Rate Calculation Method:** Categorical (`AirChanges/Hour`, `Flow/Area`).

---

## Objective Functions to Minimize

The optimization algorithm (e.g., NSGA-II or LHS) aims to **simultaneously minimize** the 3 annual energy consumption meters, expressed in Joules (J):

1. **`Electricity:Facility`**: Total electrical energy consumption (lighting, equipment, auxiliaries).
2. **`DistrictCooling:Facility`**: Total energy required for zone cooling / air conditioning.
3. **`DistrictHeating:Facility`**: Total thermal energy required for building space heating.

```

</details>

I finished the simulation with the perfect IDF and the model is not simulating the same thing as energy Plus is.

I need to modify or train it again with more sample.

I trained with 100 samples for ~50 parameters.

I added more sample to try to fit all the parameters.
But the I still got some errors for the Heating.

I tried to fit an MLP to see if it would work.
The MLP is working but the IDF given is not running with the EnergyPlus Simulation.

I did tried a new sessions to work on a fresh start and defined a new and maybe simpler problem first.
I also saw that they were more objectives to try (ex carbon footprint.).

<details>

<summary>New simpler pb</summary>

```
    # Define the problem: what to vary (parameters), what to improve (objectives), how EnergyPlus is run.
    # Written by the platform from the problem you defined; change it as you like.
    # It needs two names from the cell above: idf (the model, bdopt.load_idf) and epw_file (the weather file).
    # Every selector is checked against the model when the evaluator is created, with suggestions for a typo.
    from bdopt import (
        CategoryParameter, EnergyPlusEvaluator, FieldSelector, MultiSelector, Parameter, Problem,
        RangeParameter,
    )
    from bdopt.sampling import lhs

    # The blinds over the windows whose construction changes. A blind given as a shaded construction only fits
    # the glazing it was built with; given as a material it fits whichever glazing a sample picks.
    # WindowShadingControl, by position in the IDD (the name is field 0):
    #   field 4 is "Construction with Shading Name", field 10 is "Shading Device Material Name".
    for control, blind in [
        ("11001", "20002"), ("21001", "20002"), ("11002", "20002"), ("11003", "20002"),
    ]:
        shading = idf.find("WindowShadingControl", control)[0]
        shading.set(10, blind)
        shading.set(4, "")

    # 15 parameters = 15 columns of `samples`, however many objects each one writes.
    parameters = []

    # External walls conductivity _InsulationEX_.01
    #   writes 1 Material object, field "Conductivity"
    external_walls_conductivity_sel = FieldSelector(
        class_name="Material",
        object_name="_InsulationEX_.01",
        field_name="Conductivity",
    )
    parameters.append(Parameter(
        selector=external_walls_conductivity_sel,
        value_descriptor=RangeParameter(0.017, 0.1),
        name="External walls conductivity _InsulationEX_.01",
    ))

    # External walls thickness _InsulationEX_.01
    #   writes 1 Material object, field "Thickness"
    external_walls_thickness_ins_sel = FieldSelector(
        class_name="Material",
        object_name="_InsulationEX_.01",
        field_name="Thickness",
    )
    parameters.append(Parameter(
        selector=external_walls_thickness_ins_sel,
        value_descriptor=RangeParameter(0.05, 0.15),
        name="External walls thickness _InsulationEX_.01",
    ))

    # Roof conductivity _InsulationEX_Roof_.01
    #   writes 1 Material object, field "Conductivity"
    roof_conductivity_insulation_sel = FieldSelector(
        class_name="Material",
        object_name="_InsulationEX_Roof_.01",
        field_name="Conductivity",
    )
    parameters.append(Parameter(
        selector=roof_conductivity_insulation_sel,
        value_descriptor=RangeParameter(0.02, 0.06),
        name="Roof conductivity _InsulationEX_Roof_.01",
    ))

    # Roof thickness _InsulationEX_Roof_.01
    #   writes 1 Material object, field "Thickness"
    roof_thickness_insulationex_sel = FieldSelector(
        class_name="Material",
        object_name="_InsulationEX_Roof_.01",
        field_name="Thickness",
    )
    parameters.append(Parameter(
        selector=roof_thickness_insulationex_sel,
        value_descriptor=RangeParameter(0.08, 0.2),
        name="Roof thickness _InsulationEX_Roof_.01",
    ))

    # WindowShadingControl Setpoint 2
    #   writes every WindowShadingControl object, field "Setpoint 2"
    windowshadingcontrol_setpoin_sel = FieldSelector(
        class_name="WindowShadingControl",
        object_name="*",
        field_name="Setpoint 2",
    )
    parameters.append(Parameter(
        selector=windowshadingcontrol_setpoin_sel,
        value_descriptor=RangeParameter(60, 180),
        name="WindowShadingControl Setpoint 2",
    ))

    # WindowShadingControl Setpoint
    #   writes every WindowShadingControl object, field "Setpoint"
    windowshadingcontrol_setpoin_2_sel = FieldSelector(
        class_name="WindowShadingControl",
        object_name="*",
        field_name="Setpoint",
    )
    parameters.append(Parameter(
        selector=windowshadingcontrol_setpoin_2_sel,
        value_descriptor=RangeParameter(12, 36),
        name="WindowShadingControl Setpoint",
    ))

    # Windows construction
    #   writes 4 FenestrationSurface:Detailed objects, field "Construction Name"
    #   The column holds the option itself; problem.json numbered the options:
    #     1 = Sgl Clr 6mm - 1001, 2 = Trp LoE (e2=e5=.1) Clr 3mm/13mm Arg - 1002,
    #     3 = Dbl LoE (e2=.1) Clr 6mm/13mm Arg - 1003, 4 = Dbl Clr 3mm/6mm Air,
    #     5 = Dbl Clr 3mm/13mm Arg, 6 = Dbl Clr 3mm/13mm Air, 7 = Dbl Clr 6mm/6mm Air,
    #     8 = Dbl Clr 6mm/13mm Air, 9 = Dbl Clr 6mm/13mm Arg
    windows_construction_sel = MultiSelector.from_targets(
        [
            "Block1:OfficeXSWX1f_Wall_5_0_0_0_0_0_Win", "Block1:OfficeXSEX1f_Wall_5_0_0_0_0_0_Win",
            "Block1:OfficeXNWX1f_Wall_3_0_0_0_0_0_Win", "Block1:OfficeXNEX1f_Wall_3_0_0_0_0_0_Win",
        ],
        class_name="FenestrationSurface:Detailed", field_name="Construction Name",
    )
    windows_construction_options = CategoryParameter([
        "Sgl Clr 6mm - 1001", "Trp LoE (e2=e5=.1) Clr 3mm/13mm Arg - 1002",
        "Dbl LoE (e2=.1) Clr 6mm/13mm Arg - 1003", "Dbl Clr 3mm/6mm Air", "Dbl Clr 3mm/13mm Arg",
        "Dbl Clr 3mm/13mm Air", "Dbl Clr 6mm/6mm Air", "Dbl Clr 6mm/13mm Air", "Dbl Clr 6mm/13mm Arg",
    ])
    parameters.append(Parameter(
        selector=windows_construction_sel,
        value_descriptor=windows_construction_options,
        name="Windows construction",
    ))

    # Daylighting:Controls Lighting Control Type
    #   writes every Daylighting:Controls object, field "Lighting Control Type"
    #   The column holds the option itself; problem.json numbered the options:
    #     1 = Continuous, 2 = Stepped, 3 = ContinuousOff
    daylighting_controls_lightin_sel = FieldSelector(
        class_name="Daylighting:Controls",
        object_name="*",
        field_name="Lighting Control Type",
    )
    daylighting_controls_lightin_options = CategoryParameter([
        "Continuous", "Stepped", "ContinuousOff",
    ])
    parameters.append(Parameter(
        selector=daylighting_controls_lightin_sel,
        value_descriptor=daylighting_controls_lightin_options,
        name="Daylighting:Controls Lighting Control Type",
    ))

    # Daylighting:Controls Maximum Allowable Discomfort Glare Index
    #   writes every Daylighting:Controls object, field "Maximum Allowable Discomfort Glare Index"
    daylighting_controls_maximum_sel = FieldSelector(
        class_name="Daylighting:Controls",
        object_name="*",
        field_name="Maximum Allowable Discomfort Glare Index",
    )
    parameters.append(Parameter(
        selector=daylighting_controls_maximum_sel,
        value_descriptor=RangeParameter(11, 33),
        name="Daylighting:Controls Maximum Allowable Discomfort Glare Index",
    ))

    # Daylighting:Controls Minimum Input Power Fraction for Continuous or ContinuousOff Dimming Control
    #   writes every Daylighting:Controls object, field "Minimum Input Power Fraction for Continuous or
    #     ContinuousOff Dimming Control"
    daylighting_controls_minimum_sel = FieldSelector(
        class_name="Daylighting:Controls",
        object_name="*",
        field_name="Minimum Input Power Fraction for Continuous or ContinuousOff Dimming Control",
    )
    parameters.append(Parameter(
        selector=daylighting_controls_minimum_sel,
        value_descriptor=RangeParameter(0.05, 0.15),
        name="Daylighting:Controls Minimum Input Power Fraction for Continuous or ContinuousOff Dimming Control",
    ))

    # Daylighting:Controls Minimum Light Output Fraction for Continuous or ContinuousOff Dimming Control
    #   writes every Daylighting:Controls object, field "Minimum Light Output Fraction for Continuous or
    #     ContinuousOff Dimming Control"
    daylighting_controls_minimum_2_sel = FieldSelector(
        class_name="Daylighting:Controls",
        object_name="*",
        field_name="Minimum Light Output Fraction for Continuous or ContinuousOff Dimming Control",
    )
    parameters.append(Parameter(
        selector=daylighting_controls_minimum_2_sel,
        value_descriptor=RangeParameter(0.05, 0.15),
        name="Daylighting:Controls Minimum Light Output Fraction for Continuous or ContinuousOff Dimming Control",
    ))

    # People Floor Area per Person
    #   writes every People object, field "Floor Area per Person"
    people_floor_area_per_person_sel = FieldSelector(
        class_name="People",
        object_name="*",
        field_name="Floor Area per Person",
    )
    parameters.append(Parameter(
        selector=people_floor_area_per_person_sel,
        value_descriptor=RangeParameter(2, 10),
        name="People Floor Area per Person",
    ))

    # Lights Watts per Zone Floor Area
    #   writes every Lights object, field "Watts per Zone Floor Area"
    lights_watts_per_zone_floor_sel = FieldSelector(
        class_name="Lights",
        object_name="*",
        field_name="Watts per Zone Floor Area",
    )
    parameters.append(Parameter(
        selector=lights_watts_per_zone_floor_sel,
        value_descriptor=RangeParameter(3.8, 12),
        name="Lights Watts per Zone Floor Area",
    ))

    # ZoneVentilation:DesignFlowRate Air Changes per Hour
    #   writes every ZoneVentilation:DesignFlowRate object, field "Air Changes per Hour"
    zoneventilation_designflowra_sel = FieldSelector(
        class_name="ZoneVentilation:DesignFlowRate",
        object_name="*",
        field_name="Air Changes per Hour",
    )
    parameters.append(Parameter(
        selector=zoneventilation_designflowra_sel,
        value_descriptor=RangeParameter(0.5, 5),
        name="ZoneVentilation:DesignFlowRate Air Changes per Hour",
    ))

    # ZoneInfiltration:DesignFlowRate Air Changes per Hour
    #   writes every ZoneInfiltration:DesignFlowRate object, field "Air Changes per Hour"
    zoneinfiltration_designflowr_sel = FieldSelector(
        class_name="ZoneInfiltration:DesignFlowRate",
        object_name="*",
        field_name="Air Changes per Hour",
    )
    parameters.append(Parameter(
        selector=zoneinfiltration_designflowr_sel,
        value_descriptor=RangeParameter(0.05, 0.6),
        name="ZoneInfiltration:DesignFlowRate Air Changes per Hour",
    ))

    # Objectives: meters, summed over the run period, in joules.
    # A plain name is minimised; MeterReader(name, direction="max") maximises.
    objectives = [
        "Electricity:Facility",
        "DistrictCooling:Facility",
        "DistrictHeating:Facility",
    ]
    problem = Problem(parameters, objectives)

    # EnergyPlus writes every Output:Variable the model asks for into its results database, and a detailed model
    # asks for hundreds. The objectives are meters, which the evaluator requests by itself, so none of those
    # variables is needed: they are removed from the copy that is simulated (idf itself is left as it is).
    # An objective that reads a variable, e.g. VariableReader, makes the evaluator request that variable itself.
    sim_idf = idf.copy()
    sim_idf.remove(sim_idf.by_class("Output:Variable"))
    evaluator = EnergyPlusEvaluator(
        problem, sim_idf, epw_file,
        out_dir="/tmp/bdopt_runs",  # run folders on the container's own disk: much faster than a shared folder
        err_dir="outputdir",        # a run that fails is kept here, with EnergyPlus' error file
        processes=2,                # EnergyPlus runs in parallel
    )

    samples = lhs(problem, 20)  # 20 Latin hypercube samples: a row per design, a column per parameter
    # lhs(problem, 20, seed=1) gives the same samples every time, and runs already done are not repeated (the cache lives in /tmp/bdopt_runs, so until the container is recreated).
```

</details>

Here is the list of the surrogate model in the bdopt package.

['AdaBoostSurrogate',
'AutoSurrogate',
'BaggingSurrogate',
'DecisionTreeSurrogate',
'ELMSurrogate',
'ExtraTreesSurrogate',
'GPSurrogate',
'GradientBoostingSurrogate',
'HistGradientBoostingSurrogate',
'KNNSurrogate',
'KernelRidgeSurrogate',
'LassoPolynomialSurrogate',
'LightGBMSurrogate',
'MLPSurrogate',
'PCESurrogate',
'PolynomialSurrogate',
'RBFSurrogate',
'RandomForestSurrogate',
'SURROGATES',
'SVRSurrogate',
'StackingSurrogate',
'Surrogate',
'UniversalKrigingSurrogate',
'XGBoostSurrogate',
'_TORCH',
'__all__',
'__builtins__',
'__cached__',
'__doc__',
'__file__',
'__getattr__',
'__loader__',
'__name__',
'__package__',
'__path__',
'__spec__',
'_torch_class',
'base',
'make_surrogate',
'metrics',
'regression_metrics',
'sklearn_models']

The use of the adaptive Sampling for the medium problem give us better simulation than only the LHS sampling

After talking with the teacher he told me the parameters were good (except for the insulation conductivity as it should be define by the material and not by us).

# Talk with the Teacher:

For the end of the design part we talk with the Teacher.
He gaves us a list of modifcation to do on our design problem by checking if the correlation output was good.

First point was one I wanted to modify it is the conductivity material (we should not change it) and use only existing material and thickness (that should go up to 0.45).

Shading range in W is too weak and should be around 60-900W/m²\
Order the windows type construction or do a other methods\
Daylight parameters should be the one in the classes\
View a better correlation between People Density and Heating\
Better understand the Zone Ventilation/Infiltration and heating correlation\
See better the IDF Opti and the objective correlation\

See if the EPW File should be modify for Paris.\
For the moment I have done:

- The Thickness of the material (and removed the conductivity)
- The Shading range
- Daylight parameters of the class

<details>
<summary>Updated Problem design </summary>
```

    # Define the problem: what to vary (parameters), what to improve (objectives), how EnergyPlus is run.
    # Written by the platform from the problem you defined; change it as you like.
    # It needs two names from the cell above: idf (the model, bdopt.load_idf) and epw_file (the weather file).
    # Every selector is checked against the model when the evaluator is created, with suggestions for a typo.
    from bdopt import (
        CategoryParameter, EnergyPlusEvaluator, FieldSelector, Parameter, Problem, RangeParameter,
    )
    from bdopt.sampling import lhs

    # 12 parameters = 12 columns of `samples`, however many objects each one writes.

    parameters = []

    # External walls thickness _InsulationEX_.01

    # writes 1 Material object, field "Thickness"

    external*walls_thickness_ins_sel = FieldSelector(
    class_name="Material",
    object_name="\_InsulationEX*.01",
    field*name="Thickness",
    )
    parameters.append(Parameter(
    selector=external_walls_thickness_ins_sel,
    value_descriptor=RangeParameter(0.05, 0.5),
    name="External walls thickness \_InsulationEX*.01",
    ))

    # Roof thickness _InsulationEX_Roof_.01

    # writes 1 Material object, field "Thickness"

    roof*thickness_insulationex_sel = FieldSelector(
    class_name="Material",
    object_name="\_InsulationEX_Roof*.01",
    field*name="Thickness",
    )
    parameters.append(Parameter(
    selector=roof_thickness_insulationex_sel,
    value_descriptor=RangeParameter(0.08, 0.5),
    name="Roof thickness \_InsulationEX_Roof*.01",
    ))

    # Windows construction

    # writes 4 FenestrationSurface:Detailed objects, field "Construction Name"

    # The column holds the option itself; problem.json numbered the options:

    # 1 = Sgl Clr 6mm - 1001, 2 = Trp LoE (e2=e5=.1) Clr 3mm/13mm Arg - 1002,

    # 3 = Dbl LoE (e2=.1) Clr 6mm/13mm Arg - 1003, 4 = Dbl Clr 3mm/13mm Arg,

    # 5 = Dbl Clr 3mm/13mm Air, 6 = Dbl Clr 3mm/6mm Air, 7 = Dbl Clr 6mm/6mm Air,

    # 8 = Dbl Clr 6mm/13mm Air, 9 = Dbl Clr 6mm/13mm Arg

    windows_construction_sel = MultiSelector.from_targets(
    [
    "Block1:OfficeXSWX1f_Wall_5_0_0_0_0_0_Win", "Block1:OfficeXSEX1f_Wall_5_0_0_0_0_0_Win",
    "Block1:OfficeXNWX1f_Wall_3_0_0_0_0_0_Win", "Block1:OfficeXNEX1f_Wall_3_0_0_0_0_0_Win",
    ],
    class_name="FenestrationSurface:Detailed", field_name="Construction Name",
    )
    windows_construction_options = CategoryParameter([
    "Sgl Clr 6mm - 1001", "Trp LoE (e2=e5=.1) Clr 3mm/13mm Arg - 1002",
    "Dbl LoE (e2=.1) Clr 6mm/13mm Arg - 1003", "Dbl Clr 3mm/13mm Arg", "Dbl Clr 3mm/13mm Air",
    "Dbl Clr 3mm/6mm Air", "Dbl Clr 6mm/6mm Air", "Dbl Clr 6mm/13mm Air", "Dbl Clr 6mm/13mm Arg",
    ])
    parameters.append(Parameter(
    selector=windows_construction_sel,
    value_descriptor=windows_construction_options,
    name="Windows construction",
    ))

    # WindowShadingControl Setpoint 2

    # writes every WindowShadingControl object, field "Setpoint 2"

    windowshadingcontrol_setpoin_sel = FieldSelector(
    class_name="WindowShadingControl",
    object_name="\*",
    field_name="Setpoint 2",
    )
    parameters.append(Parameter(
    selector=windowshadingcontrol_setpoin_sel,
    value_descriptor=RangeParameter(60, 950),
    name="WindowShadingControl Setpoint 2",
    ))

    # WindowShadingControl Setpoint

    # writes every WindowShadingControl object, field "Setpoint"

    windowshadingcontrol_setpoin_2_sel = FieldSelector(
    class_name="WindowShadingControl",
    object_name="\*",
    field_name="Setpoint",
    )
    parameters.append(Parameter(
    selector=windowshadingcontrol_setpoin_2_sel,
    value_descriptor=RangeParameter(12, 36),
    name="WindowShadingControl Setpoint",
    ))

    # Daylighting:Controls Lighting Control Type

    # writes every Daylighting:Controls object, field "Lighting Control Type"

    # The column holds the option itself; problem.json numbered the options:

    # 1 = Continuous, 2 = Stepped, 3 = ContinuousOff

    daylighting_controls_lightin_sel = FieldSelector(
    class_name="Daylighting:Controls",
    object_name="\*",
    field_name="Lighting Control Type",
    )
    daylighting_controls_lightin_options = CategoryParameter([
    "Continuous", "Stepped", "ContinuousOff",
    ])
    parameters.append(Parameter(
    selector=daylighting_controls_lightin_sel,
    value_descriptor=daylighting_controls_lightin_options,
    name="Daylighting:Controls Lighting Control Type",
    ))

    # People Floor Area per Person

    # writes every People object, field "Floor Area per Person"

    people_floor_area_per_person_sel = FieldSelector(
    class_name="People",
    object_name="\*",
    field_name="Floor Area per Person",
    )
    parameters.append(Parameter(
    selector=people_floor_area_per_person_sel,
    value_descriptor=RangeParameter(2, 10),
    name="People Floor Area per Person",
    ))

    # Lights Watts per Zone Floor Area

    # writes every Lights object, field "Watts per Zone Floor Area"

    lights_watts_per_zone_floor_sel = FieldSelector(
    class_name="Lights",
    object_name="\*",
    field_name="Watts per Zone Floor Area",
    )
    parameters.append(Parameter(
    selector=lights_watts_per_zone_floor_sel,
    value_descriptor=RangeParameter(3.8, 12),
    name="Lights Watts per Zone Floor Area",
    ))

    # ZoneVentilation:DesignFlowRate Air Changes per Hour

    # writes every ZoneVentilation:DesignFlowRate object, field "Air Changes per Hour"

    zoneventilation_designflowra_sel = FieldSelector(
    class_name="ZoneVentilation:DesignFlowRate",
    object_name="\*",
    field_name="Air Changes per Hour",
    )
    parameters.append(Parameter(
    selector=zoneventilation_designflowra_sel,
    value_descriptor=RangeParameter(0.5, 5),
    name="ZoneVentilation:DesignFlowRate Air Changes per Hour",
    ))

    # ZoneInfiltration:DesignFlowRate Air Changes per Hour

    # writes every ZoneInfiltration:DesignFlowRate object, field "Air Changes per Hour"

    zoneinfiltration_designflowr_sel = FieldSelector(
    class_name="ZoneInfiltration:DesignFlowRate",
    object_name="\*",
    field_name="Air Changes per Hour",
    )
    parameters.append(Parameter(
    selector=zoneinfiltration_designflowr_sel,
    value_descriptor=RangeParameter(0.05, 0.6),
    name="ZoneInfiltration:DesignFlowRate Air Changes per Hour",
    ))

    # Daylighting:Controls Daylighting Reference Point 1 Name

    # writes every Daylighting:Controls object, field "Daylighting Reference Point 1 Name"

    # The column holds the option itself; problem.json numbered the options:

    # 1 = Block1:OfficeXSWX1f Ref Point 1, 2 = Block1:OfficeXSEX1f Ref Point 1,

    # 3 = Block1:OfficeXNWX1f Ref Point 1, 4 = Block1:OfficeXNEX1f Ref Point 1,

    # 5 = Block1:CorridorX1f Ref Point 1

    daylighting_controls_dayligh_sel = FieldSelector(
    class_name="Daylighting:Controls",
    object_name="\*",
    field_name="Daylighting Reference Point 1 Name",
    )
    daylighting_controls_dayligh_options = CategoryParameter([
    "Block1:OfficeXSWX1f Ref Point 1", "Block1:OfficeXSEX1f Ref Point 1",
    "Block1:OfficeXNWX1f Ref Point 1", "Block1:OfficeXNEX1f Ref Point 1",
    "Block1:CorridorX1f Ref Point 1",
    ])
    parameters.append(Parameter(
    selector=daylighting_controls_dayligh_sel,
    value_descriptor=daylighting_controls_dayligh_options,
    name="Daylighting:Controls Daylighting Reference Point 1 Name",
    ))

    # Daylighting:Controls Fraction of Lights Controlled by Reference Point 1

    # writes every Daylighting:Controls object, field "Fraction of Lights Controlled by Reference

    # Point 1"

    daylighting_controls_fractio_sel = FieldSelector(
    class_name="Daylighting:Controls",
    object_name="\*",
    field_name="Fraction of Lights Controlled by Reference Point 1",
    )
    parameters.append(Parameter(
    selector=daylighting_controls_fractio_sel,
    value_descriptor=RangeParameter(0.5, 1),
    name="Daylighting:Controls Fraction of Lights Controlled by Reference Point 1",
    ))

    # Daylighting:Controls Illuminance Setpoint at Reference Point 1

    # writes every Daylighting:Controls object, field "Illuminance Setpoint at Reference Point 1"

    daylighting_controls_illumin_sel = FieldSelector(
    class_name="Daylighting:Controls",
    object_name="\*",
    field_name="Illuminance Setpoint at Reference Point 1",
    )
    parameters.append(Parameter(
    selector=daylighting_controls_illumin_sel,
    value_descriptor=RangeParameter(150, 900),
    name="Daylighting:Controls Illuminance Setpoint at Reference Point 1",
    ))

    # Objectives: meters, summed over the run period, in joules.

    # A plain name is minimised; MeterReader(name, direction="max") maximises.

    objectives = [
    "Electricity:Facility",
    "DistrictCooling:Facility",
    "DistrictHeating:Facility",
    ]
    problem = Problem(parameters, objectives)

    # EnergyPlus writes every Output:Variable the model asks for into its results database, and a detailed model

    # asks for hundreds. The objectives are meters, which the evaluator requests by itself, so none of those

    # variables is needed: they are removed from the copy that is simulated (idf itself is left as it is).

    # An objective that reads a variable, e.g. VariableReader, makes the evaluator request that variable itself.

    sim_idf = idf.copy()
    sim_idf.remove(sim_idf.by_class("Output:Variable"))
    evaluator = EnergyPlusEvaluator(
    problem, sim_idf, epw_file,
    out_dir="/tmp/bdopt_runs", # run folders on the container's own disk: much faster than a shared folder
    err_dir="outputdir", # a run that fails is kept here, with EnergyPlus' error file
    processes=2, # EnergyPlus runs in parallel
    )
```
</details>

I modify the heating and cooling period and values
The simulation take much longer and I get error on the surrogate simulation of Heating process.
The thing that is the most weird is the non correlation between Heating setpoint and the heating objective

For the Heating setpoint I got some treshhold that seems good. between 18 and 19 for the Heating is good but still doesnt correlate with the heating objective ?
I think that all of the correlation is distillated among all the parameters. 
 
