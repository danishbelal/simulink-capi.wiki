<!--- SPDX-License-Identifier: BSD-3-Clause-Clear -->
# Code Interface
Upon code generation, Simulink generates the following interface:

```C++
void Controller_initialize(RT_MODEL_Controller_T* const Controller_M,
                           ExternalInputs_Controller_T* Controller_U,
                           ExternalOutputs_Controller_T* Controller_Y);
```

```C++
void Controller_step(RT_MODEL_Controller_T* const Controller_M,
                     ExternalInputs_Controller_T* Controller_U,
                     ExternalOutputs_Controller_T* Controller_Y);
```
```C++
void Controller_terminate(RT_MODEL_Controller_T* const Controller_M);
```

The terminate function is often a no-op and its generation can be disabled.

All models will have a model-struct; in this case `RT_MODEL_Controller_T`.
It contains states, signals and possibly instance parameters.  In this case,
the model-struct is explicitly passed to the model-functions - Simulink calls
this scheme <i>reusable functions</i>.  The opposite is 
<i>non-reusable functions</i>.  In a non-reusable interface, the model-struct
is defined globally and the functions refer to this global variable. This makes
multi-instance models impossible, as they would all share the same states.