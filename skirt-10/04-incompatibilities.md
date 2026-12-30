# Incompatibilities

This chapter collects the incompatible changes in SKIRT 10, including those proposed by the other
SKIRT 10 design notes, which describe the reasons and the details.

## Affected features

### Full instrument

The `FullInstrument` is removed. It can be replaced by an `SEDInstrument` and a
`FrameInstrument` configured with the same line of sight. This allows streamlining the
code because each instrument now has a well-defined aperture (a `FullInstrument`'s
aperture was ambiguous).

The performance cost of handling two separate instruments is negligeable. SKIRT 10 groups the
instruments that share a line of sight, regardless of their order in the ski file, and sends
a single peel-off photon packet to each group, so the extinction along that line of sight is
calculated only once. For distant instruments, the distance does not matter, and the roll
angle matters only if one of the instruments records polarization. In a test with three lines
of sight, after replacing each `FullInstrument` by an `SEDInstrument` and a `FrameInstrument`,
SKIRT 10 is slightly faster than SKIRT 9, in whatever order the instruments are listed.

### Tree-based spatial grids

SKIRT 10's tree-based spatial grids are significantly reorganized to support an extended
feature set and improved performance. Unfortunately, this invalidates all existing ski
files that configure an octree or binary tree spatial grid. The [Tree-based spatial
grids](tree-based-spatial-grids/01-introduction.md) design note describes this in detail.

The upgraded ski files produce the same grids as before, with three exceptions. Grids loaded
from a recorded topology or constructed from a site list contain the same cells as before, but
SKIRT 9 numbered their cells depth-first, while SKIRT 10 numbers the cells of every tree grid
level by level. Per-cell data written by SKIRT 9 for such a grid thus does not match the cell
order of the SKIRT 10 grid. Grids with a `NestedDensityTreePolicy` that relies on different
level ranges in different regions cannot be reproduced, because the new policies have no levels
of their own (see the upgrade below). And grids for a material type with several medium
components, some of which offer an exact calculation of the mass in a box while others do not,
differ slightly: the new policies calculate the amount exactly for each component that offers
it, while the old policy sampled all components of that material type as soon as one of them
lacked this capability.

### Default instrument wavelength grid

The [Wavelength grid pool](wavelength-grid-pool/01-introduction.md) design note proposes a pool of
named wavelength grids that instruments and probes can reference, placed just before the
instrument system. The pool also designates the default grid, which replaces the
`defaultWavelengthGrid` property of the `InstrumentSystem`. This invalidates all ski files
that configure a default instrument wavelength grid, but the upgrade is mechanical: the grid
moves into the pool under a name, and the pool's `defaultGridName` property is set to that name.

The pool is offered only from the Regular user level on. At the Basic level, each instrument
and probe configures its own wavelength grid. Existing ski files at the Basic level keep
working after the upgrade, because SKIRT reads the pool from a ski file at any user level.

### Resonant scattering options

SKIRT offers a simulation mode and some options specifically intended for use by the
Lyman-alpha resonant scattering implemented by the `LyaNeutralHydrogenGasMix` material
mix. The more recently added `XRayIonicGasMix` material mix supports resonant scattering
for a range of hydrogen-like and helium-like ions, and honors those same options.
It is therefore appropriate to adjust the simulation mode and option names to reflect a
general resonant scattering context. While this invalidates all ski files configured with
either of the material mixes mentioned above, the upgrade is a trivial rename:

| Item | Before | After |
| --- | --- | --- |
| Simulation mode | `LyaExtinctionOnly` | `ResonanceExtinction` |
| Option block | `LyaOptions` | `ResonanceOptions` |
| Property of `MediumSystem` | `lyaOptions` | `resonanceOptions` |
| Property | `lyaAccelerationScheme` | `accelerationScheme` |
| Enumeration | `LyaAccelerationScheme` | `AccelerationScheme` |
| Property | `lyaAccelerationStrength` | `accelerationStrength` |

The related configuration setup messages refer to resonant line scattering accordingly.

### Imported temperature and metallicity

The [Medium state](medium-state/01-introduction.md) design note proposes that a material mix
requests the temperature and the metallicity like any other imported quantity, which affects
existing ski files, import files, and simulation results as follows:

- The properties `importMetallicity`, `importTemperature`, and `maxTemperature` are removed from
  all imported media and imported geometries.
- The properties `importVariableMixParams` and `materialMixFamily` are removed from all imported
  media. A material mix family is configured through the `materialMix` property, of which the
  base type changes for all imported media.
- The mass of a dust medium is no longer multiplied by an imported metallicity, nor discarded
  above a maximum temperature. The import files of dust media and imported geometries that used
  these options must be converted, so that they hold the mass to be used. The PTS command
  `convert_import_file` performs this conversion.
- For gas and electron media, the metallicity and temperature columns move behind the velocity
  and magnetic field columns, and every quantity requested by the material mix must be present
  in the import file. If the file header names the columns, SKIRT finds them by name, so that many
  existing files can be used unchanged (see the section on input file columns below). Other files
  can often be mapped with the `useColumns` property, or they can be converted with the same PTS
  command, which can also add a column with a constant value.
- Imported quantities other than a dust mix index are averaged over overlapping particles,
  where some used to be taken from the particle with the largest weight. This changes the
  results of simulations that import a `NonLTELineGasMix`, `SpinFlipHydrogenGasMix`,
  `DiffuseIonizedGasMix`, `FragmentDustMixDecorator`, or `XRayIonicGasMixFamily` medium from
  smoothed particles.
- Overlapping smoothed particles are weighted by their contribution to the density. The weights
  used to lack the normalization factor 1/h³ of the smoothing kernel, so that particles with a
  large smoothing length h counted too much. This changes the velocity, magnetic field,
  temperature, and metallicity of media imported from particles with different smoothing lengths.
- The dust mix index of the `SelectDustMixFamily` is taken from the overlapping particle that
  contributes most to the density, rather than from the one with the largest kernel value.
- With more than one property sample per cell, the samples of the magnetic field are weighted by
  density.
- The `indices` property of the `CustomStateProbe` is renamed to `variables`, and accepts names
  as well as indices. The metallicity and the temperature are the first custom state variables of
  a material mix that stores them, so that the indices of its other variables increase by one
  (`NonLTELineGasMix`) or two (`SpinFlipHydrogenGasMix` and `DiffuseIonizedGasMix`). In the output
  of a probe that selects all variables, the other columns shift by the same number, and the ski
  file upgrade logs a warning.

### Dust self-heating

The [Dust self-heating](dust-self-heating/01-introduction.md) design note proposes
changes to the calculation of dust emission and to the secondary emission iterations,
which affect existing ski files and simulation results as follows:

- The `maxFractionOfPrevious` property of `DustEmissionOptions` is removed, because it
  can hide large errors when the absorbed secondary luminosity is much larger than the
  absorbed primary luminosity. It is replaced by the new convergence criteria
  `maxLuminosityDeficit` and `maxSecondaryChange`, evaluated over
  `numConvergenceIterations` iterations. The properties `rebalanceSecondaryEmission`,
  `numAbsorptionRatioBins`, and `numHeatingRateBins` configure the new regional rebalance of the
  secondary radiation field, which is enabled by default.
- The luminosity absorbed by dust is accumulated from the dust opacity at each photon
  packet's exact wavelength, rather than calculated from the binned radiation field. This
  changes the results of all simulations with dust emission: typically by a few tenths of
  a percent for a radiation field wavelength grid with 50 bins, more for coarser grids,
  and by up to 10–15% in strongly self-absorbing models.
- The regional rebalance and the new convergence criteria change the number of
  iterations, and the results of models that did not converge, for all simulations that
  iterate over secondary emission.
- In simulations with merged primary and secondary emission iterations, the secondary
  radiation field is no longer discarded at the start of each iteration and before the
  final secondary emission. Dust self-heating is therefore taken into account in these
  simulations, which increases the dust emission of models that absorb a substantial part
  of their own dust emission.

### Convergence of dynamic medium state recipes

The `maxNotConvergedCells` property of the dynamic medium state recipes (`DynamicStateRecipe`, and thus the
`ClearDensityRecipe` and the `LinearDustDestructionRecipe`), the number of cells allowed to not converge, is replaced
by `maxFractionNotConvergedCells`, the fraction of the number of cells in the spatial grid allowed to not converge
(from 0 to 1, with default 0). With [Dynamic grid refinement](dynamic-grid-refinement/01-introduction.md), the number
of cells grows during the run, so that no fixed count suits a grid whose final resolution is not known in advance,
while a fraction grows with the grid. The new name matches the corresponding properties of the `NonLTELineGasMix` and
the `DiffuseIonizedGasMix`, which also hold a fraction of the number of cells.

A ski file with the default value 0 is upgraded exactly. A nonzero count cannot be converted automatically, because
the number of cells is in general not known from the ski file (for a tree grid, only once the grid has been built),
so it must be replaced by hand by the count divided by the number of cells. With such an equivalent fraction, the
results for a fixed grid do not change.

### Abundances of the X-ray atomic gas mix

The `abundancies` property of the `XRayAtomicGasMix` is renamed to `abundances`, which corrects its spelling and
matches the corresponding property of the `XRayIonicGasMix`. Ski files written by SKIRT or MakeUp list every property
of an item, including an empty abundance list that selects the default abundances, so this invalidates all such ski
files with an `XRayAtomicGasMix`. The upgrade is a trivial rename.

### Options of the diffuse ionized gas mix

Several properties of the `DiffuseIonizedGasMix` are replaced or removed, which invalidates all ski files with this
material mix:

- The `maxChangeInIonization` property, a relative tolerance for both the temperature and the logarithm of the
  ionization parameter U, is replaced by `maxChangeInTemperature`, which is still a relative tolerance, and
  `maxChangeInLogU`, a tolerance in dex. A given change in dex corresponds to the same relative change of U for every
  value of U, while the old tolerance was stricter for a value of log U closer to zero.
- The `reemissionFraction` property is replaced by the Boolean property `includeDiffuseReemission`, because values
  other than 0 and 1 have no physical meaning.
- The `transitionBlendWidth` property is removed. Its default value of 0.3 is now fixed, because it belongs to the
  tables that are being blended.
- The `lineLuminosityFloor` property, which suppressed faint lines, is removed.
- The `useCloudyOpacity` property has an effect only if `useCloudyTemperature` is enabled, because the tabulated
  opacity corresponds to the tabulated temperature.

In addition, the results or the input files change as follows:

- The convergence criterion for the total ionized hydrogen, `maxChangeInGlobalIonizedH`, applies to the mean change
  over three iterations rather than to the change in a single iteration, so that it is less sensitive to noise. As a
  result, the number of iterations can change, and a simulation can converge after three iterations at the earliest.
- With `includeExtendedLines` turned off, the 26 built-in lines are calculated in the same way as with this option
  turned on. This changes their luminosities, typically by less than 10%, and the helium lines are no longer zero.
- The temperature is imported only if `useCloudyTemperature` is turned off. Otherwise, the imported temperature had
  no effect on the results, because it was replaced by the tabulated temperature in the first iteration.

### Input file columns

SKIRT 10 matches the columns of a user-provided column text file by name if the file header names
each column that SKIRT expects, and otherwise takes them in the order of the file, as before. This
applies to all column text files except resources, unless the `useColumns` property specifies the
columns. Upper and lower case are equivalent, as are spaces, underscores, and hyphens, and a few
short names such as `vx` or `T` are accepted. The names expected for each file are listed in the log.

Most existing files are read as before. The exceptions are:

- A file that names all expected columns, but not in the expected positions, is now read by name.
- A file that is read in the order of its columns, while the name of a column matches another
  expected column, now causes a fatal error.

A file without column information is still read in the expected order, assuming the default units,
but this now causes a warning if at least one of the columns has a unit.

### Order of the values in input files

Some input must list its values in a given order. SKIRT 9 did not verify this in the following
cases, and usually produced meaningless results without a message. SKIRT 10 reports a fatal error:

- The wavelengths in a tabulated SED, wavelength distribution, or dust mix, and the grain sizes in a
  tabulated size distribution, whether listed in a file or in the ski file, must be in increasing or
  decreasing order. For grain sizes, SKIRT 9 supported only increasing order.
- The grid points for each axis of a user-provided stored table must be in increasing order. This
  concerns the `FileSSPSEDFamily`, the `FileIndexedSEDFamily`, the `FilePolarizedPointSource`, and the
  custom tables of the `SpheroidalSilicateGrainComposition` and `SpheroidalGraphiteGrainComposition`.
- The file with initial level populations for the `NonLTELineGasMix` must have a row for each spatial
  cell, in the order of the cells. The cell index in the first column, which SKIRT 9 ignored, must
  match the row.

### Binary column format

Support for the `scol` format, a less-frequently-used SKIRT-specific binary alternative to regular
text column files, is removed. The text column file bundles proposed in the
[HDF5 input](hdf5-input/01-introduction.md) design note accomplish the same goals, compact storage
and fast reading, with an industry-standard file format. SKIRT 10 reports a fatal error for an input
file with the `.scol` extension.

Existing `.scol` files must be converted, either to a text column file bundle in an HDF5 file or to
a regular text column file, and the ski file must refer to the result. PTS offers a command that
converts a `.scol` file to a bundle, built on its existing functions for reading `.scol` files. By
default, the bundle is named for the file with the `.scol` extension replaced by `.txt`. A second
PTS command converts a bundle to the corresponding regular file, so that the two commands together
convert a `.scol` file to a text column file.

The removal affects:

- SKIRT: the `StoredColumns` class and the `.scol` branch of `TextInFile`;
- PTS: the `convert_text_to_stored_columns` command, which is removed, while the functions for
  reading the format are kept for the conversion;

### Data parallelization

The command line option `-d` is removed, including the related help information and error message,
as it is no longer relevant. This option was deprecated during the transition to SKIRT 9 because
photon packets can change wavelength during their lifetime. As a result, packets can cross both the
spectral and spatial domains almost at random, and it is no longer feasible to split the large data
structures across processes. For the foreseeable future, SKIRT 10 will continue to always duplicate
all data to all MPI processes.

## PTS automated ski file upgrade

The PTS function/command that upgrades ski files to the most recent version is extended
to perform the transformations corresponding to the changes in SKIRT 10 described above:

- Replace each `FullInstrument` by an `SEDInstrument` (without an aperture) followed by a
  `FrameInstrument`, both with the same name and line of sight, and each with a copy of any
  instrument-specific wavelength grid.

- Replace `FileTreeSpatialGrid` by `OctTreeSpatialGrid` with the `TopologyTreePolicy`
  policy and a very wide `minLevel`..`maxLevel` range (0 to 99, the largest allowed value).
  Because `FileTreeSpatialGrid` reads the tree type from file, this upgrade will be incorrect
  for a binary tree. In that case, the `TopologyTreePolicy` reports an error during setup
  asking for a `BinTreeSpatialGrid`, and the user changes the grid type by hand.

- Replace `PolicyTreeSpatialGrid` by `OctTreeSpatialGrid` or `BinTreeSpatialGrid`
  depending on the configured tree type, move the `minLevel` and `maxLevel` properties from the
  policy to the grid, and replace the configured policy (a `DensityTreePolicy` if the grid has
  no policy element) as follows:

  - `DensityTreePolicy` becomes one policy for each configured criterion: a
    `DensityTreePolicy` for each of `maxDustFraction`, `maxElectronFraction`, and
    `maxGasFraction`, an `OpticalDepthTreePolicy` for `maxDustOpticalDepth`, and a
    `DispersionTreePolicy` for `maxDustDensityDispersion`, each with the corresponding
    `materialType`. Only the criteria that are enabled (nonzero, taking into account the old
    default values) and that apply to a material type present in the simulation are retained,
    because the new policies report an error for an absent material type, while the old policy
    ignored the corresponding criteria. A material type is present if the ski file has a
    material mix (or mix family) of that type, which is derived from the name of the mix. The
    new policies are listed in the order in which the old policy evaluated the criteria.

  - `NestedDensityTreePolicy` contributes the policies for its own criteria, as for a
    `DensityTreePolicy`, followed by those for the criteria of its inner policy, each wrapped in
    a `BoxTreePolicy` for the inner box, recursively for a nested inner policy. The grid gets the
    `minLevel` of the outer policy and the largest of the `maxLevel` values (taking the default
    values into account). The other level ranges are lost, and the outer criteria now also apply
    inside the box, while the old policy used only the inner criteria there.

  - `SiteListTreePolicy` retains the same name and its `numExtraLevels` property; without a file
    name, it uses the sites offered by the media as before.

- Move the `defaultWavelengthGrid` of the `InstrumentSystem`, if present, into a new
  `WavelengthGridPool` placed just before the instrument system, as a named grid called
  `default`, and set the pool's `defaultGridName` property to `default`.

- Rename the Lyman-alpha simulation mode, option block, and options as listed above,
  including the `lyaOptions` property of the `MediumSystem`.

- Remove the `importMetallicity`, `importTemperature`, and `maxTemperature` properties from all
  imported media and imported geometries. For each medium and geometry whose import file must be
  converted, log a warning with the PTS command that performs the conversion. If the mass or density
  used to be adjusted for the metallicity or the temperature, also change the `filename` property to
  the name of the converted file, so that SKIRT reports a missing file until the import file has been
  converted.

- Rename the `indices` property of the `CustomStateProbe` to `variables`, and adjust the indices
  and index ranges in its value to the new numbering. If the media need a different adjustment, log
  a warning and leave the property in place, so that SKIRT rejects the ski file until the property
  has been replaced by hand.

- For each imported medium, remove the `importVariableMixParams` property, rename a
  `materialMixFamily` element to `materialMix`, and adjust the base type of the `materialMix`
  element.

- Remove the `maxFractionOfPrevious` property from `DustEmissionOptions`. The new dust
  emission convergence and rebalance properties receive their default values.

- Rename the `maxNotConvergedCells` property of the dynamic medium state recipes to
  `maxFractionNotConvergedCells` if its value is zero. A nonzero count is left in place and
  reported, so that SKIRT rejects the ski file until the count has been replaced by a fraction
  by hand.

- Rename the `abundancies` property of the `XRayAtomicGasMix` to `abundances`.

- Replace or remove the properties of the `DiffuseIonizedGasMix` as listed above. The tolerance
  `maxChangeInLogU` is three times the value of `maxChangeInIonization`, which is equivalent for
  log U = −3, and which converts the old default values to the new ones. If a value is no longer
  supported, such as a reemission fraction between 0 and 1, log a warning that the results will
  change.
