Functionality of the class members:
BC_Temperature provides a 3D temperature initial condition
BC_Pressure provides a 3D static pressure initial condition

BC_WaterVapour provides a 3D water vapour initial condition with Clausius-Clapeyron-
equation as function of temperature

BC_Radiation_multi_layer emissivity of water vapour as function of temperature describes the
absoptivity/emissivity of the humid air which changes the radiation in
any layer, Stefan-Boltzmann-law gives an new ajusted temperature
IC_CellStructure provides a 3D velocity initial condition
restoreOldNew_3D in iterations restoring old with new values
BC_rad/theta/phi provides boundary conditions at the outer sides of the computational space
Ice_Water_Saturation_Adjustment distribution of ice/water cloud/water vapour based on
water vapour saturation state ( temperature function )
residuumQuery_2D/3D residuum of the continuity eq., absolute error
solveRungeKutta_2D/3D_Atmosphere 4. ord. Runge-Kutta Scheme solving 1. ord ODE‘s
RHS_Atm right hand sides of transport eqs. ( partial, inhomogenious, non-linear DE‘s ),
heart of Runge-Kutta scheme
1. and 2. order derivatives in the undisturbed flow field and on mountains
BC_SolidGround inside mountains all properties are zero, computation runs through mountains
steadyQuery_2D/3D absolute error of any property
searchMinMax_3D min/max values with location information
run_MSL_data secondary results
Two_Category_Ice_Scheme precipitation module, COSMO, 18 parameterisation eqs. for
ice cloud, water cloud and water vapour and rain/snow
computePressure_2D/3D solution of Poisson eq. for pressure
paraview_vtk_radial/zonal/longal printing 2/3D results for ParaView