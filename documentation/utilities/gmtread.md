# gmtread

```julia
gmtread(fname::String; kwargs...)
```

Read GMT object from file. The object is one of "grid" or "grd", "image" or "img",
"data" or "table", "cmap" or "cpt" and "ps" (for postscript), and OGR formats (shp, kml, json, gpkg).
Use a type specificatin to force a certain reading path (e.g. `grd=true` to read grids) or take
the chance of letting the data type be guessed via the file extension. Known extensions are:

- Grids:      .grd, .jp2 .nc
- Images:     .jpg, .jp2 .png, .tif, .tiff, .bmp, .webp
- Datasets:   .dat, .txt, .csv, .isf
- Datasets:   .arrow .arrows .shp .kml .kmz .json .gmt .feather .fgb .gpkg .geojson .gpx .gml .ipc .parquet .sqlite (or *.ext.zip)
- CPT:        .cpt
- PostScript: .ps, .eps
- Seismograms: .sac (SAC), .mseed .miniseed .msd (miniSEED 2.4), each optionally followed by .gz or .zip

Seismograms are described in full in [Reading seismograms](#reading-seismograms-sac-and-miniseed) below.

Parameters
----------

Specify data type (with *type*=true, e.g. `img=true`). Choose among:
- `grd | grid`: Load a grid

- `img | image`: Load a image.

- `cpt | cmap`: Load a GMT color palette.

- `data | dataset | table`: Load a dataset (a table of numbers).

- `ogr`: Load a dataset via GDAL OGR (a table of numbers). Many things can happen here.

- `ps`: Load a PostScript file

- `sac`: Load a SAC seismogram (or a `.gz` of one, or all the SAC files in a `.zip`), whatever the file name.

- `mseed | miniseed`: Load a miniSEED file (or a `.gz` of one, or all the miniSEED files in a `.zip`),
  whatever the file name.

- `gdal`: Force reading the file via GDAL. Should only be used to read grids.

- `varname`: When netCDF files have more than one 2D (or higher) variables use `varname` to pick
  the wished variable. e.g. `varname=:slp` to read the variable named 'slp'. This option defaults
  data type to 'grid'.This option can be used both with and without the `gdal` option. Former case
  uses GMT lib to read the cube and outputs and 3D array in column major order, later case
  (the one with `gdal`) uses GDAL to read the cube and outputs and 3D array in row major order.
  Remember that the ``layout`` member of the GMTgrid type informs about memory layout.

- `inrows`: Select specific data rows to be read. Valid args include ranges or a string with an hard core GMT -q option.

- `nodata`: When reading table data via GMT (but not GDAL), this option allows user-coded missing data values
  to be translated to NaN values. By default examine all input columns after the first two. Use the +c modifier
  to override the starting column used for the examinations. _e.g._ `nodata=-99999+c1` to replace all -99999 values
  in second column with NaNs.

- `stride`: When reading table data via GMT (but not GDAL), this option allows subsampling the data.
  Provide a number to be used as stride for the rows. A `stride=2` will read every other row.

- `layer`| `layers` | `band` | `bands`: When files are multiband or nc files with 3D or 4D arrays,
  we access them via these keywords. `layer=4` reads the fourth layer (or band) of the file.
  But the file can be a grid or an image. If it is a grid, layer can be a scalar (to read 3D arrays)
  or an array of two elements (to read a 4D array). This option should not be used with the `gdal` option.

  If file is an image `layer` can be a 1 or a 1x3 array (to read a RGB image). Not that in this later case
  bands do not need to be contiguous. A `band=[1,5,2]` composes an RGB out of those bands. See more at
  [Modifiers for COARDS-compliant netCDF files](https://docs.generic-mapping-tools.org/latest/reference/features.html#modifiers-for-cf)
  but note that we use **1 based** indexing here.

  Use ``layers=:all`` to read all levels of a 3D cube netCDF file.

- `R` | `region` | `limits`: A numeric vector (or a Tuple) or a string defining the region of interest.
  If numeric, it must have four elements: `[xmin, xmax, ymin, ymax]`.
  If string, it must be in the form `xmin/xmax/ymin/ymax`. Default is to read entire file extent.

  When reading remote files via the '@' mechanism, the region can be given in projected coordinates,
  provided that the `proj` option is also given and describing system used in `R`.

- `J` | `proj` | `projection`: When `region` is given in projected coordinates, this option must be
  provided, otherwise it is ignored. The syntax is the same as in all modules that use the `proj` option.

- `convert`: In case that both the `region` and `proj` options are used, this option (any value will do)
  can be used to request that the grid be converted to the new projection defined by `proj`.

\textinput{common_opts/opt_R}

\textinput{common_opts/opt_V}

\textinput{common_opts/opt_bi}

\textinput{common_opts/opt_f}

Reading seismograms (SAC and miniSEED)
--------------------------------------

`gmtread` reads the two file formats in which seismic waveforms are exchanged: **SAC** (Seismic Analysis
Code) and **miniSEED** (the data records of the SEED format, what FDSN data centres serve). Both are decoded
by GMT.jl's own pure-Julia readers; no external library or program is needed.

### Which files are read as seismograms

A file is read as a seismogram when any of these holds, checked in this order:

1. `sac=true` (SAC) or `mseed=true` / `miniseed=true` (miniSEED) is given. The file name is then ignored.
2. The name ends in `.sac` (SAC) or in `.mseed`, `.miniseed` or `.msd` (miniSEED), in any case (`.SAC`
   too), optionally followed by `.gz` or `.zip`: _e.g._ `x.sac`, `x.SAC.gz`, `x.mseed.zip`.
3. The extension identifies no other type `gmtread` knows (`ANMO.BHZ`, `x.ms`, `x.z`, no extension at all,
   a `.zip` with no format in its name) and the file's header is a seismogram header:
   - miniSEED 2.4: the record starts with a 6-character sequence number (digits, spaces or NULs), a data
     quality indicator `D`, `R`, `Q` or `M`, a space or NUL, and a start year between 1900 and 2100 with a
     day of year between 1 and 366 (in either byte order);
   - miniSEED 3: the record starts with `MS` followed by the version byte 3;
   - SAC: the header version `NVHDR` (header word 76) is 6 or 7 and the number of samples `NPTS` (word 79)
     is not negative, both read in the same byte order.

   miniSEED is tested first: its test looks at text bytes, while the SAC test reads two binary numbers that
   miniSEED sample data could match by chance. For a `.gz` the test is made on the uncompressed content;
   for a `.zip` the file is a seismogram archive if any of its members passes.

A file that is a seismogram but whose extension `gmtread` knows as something else (a SAC file saved as
`.dat`, say) must be read with `sac=true` or `mseed=true`.

### Compressed files and archives

- `.gz`: the file is uncompressed in memory and read as one seismogram file.
- `.zip`: every member that is a seismogram of the requested (or detected) format is read; members that are
  not (a README, instrument-response files, ...) are skipped. An archive with no such member is an error.
  This is the form in which FDSN data centres deliver SAC data (`format=sac.zip`).

### SAC

Binary SAC files are read in either byte order, header versions 6 and 7 (version 7 files also carry `delta`
and `b` in double precision at the end of the file, and those are the values used). Both evenly sampled
files (`LEVEN` true) and unevenly sampled ones (`LEVEN` false, the times are read from the file) are read.

- A single SAC file (plain or `.gz`) returns one `GMTdataset`; a `.zip` returns a `Vector{GMTdataset}`, one
  element per SAC file in it, in the alphabetical order of the members' names.
- The two columns are the sample time and the sample value. When the SAC reference time (`nzyear`, `nzjday`,
  `nzhour`, `nzmin`, `nzsec`, `nzmsec`) is defined, the time is absolute: seconds since 1970-01-01 UTC,
  flagged as a time column so that plots show calendar time. Otherwise it is the time in seconds relative to
  the reference, `b + k*delta`.
- The column names are `"time"` (absolute) or `"time(s)"` (relative) and the channel id.
- `header` holds the `NET.STA.LOC.CHA` id, built from `knetwk`, `kstnm`, `khole` and `kcmpnm`.
- `attrib` holds every DEFINED header variable (a value of -12345 means undefined in SAC, and those are left
  out), under its SAC name, as a string:
  - floats: `delta`, `depmin`, `depmax`, `scale`, `odelta`, `b`, `e`, `o`, `a`, `t0` ... `t9`, `f`,
    `resp0` ... `resp9`, `stla`, `stlo`, `stel`, `stdp`, `evla`, `evlo`, `evel`, `evdp`, `mag`,
    `user0` ... `user9`, `dist`, `az`, `baz`, `gcarc`, `depmen`, `cmpaz`, `cmpinc`, `xminimum`, `xmaximum`,
    `yminimum`, `ymaximum`, ...;
  - integers: `nzyear`, `nzjday`, `nzhour`, `nzmin`, `nzsec`, `nzmsec`, `nvhdr`, `norid`, `nevid`, `npts`,
    `nwfid`, `nxsize`, `nysize`, `leven`, `lpspol`, `lovrok`, `lcalda`, ...;
  - enumerated ones by NAME, not number: `iftype`, `idep`, `iztype`, `iinst`, `istreg`, `ievreg`, `ievtyp`,
    `iqual`, `isynth`, `imagtyp`, `imagsrc`, `ibody` (_e.g._ `"idep" => "IVEL"`, `"iftype" => "ITIME"`);
  - text: `kstnm`, `kevnm`, `khole`, `ko`, `ka`, `kt0` ... `kt9`, `kf`, `kuser0` ... `kuser2`, `kcmpnm`,
    `knetwk`, `kdatrd`, `kinst`.

  Plus, under friendlier names: `Network`, `Station`, `Location`, `Channel`, `SampleRate` (1/`delta`, for
  evenly sampled files), `StartTime` (when the time is absolute) and `File` (the file's name).

### miniSEED

miniSEED 2.4 (SEED data records) is read, in either byte order, with any record length, and with these data
encodings: Steim-1, Steim-2, 16- and 32-bit integers, 32- and 64-bit floats. Records without samples (log
records, ASCII encoding) are skipped. miniSEED 3 files are recognized and stop with the message
"miniSEED version 3 records are not supported.".

- The result is always a `Vector{GMTdataset}`, one element per CONTINUOUS trace, sorted by channel id and
  then by time: the records of a channel are joined in time order, and a gap or an overlap larger than half
  a sample, or a change of sample rate, starts a new trace. So a channel with gaps gives one trace per
  continuous piece. Records of one channel may be spread over several files of a `.zip`: they are joined
  just the same.
- Each trace has two columns, the sample time (seconds since 1970-01-01 UTC, flagged as a time column so that
  plots show calendar time) and the sample value (raw counts as stored: no instrument correction is applied).
  The column names are `"time"` and the channel id.
- `header` is the `NET.STA.LOC.CHA` id; `attrib` holds `Network`, `Station`, `Location`, `Channel`,
  `Quality` (the data quality indicator of the first record: `D`, `R`, `Q` or `M`), `SampleRate` (samples
  per second) and `StartTime` (the first sample's time, as a `DateTime` string).

Examples
--------

To read a nc called 'lixo.grd'

```julia
G = gmtread("lixo.grd");
```

to read a jpg image with the bands reversed

```julia
I = gmtread("image.jpg", band=[2,1,0]);
```

to read a zip comtressed shape file

```julia
I = gmtread("fileshapes.zip.shp");
```

to read remote dataset at 3 arc sec resolution with the region given in UTM and projection conversion

```julia
G = gmtread("@earth_relief_03s", R=[420000, 470000, 4510000, 4535000], J="+proj=utm +zone=33", convert=true);
```

to read seismograms: a miniSEED file, a SAC file, a `.zip` of SAC files as sent by an FDSN data centre,
and a SAC file whose name does not say so (forced with `sac=true`)

```julia
M = gmtread("IU.ANMO.00.BHZ.mseed");          # Vector{GMTdataset}, one per continuous trace
S = gmtread("IU.ANMO.00.BHZ.2025.210.232000.1.SAC");
S.attrib["stla"], S.attrib["stlo"]             # station latitude and longitude, from the SAC header
Z = gmtread("waveforms.sac.zip");             # every SAC file inside the zip
X = gmtread("ANMO_vertical.dat", sac=true);
```

See Also
--------

\myreflink{gmtwrite}, \myreflink{gdalread}