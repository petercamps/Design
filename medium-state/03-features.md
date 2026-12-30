# Features

Two of the five proposed changes are visible to users: the way quantities are imported for a
medium, and the names and kinds of the quantities. The other three are internal, and show only as
new possibilities for the authors of material mixes. The Implementation chapter describes them.

## Importing quantities

### Behavior

An imported medium imports every quantity that its material mix, or its material mix family,
requests. The temperature and the metallicity are requested like any other quantity, by the mixes
that need them. The properties `importMetallicity`, `importTemperature`, and `maxTemperature` are
removed from all imported media and from all imported geometries.

The `massFraction` property remains available for all imported media, whatever their material
type. The imported mass or density is multiplied by this fraction, as today.

The columns of an import file are, in this order:

1. the position and size, or the cell geometry, as defined by the type of snapshot;
2. the mass or the density;
3. the velocity, if `importVelocity` is enabled;
4. the magnetic field, if `importMagneticField` is enabled;
5. the quantities requested by the material mix or family, in the order it lists them.

The user no longer needs to know which combination of options a material mix expects. The log
lists the columns that are read, with their units, as it does today.

For a geometric medium nothing is imported, and a material mix uses its default values, set by
its own properties, as today. These defaults no longer apply to an imported medium: every
requested quantity must be present in the import file. Where no entity of a particle snapshot
covers a position, the requested quantities are zero there, as the imported temperature already
was; a mix that needs a minimum value, such as a temperature at least that of the cosmic
microwave background, imposes it itself.

### Material mix families

An imported medium has a single `materialMix` property, which accepts a material mix or a
material mix family. The `importVariableMixParams` option and the separate `materialMixFamily`
property are removed: configuring a family is what makes the material mix vary with position. For
example, a medium that was configured as

```xml
<ParticleMedium filename="dust.txt" importVariableMixParams="true" ...>
    <materialMixFamily type="MaterialMixFamily">
        <SelectDustMixFamily>
            ...
        </SelectDustMixFamily>
    </materialMixFamily>
</ParticleMedium>
```

becomes

```xml
<ParticleMedium filename="dust.txt" ...>
    <materialMix type="MaterialMixProvider">
        <SelectDustMixFamily>
            ...
        </SelectDustMixFamily>
    </materialMix>
</ParticleMedium>
```

The import file does not change. The list of choices for the material mix of an imported medium
includes the families, under the conditions that applied to the option. A geometric medium
accepts a material mix only, as today.

### Quantities requested by each material mix

The following table lists the proposed requests. The metallicity and the temperature come first,
in that order, so that an existing import file without velocity or magnetic field columns keeps
its column order, provided that it already holds all the listed quantities.

| Material mix or family | Imported quantities, in order |
| --- | --- |
| `ElectronMix` | temperature, only if thermal dispersion is included |
| `LyaNeutralHydrogenGasMix` | temperature |
| `SpinFlipAbsorptionMix` | temperature |
| `SpinFlipHydrogenGasMix` | metallicity, temperature, neutral hydrogen mass surface density |
| `NonLTELineGasMix` | temperature, number density of each collisional partner, turbulence velocity |
| `DiffuseIonizedGasMix` | metallicity, temperature (only if the tabulated temperature is not used) and, in per-cell abundance mode, the nine abundance ratios |
| `FragmentDustMixDecorator` | weight for each fragment |
| `SelectDustMixFamily` | dust mix index |
| `XRayIonicGasMixFamily` | temperature, abundance of each ion |

A mix whose need for a quantity depends on its configuration expresses this through its own
properties, as the `ElectronMix` does with `includeThermalDispersion` and the
`DiffuseIonizedGasMix` with its abundance mode. The author of a mix can use the same means to make
a quantity optional.

### Dust mass

The mass of a dust medium is the imported mass times `massFraction`. SKIRT no longer multiplies
the mass by an imported metallicity, and no longer discards the mass above a maximum temperature.
A user who derives the dust distribution from the gas of a hydrodynamical snapshot calculates the
dust mass, or the mass of the metals in sufficiently cold gas, before handing it to SKIRT.

For example, a dust medium that was configured as

```xml
<ParticleMedium filename="gas.txt" massFraction="0.3" importMetallicity="true"
                importTemperature="true" maxTemperature="8000 K" ...>
```

with columns for the position, the smoothing length, the gas mass, the metallicity, and the
temperature, becomes

```xml
<ParticleMedium filename="metals.txt" massFraction="0.3" ...>
```

with columns for the position, the smoothing length, and the mass of the metals, which is the gas
mass times the metallicity for the particles at or below 8000 K, and zero or absent for the
others.

The PTS command `convert_import_file` performs this conversion for an existing import file, given
the columns of the existing file and those of the converted file. For this example:

```text
pts convert_import_file gas.txt metals.txt "x,y,z,h,mass,Z,T" "x,y,z,h,mass*Z" --maxTemperature 8000
```

It multiplies the mass or density by the metallicity, sets it to zero for the entities above the
maximum temperature (SKIRT ignores smoothed particles with zero mass, so that this is equivalent to
removing them), and removes the two columns.

The same holds for an imported geometry, which is normalized to unit mass and has no mass
fraction. An import file for which neither the metallicity nor the temperature was imported does not
need to be converted.

### Existing import files for gas and electrons

An import file for a gas or electron medium that holds the velocity or the magnetic field has its
metallicity and temperature columns in a different position than the new order expects. If the
file header names each expected column, SKIRT 10 matches the columns by name, so that the file can
be used unchanged. If the header uses other names, the existing `useColumns` property can map the
columns without changing the file. Without column names, the columns must be reordered.

The `convert_import_file` command reorders the columns, and it can add a column with a constant
value for a quantity that used to have the default value of the material mix. For example, the
following commands move the temperature behind the velocity, and add a constant temperature:

```text
pts convert_import_file gas.txt gas10.txt "x,y,z,h,mass,T,vx,vy,vz" "x,y,z,h,mass,vx,vy,vz,T"
pts convert_import_file gas.txt gas10.txt "x,y,z,h,mass" "x,y,z,h,mass,T=1e4"
```

Any columns beyond the listed ones, such as other quantities requested by the material mix, are
copied behind the others. The command also replaces the column information in the header by the
names that SKIRT expects, with the units of the existing file, or with the default units if the file
has no column information. In the latter case, the names of any additional columns are unknown, and
the command omits the column information. The command converts regular column text files only: since
SKIRT 9 does not read HDF5 files, there are no bundles to be converted.

## Kinds of quantities

Each imported quantity, and each state variable, has a kind, declared by the material mix:

| Kind | Meaning | Examples |
| --- | --- | --- |
| intensive | a continuous quantity that does not depend on the amount of material | temperature, metallicity, velocity, abundance ratio, number density of a species |
| categorical | a label or an index, for which an average has no meaning | dust mix index |
| extensive | a quantity proportional to the amount of material | mass, number of particles, luminosity |

The kind determines how values are combined when an imported medium is evaluated:

| Kind | Overlapping entities at a position | Several samples in a spatial cell |
| --- | --- | --- |
| intensive | average, weighted by the contribution of each entity to the density | average, weighted by density |
| categorical | value of the entity contributing most to the density | value of the sample with the highest density |
| extensive | not supported for quantities requested by a mix | not supported for quantities requested by a mix |

The kinds apply to the quantities that a material mix requests. A material mix that needs an
extensive quantity requests the corresponding intensive quantity instead, such as an abundance
ratio or a number density.

Importing the mass or density of a medium keeps its own treatment, as today. The velocity, the
magnetic field, and all quantities requested by a material mix, including the temperature and the
metallicity, are intensive, except for the dust mix index of the `SelectDustMixFamily`, which is
categorical. The contribution of a smoothed particle to the density at a position is its mass
times the value of the smoothing kernel, divided by h³, with h the smoothing length of the
particle.

For a snapshot without overlapping entities, such as a cell-based or Voronoi snapshot, and with a
single property sample per cell, which is the default, the kind makes no difference.

The kind of a state variable also determines what happens to it when a spatial cell is
subdivided, as proposed in the
[Dynamic grid refinement](dynamic-grid-refinement/01-introduction.md) design note: intensive and
categorical variables are copied to the child cells, and extensive variables are divided among
them in proportion to their volume.

## Named state variables

A material mix can give a short name to each of its state variables. A name consists of letters,
digits, and underscores, and is unique among the variables of the mix. Two names are standard, so
that the rest of the code can find these quantities in any mix that stores them:

| Name | Quantity |
| --- | --- |
| `T` | the temperature of the material, in kelvin |
| `Z` | the metallicity of the material, as a mass fraction |

Other names are chosen by the mix. The `DiffuseIonizedGasMix`, for example, names its ionization
parameter `logU` and its neutral hydrogen fraction `x_HI`. Every custom variable of the
`DiffuseIonizedGasMix`, the `NonLTELineGasMix`, the `SpinFlipHydrogenGasMix`, and the
`FragmentDustMixDecorator` has a name, listed in the documentation of the mix.

Names serve wherever a user selects a state variable:

- The refinement criteria and conditions of the Dynamic grid refinement design note select a
  variable through their `variable` property.
- The `CustomStateProbe` selects variables through a `variables` property, which replaces its
  `indices` property. The value is a comma-separated list of names, indices, and index ranges; an
  empty list selects all variables, as today. For an array variable, the name selects all its
  elements, and an index selects a single element. The output describes an element by the
  description of the variable followed by the index of the element.

Selecting by name is more robust than selecting by index, because the indices depend on the
configuration of the mix, and they change with this proposal: the temperature and the metallicity
become custom state variables of the mixes that store them.

## Probes

- The `TemperatureProbe` and the `MetallicityProbe` produce the same output as today. They locate
  the temperature and the metallicity by name.
- The `CustomStateProbe` also lists the temperature and the metallicity, for the mixes that store
  them, and selects variables by name or by index, as described above.
- The `ImportedMediumTemperatureProbe` and the `ImportedMediumMetallicityProbe` produce output for
  the media whose material mix requests the corresponding quantity. They no longer produce output
  for dust media.
- The `ImportedMediumVelocityProbe` weighs the velocity by the imported density for all media. For
  a dust medium, it used to divide the density by the metallicity to recover the gas density.

## Incompatibilities

- The properties `importMetallicity`, `importTemperature`, and `maxTemperature` are removed from
  all imported media and imported geometries.
- The properties `importVariableMixParams` and `materialMixFamily` are removed from all imported
  media. A material mix family is configured through the `materialMix` property, of which the
  base type changes for all imported media.
- The dust mass is no longer derived from an imported metallicity and temperature. The import
  files of dust media and imported geometries that used these options must be converted.
- For gas and electron media, the metallicity and temperature columns move behind the velocity
  and magnetic field columns, and every quantity requested by the material mix must be present in
  the import file. Import files that hold a velocity or a magnetic field must be adjusted or mapped
  with `useColumns`, unless the file header names the columns, so that SKIRT 10 matches them by
  name. Import files that relied on the default temperature or metallicity of the mix must be
  adjusted. For smoothed particles, a constant column with the former default reproduces the
  previous state only where particles cover the sampled position of a cell; elsewhere, the quantity
  is now zero rather than the default.
- The quantities requested by the `NonLTELineGasMix`, the `SpinFlipHydrogenGasMix`, the
  `DiffuseIonizedGasMix`, and the `FragmentDustMixDecorator`, and the ion abundances of the
  `XRayIonicGasMixFamily`, are averaged over overlapping entities, where they used to be taken
  from the entity with the largest weight. This changes the results of simulations that import
  these media from smoothed particles.
- Overlapping smoothed particles are weighted by their contribution to the density. The weights
  used to lack the normalization factor 1/h³ of the smoothing kernel, so that particles with a
  large smoothing length h counted too much. This changes the velocity, magnetic field,
  temperature, and metallicity of media imported from particles with different smoothing lengths.
- The dust mix index of the `SelectDustMixFamily` is taken from the overlapping particle that
  contributes most to the density, rather than from the one with the largest kernel value.
- With more than one property sample per cell, a categorical quantity is no longer averaged, and
  the samples of the magnetic field are weighted by density.
- The `indices` property of the `CustomStateProbe` is renamed to `variables`. The metallicity and
  the temperature are the first custom state variables of a mix that stores them, so that the
  indices of its other variables increase by one (`NonLTELineGasMix`) or two
  (`SpinFlipHydrogenGasMix` and `DiffuseIonizedGasMix`). In the output of a probe that selects all
  variables, the other columns shift by the same number, and the ski file upgrade logs a warning.
- The `ImportedMediumTemperatureProbe` and the `ImportedMediumMetallicityProbe` no longer produce
  output for dust media.
- Material mixes maintained outside the SKIRT repository must be adapted to the changed
  interfaces, listed in the Implementation chapter.

The PTS ski file upgrade removes the three properties from all imported media and geometries. For
each imported medium, it removes the `importVariableMixParams` property, renames a
`materialMixFamily` element to `materialMix`, and adjusts the base type of the `materialMix`
element. It cannot convert import files, because the ski file does not specify their directory.
Instead, it logs a warning for each medium and geometry whose import file must be converted,
followed by the corresponding `convert_import_file` commands, which the user runs in the directory
of the import files. If the `useColumns` property was set, the upgrade cannot determine the order of
the columns in the file, so that the user must complete the command or adjust the property.

If the mass or density of a dust medium or an imported geometry used to be multiplied by a
metallicity or limited by a maximum temperature, SKIRT 10 could read the existing import file
without complaint, but would use the wrong mass. The upgrade therefore changes the `filename`
property to the name of the converted file, such as `gas_metals_below_8000K.txt` for `gas.txt`, so
that SKIRT reports a missing file until the import file has been converted.

For a gas or electron medium, the upgrade leaves the `filename` property unchanged, because the
conversion is not needed if the file header names each expected column. A medium or geometry for
which the expected columns do not change is not reported. Examples are a dust medium that imported
neither the metallicity nor the temperature, and a gas medium without velocity and magnetic field
whose mix requests the quantities it imported.

The upgrade also renames the property of each `CustomStateProbe`, and adjusts the indices and index
ranges in its value so that the probe selects the same variables as before. A probe uses the same
indices for all media. If the media need a different adjustment, for example for a fragmented dust
mix and a `NonLTELineGasMix`, the upgrade logs a warning and leaves the `indices` property in place,
so that SKIRT rejects the ski file until the property has been replaced by hand.
