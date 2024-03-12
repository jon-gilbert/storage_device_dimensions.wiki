# LibFile: sff-82XX.scad

2.5" disk drive dimensions per SFF-82XX as per 2024/02/01.
See [these SFF specifications](https://www.snia.org/technology-communities/sff/specifications?field_data_field_sff_doc_status=All&combine=sff-82&field_release_date_value_2%5Bvalue%5D%5Bdate%5D=&field_release_date_value%5Bvalue%5D%5Bdate%5D=&items_per_page=20)
for the full set of 2.5" drive dimension specifications.

To use, add the following lines to the beginning of your file:

    include <sff-82XX.scad>

## File Contents

1. [Section: SFF-8200](#section-sff-8200)
    - [`sff_8200_dimensions()`](#function-sff_8200_dimensions) – Synonym for sff\_8201\_dimensions()
    - [`sff_8200()`](#module-sff_8200) – Synonym for sff\_8201()

2. [Section: SFF-8201](#section-sff-8201)
    - [`sff_8201_dimensions()`](#function-sff_8201_dimensions) – return a list of dimensions for a 2.5" internally mounted disk drive
    - [`sff_8201()`](#module-sff_8201) – Model a 2.5" internal disk drive

3. [Section: SFF-8212](#section-sff-8212)
    - [`sff_8212_dimensions()`](#function-sff_8212_dimensions) – return a list of dimensions for the positioning of a 50-pin connector on a 2.5" disk drive
    - [`sff_8212()`](#module-sff_8212) – Model a 2.5" internal disk drive with a 50-pin connector

4. [Section: SFF-8222](#section-sff-8222)
    - [`sff_8222_dimensions()`](#function-sff_8222_dimensions) – return a list of dimensions for the positioning of a SCA-2 connector on a 2.5" disk drive
    - [`sff_8222()`](#module-sff_8222) – Model a 2.5" internal disk drive with a SCA-2 connector

5. [Section: SFF-8223](#section-sff-8223)
    - [`sff_8223_dimensions()`](#function-sff_8223_dimensions) – return a list of dimensions for the positioning of a serial attached connector on a 2.5" disk drive
    - [`sff_8223()`](#module-sff_8223) – Model a 2.5" internal disk drive with a serial attached connector

6. [Section: SFF-8248](#section-sff-8248)
    - [`sff_8248_dimensions()`](#function-sff_8248_dimensions) – return a list of dimensions for the positioning of a USB Micro-B port on a 2.5" disk drive
    - [`sff_8248()`](#module-sff_8248) – Model a 2.5" internal disk drive with a USB Micro-B port

7. [Section: SFF-8252](#section-sff-8252)
    - [`sff_8252_dimensions()`](#function-sff_8252_dimensions) – return a list of dimensions for the positioning of a SFF-8748 connector on a 2.5" disk drive
    - [`sff_8252()`](#module-sff_8252) – Model a 2.5" internal disk drive with a SFF-8748 connector


## Section: SFF-8200

2.5" disk drive dimensions per SFF-8200 rev 3.3 (2016/01/16).
Reference SFF-8200 dimensions from https://members.snia.org/document/dl/25850

The dimensions in SFF-8200 are wholesale replicated into SFF-8201. As SFF-8200
seems to be a broader, catch-all specification, callers are encouraged to use
the drive-specific SFF-8201 modules and functions, listed below.

### Function: sff\_8200\_dimensions()

**Synopsis:** Synonym for sff\_8201\_dimensions()

**Usage:** 

- A = sff_8201_dimensions();
- A = sff_8201_dimensions(<a1=19.06>, <a6=100.45>);

**Description:** 

Synonym for `sff_8201_dimensions()`

---

### Module: sff\_8200()

**Synopsis:** Synonym for sff\_8201()

**Usage:** 

- sff_8200();
- sff_8200(<a=undef,>, <anchor=CENTER>, <spin=0>, <orient=UP>);
- [PARENT] sff_8200();

**Description:** 

Synonym for `sff_8201()`

---

## Section: SFF-8201

2.5" disk drive dimensions per SFF-8201 rev3.4 (2018/01/19)
Reference SFF-8201 dimensions from https://members.snia.org/document/dl/25851

### Function: sff\_8201\_dimensions()

**Synopsis:** return a list of dimensions for a 2.5" internally mounted disk drive

**Usage:** 

- A = sff_8201_dimensions();
- A = sff_8201_dimensions(<a1=19.06>, <a6=100.45>);

**Description:** 

Returns a list of 2.5" disk drive dimensions, `A`, as specified by SFF-8200.
All values are returned in millimeters (mm).
Reference https://members.snia.org/document/dl/25850 for SFF-8200.

TABLE 3-1 DISK DRIVE DIMENSIONS
| Dimension |     | Millimeters | Inches | Comments |
|-----------|-----|------------:|-------:|----------|
| A1        |     | 19.05       | 0.750  | |
| A1        |     | 17.00       | 0.669  | |
| A1        |     | 15.00       | 0.591  | |
| A1        |     | 12.70       | 0.500  | |
| A1        |     | 10.50       | 0.413  | |
| A1        |     | 9.50        | 0.374  | A2=A3=0.20 mm |
| A1        |     | 8.47        | 0.333  | |
| A1        |     | 7.00        | 0.276  | A2=0.20 mm |
| A1        |     | 5.00        | 0.197  | A2=A3=0.20 mm |
| A2        |     | 0.00        | 0.000  | |
| A3        |     | 0.50        | 0.020  | |
| A4        |     | 69.85       | 2.750  | |
| A5        |     | 0.25        | 0.010  | |
| A6        | Max | 101.85      | 4.010  | Obsolete |
| A6        | Max | 100.45      | 3.955  | New requirement |
| A10       |     | 100.20      | 3.945  | SFF-8212 |
| A11       |     | 100.50      | 3.957  | SFF-8223 |
| A12       |     | 110.20      | 4.339  | SFF-8222 |
| A23       |     | 3.00        | 0.118  | |
| A24       |     | 34.93       | 1.375  | Obsolete |
| A25       |     | 38.10       | 1.500  | Obsolete |
| A26       |     | M3          | N/A    | |
| A27       |     | 0.50        | 0.020  | |
| A28       |     | 4.07        | 0.160  | |
| A29       |     | 61.72       | 2.430  | |
| A30       |     | 34.93       | 1.375  | Obsolete |
| A31       |     | 38.10       | 1.500  | Obsolete |
| A33       |     | 0.50        | 0.020  | |
| A37       |     | 8.00        | 0.315  | |
| A50       |     | 14.00       | 0.551  | |
| A51       |     | 90.60       | 3.567  | |
| A52       |     | 14.00       | 0.551  | |
| A53       |     | 90.60       | 3.567  | |

Threads
| A32 |     | Size        | M3  | |
|-----|-----|------------:|----:|-|
| A38 | Min | Penetration | 3   | 2 for A1 ≤ 7 mm |
| A41 | Min | Penetration | 2.5 | |

![SFF-8201 Figure 3-1](images/sff-82XX/sff-8201-fig3-1.png)

![SFF-8201 Figure 3-2](images/sff-82XX/sff-8201-fig3-2-detailB.png)

Where flagged as "Max" in the above table,the dimension may be less
than the stated value (eg, for A6, the value may be shorter than `100.45`).
There aren't any defined minimums.

Note that the above table defines several A1 entries while only one is
present in the diagram. For SFF-8201, those are the only allowable possible
values for A1.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a1`                 | Specify an explicit dimension for measurement A1. Default: `19.05`
`a6`                 | Specify an explicit dimension for measurement A6. Default: `100.45`


It is an error to specify a value for A1 that is not listed in SFF-8200. It is an error
to specify a value for A6 that exceeds its listed maximum, or that is not greater than zero.

Several dimension elements are not present in table 3-1, and will return as `undef` in the position
list returned. They are: `0 7 8 9 13 14 15 16 17 18 19 20 21 22 34 35 36 42 43 44 45 46 47 48 49`.

SFF-8201 defines A26 as `M3`, which is interpreted by `sff_8201_dimensions()` as the diameter
of an M3 metric screw, or `3.00`.
Note that A2, A3, and A38 will change based on the value selected for A1 in accordance with
table 3-1, above.

**Todo:** 

- A38 and A42 are minimum values, and can concievably be as great as the dimension to which they are applied.

**Example 1:** 

    include <sff-82XX.scad>
    A = sff_8201_dimensions();
    echo(A[28]);
    // Yields: ECHO: 4.07

<br clear="all" /><br/>

---

### Module: sff\_8201()

**Synopsis:** Model a 2.5" internal disk drive

**Usage:** 

- sff_8201();
- sff_8201(<a=undef,>, <bottom_mounts=true>, <anchor=CENTER>, <spin=0>, <orient=UP>);
- [PARENT] sff_8201();

**Description:** 

Produces a model of a 2.5" internal disk drive, according to the dimensions of SFF-8201. There are variations allowed in some
labeled dimensions detailed in SFF-8201: to use those variations you need to call `sff_8201_dimensions()` and pass the
modified dimension list as an argument `a`.
SFF-8201 usually provides eight mounting points - four on the bottom surface, and two on each of the left and right surfaces.
However, when the device's height (dimension A1) is 7mm or less, the bottom mounts may be optional. To inhibit the addition of
those bottom mount points, set `bottom_mounts` to `false`. Note that bottom mounts are always added when the device's A1 dimension
is larger than 7mm.

SFF-8201 indicates a connector slot but does not provide dimensions for it. In models produced by `sff_8201()`, the connector side is
oriented towards `BACK`, or in the positive Y-axis direction. Other modules produced within the SFF-82XX set can use the model from
`sff_8201()` to produce connecter-specific models for their spec.

The resulting model from `sff_8201()` is BOSL2-attachable; see https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Attachments for details on how to use this.

**STL:** an example, pre-built STL for `sff_8201()` should be available [here](stls/sff_8201.stl).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a`                  | A list of dimensions from `sff_8201_dimensions()`. Default: `undef`, in which case `sff_8201_dimensions()` will be called and its values used directly
`bottom_mounts`      | If set to `false`, drives with an A1 dimension that is less than or equal to `7.00` will not have bottom mounting holes. Default: `true`
`anchor`             | Translates the model so that the specified anchor point is located at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotates the model this many degrees around the Z-axis after anchoring. Default: `0`
`orient`             | Repositions the model in this direction after spin is applied. Default: `UP`


SFF-8201 does not define the material or thickness that makes up A37, the diameter around the mount points. For the purposes of
`sff_8201()`, it's set at `0.01` and carved away from the main drive body to show where they'd be placed on an actual device.

**Named Anchors:** 

Anchor Name | Position Description
----------- | --------------------
`Y1, Y2, Y3, Y4`     | The four mounting points on the left and right hand sides of the drive, oriented outwards.
`X1, X2, X3, X4`     | The four mounting points on the bottom of the drive (if they should be present based on SFF-8201), oriented downwards.
`CONNECTOR END`      | The back of the drive, oriented towards the back.

**Figure 1:** Available anchor points:

<img align="left" alt="sff\_8201() Figure 1" src="images/sff-82XX/sff_8201_fig1.png" width="480" height="360">

<br clear="all" />

**Example 1:** a basic 2.5" disk drive:

<img align="left" alt="sff\_8201() Example 1" src="images/sff-82XX/sff_8201.png" width="480" height="360">

<br clear="all" />

    include <sff-82XX.scad>
    sff_8201();

**Example 2:** a 7mm-thick 2.5" disk drive, using a modified set of dimensions from `sff_8201_dimensions()`:

<img align="left" alt="sff\_8201() Example 2" src="images/sff-82XX/sff_8201_2.png" width="480" height="360">

<br clear="all" />

    include <sff-82XX.scad>
    seven_mm = sff_8201_dimensions(a1=7);
    sff_8201(a=seven_mm);

---

## Section: SFF-8212

2.5" disk drives with 50-pin connector per SFF-8212 rev 1.4 (1995/07/27).
Revised as EIA-720-B 2016/01 at Rev 1.4 dated August 30, 2014
Reference SFF-8212 dimensions from https://members.snia.org/document/dl/25852

### Function: sff\_8212\_dimensions()

**Synopsis:** return a list of dimensions for the positioning of a 50-pin connector on a 2.5" disk drive

**Usage:** 

- A = sff_8212_dimensions();
- A = sff_8212_dimensions(<a34=1.00>, <a35=8.00>, <a36=60.20>, <a39=1.25>, <a40=0.25>);

**Description:** 

Returns the dimensions that detail the position of a 50-pin connector on a 2.5"
disk drive, as list `A`. All values are returned in millimeters (mm).

Reference https://members.snia.org/document/dl/25852 for SFF-8212.

TABLE 3-1 50-PIN CONNECTOR LOCATION
| Dimension |     | Millimeters | Inches |
| ----------|-----|------------:|-------:|
| A 7       |     | 31.17       | 1.227  |
| A 8       |     | 1.00        | 0.039  |
| A 9       |     | 3.99        | 0.157  |
| A10       |     | 10.14       | 0.399  |
| A11       |     | 2.00        | 0.079  |
| A12       |     | 2.00        | 0.079  |
| A13       |     | 0.50        | 0.020  |
| A14       |     | 0.05        | 0.002  |
| A15       |     | 0.75        | 0.030  |
| A16       |     | 0.10        | 0.004  |
| A17       |     | 0.50        | 0.020  |
| A18       |     | 0.05        | 0.002  |
| A19       |     | 0.50        | 0.020  |
| A20       |     | 0.10        | 0.004  |
| A21       |     | 3.86        | 0.152  |
| A22       |     | 0.20        | 0.008  |
| A34       | Min | 1.00        | 0.039  |
| A35       | Max | 8.00        | 0.315  |
| A36       | Min | 60.20       | 2.370  |
| A39       | Min | 1.25        | 0.049  |
| A40       | Min | 0.25        | 0.010  |
| A54       |     | 10.24       | 0.403  |

Notes:
* a) X, Y and Z Datums are as defined by SFF-8201.
* b) A15 and A19 control the location of the connector as a whole.
* c) A16 and A20 control the location of the pins within the connector.
![SFF-8212 Figure 3-1](images/sff-82XX/sff-8212-figure3-1.png)

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a34`                | Specify a value for A34, which has a minimum of `1.00`. Default: `1.00`
`a35`                | Specify a value for A35, which has a maximum of `8.00`. Default: `8.00`
`a36`                | Specify a value for A34, which has a minimum of `60.20`. Default: `60.20`
`a39`                | Specify a value for A34, which has a minimum of `1.25`. Default: `1.25`
`a40`                | Specify a value for A34, which has a minimum of `0.25`. Default: `0.25`


It is an error to specify a value for A34, A36, A39, & A40 that is below their stated minimum. It
is an error the specify a value for A35 that is above its stated minimum, or that is below or at `0` (zero).

Several dimension elements are not present in table 3-1, and will return as `undef` in the position
list returned. They are: `0 1 2 3 4 5 6 23 24 25 26 27 28 29 30 31 32 33 37 38 41 42 43 44 45 46 47 48 49 50 51 52 53`.

**Example 1:** 

    include <sff-82XX.scad>
    A = sff_8212_dimensions();
    echo(A[19]);
    // Yields: ECHO: 0.50

<br clear="all" /><br/>

---

### Module: sff\_8212()

**Synopsis:** Model a 2.5" internal disk drive with a 50-pin connector

**Usage:** 

- sff_8212();
- sff_8212(<a=undef>, <b=undef>, <anchor=CENTER>, <spin=0>, <orient=UP>);

**Description:** 

Produces a model of a 2.5" internal disk drive, according to the dimensions of SFF-8212. There are variations allowed in some
labeled dimensions detailed in SFF-8201: to use those variations you need to call `sff_8201_dimensions()` and pass the
modified dimension list as an argument `a`. There are variations also allowed in SFF-8212: to use those variations you need to
call `sff_8212_dimensions()` and pass the modified dimenion list as an argument `b`.

Reference https://members.snia.org/document/dl/25852 for SFF-8212.

The resulting model from `sff_8201()` is BOSL2-attachable; see https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Attachments for details on how to use this.

**STL:** an example, pre-built STL for `sff_8212()` should be available [here](stls/sff_8212.stl).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a`                  | A list of dimensions from `sff_8201_dimensions()`. Default: `undef`, in which case `sff_8201_dimensions()` will be called and its values used directly
`b`                  | A list of dimensions from `sff_8212_dimensions()`. Default: `undef`, in which case `sff_8212_dimensions()` will be called and its values used directly
`bottom_mounts`      | If set to `false`, drives with an A1 dimension that is less than or equal to `7.00` will not have bottom mounting holes. Default: `true`
`anchor`             | Translates the model so that the specified anchor point is located at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotates the model this many degrees around the Z-axis after anchoring. Default: `0`
`orient`             | Repositions the model in this direction after spin is applied. Default: `UP`

**Named Anchors:** 

Anchor Name | Position Description
----------- | --------------------
`Y1, Y2, Y3, Y4`     | The four mounting points on the left and right hand sides of the drive, oriented outwards.
`X1, X2, X3, X4`     | The four mounting points on the bottom of the drive (if they should be present based on SFF-8201), oriented downwards.
`CONNECTOR END`      | The back of the drive, oriented towards the back.

**Figure 1:** Available anchor points:

<img align="left" alt="sff\_8212() Figure 1" src="images/sff-82XX/sff_8212_fig1.png" width="480" height="360">

<br clear="all" />

**Example 1:** a basic 2.5" disk drive with a connector. The model is rotated 180 degrees, to show its back in this example:

<img align="left" alt="sff\_8212() Example 1" src="images/sff-82XX/sff_8212.png" width="480" height="360">

<br clear="all" />

    include <sff-82XX.scad>
    sff_8212(spin=180);

---

## Section: SFF-8222

2.5" disk drives with a SCA-2 connector per SFF-8222 rev 2.3 (2004/07/16).
Revised as EIA-720-B 2016/01 at Rev 2.3 dated August 30, 2014.
Reference SFF-8222 dimensions from https://members.snia.org/document/dl/25854

### Function: sff\_8222\_dimensions()

**Synopsis:** return a list of dimensions for the positioning of a SCA-2 connector on a 2.5" disk drive

**Usage:** 

- A = sff_8222_dimensions();
- A = sff_8222_dimensions(<a2=66.50>);

**Description:** 

Returns the dimensions that detail the position of a SCA-2 connector on a 2.5"
disk drive, as list `A`. All values are returned in millimeters (mm).

Reference https://members.snia.org/document/dl/25854 for SFF-8222.

TABLE 3-1 SCA-2 CONNECTOR LOCATION
| Dimension | Millimeters |       | Comments    |
|-----------|------------:|------:|-------------|
| A 1       | 69.85       | 2.750 |             |
| A 2       | 66.50       | 2.618 | 80-position |
| A 2       | 41.10       | 1.618 | 40-position |
| A 3       | 1.00        | 0.039 |             |
| A 4       | 0.35        | 0.014 |             |
| A 5       | 7.00        | 0.276 |             |
| A 6       | 1.00        | 0.039 |             |
| A 7       | 4.00        | 0.157 |             |
| A 8       | 24.00       | 0.945 |             |
| A 9       | 0.35        | 0.014 |             |
| A10       | 0.50        | 0.020 |             |

![SFF-8222 Figure 3.2](images/sff-82XX/sff-8222-figure3-2.png)

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a2`                 | Specify a value for A2, which has two possible values. Default: `66.50`


It is an error to specify a value for A2 that is not one of the two listed possible values.

Dimension element `0` is set as `undef`, as it does not appear in table 3-1.

**Example 1:** 

    include <sff-82XX.scad>
    A = sff_822_dimensions();
    echo(A[1]);
    // Yields: ECHO: 69.85

<br clear="all" /><br/>

---

### Module: sff\_8222()

**Synopsis:** Model a 2.5" internal disk drive with a SCA-2 connector

**Usage:** 

- sff_8222();
- sff_8222(<a=undef>, <b=undef>, <anchor=CENTER>, <spin=0>, <orient=UP>);

**Description:** 

Produces a model of a 2.5" internal disk drive, according to the dimensions of SFF-8222. There are variations allowed in some
labeled dimensions detailed in SFF-8201: to use those variations you need to call `sff_8201_dimensions()` and pass the
modified dimension list as an argument `a`. There are variations also allowed in SFF-8222: to use those variations you need to
call `sff_8222_dimensions()` and pass the modified dimenion list as an argument `b`.

The SCA-2 connector is not modeled to its specification in `sff_8222()`, only its outer dimensions.

Reference https://members.snia.org/document/dl/25854 for SFF-8222.

The resulting model from `sff_8222()` is BOSL2-attachable; see https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Attachments for details on how to use this.

**STL:** an example, pre-built STL for `sff_8222()` should be available [here](stls/sff_8222.stl).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a`                  | A list of dimensions from `sff_8201_dimensions()`. Default: `undef`, in which case `sff_8201_dimensions()` will be called and its values used directly
`b`                  | A list of dimensions from `sff_8222_dimensions()`. Default: `undef`, in which case `sff_8222_dimensions()` will be called and its values used directly
`bottom_mounts`      | If set to `false`, drives with an A1 dimension that is less than or equal to `7.00` will not have bottom mounting holes. Default: `true`
`anchor`             | Translates the model so that the specified anchor point is located at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotates the model this many degrees around the Z-axis after anchoring. Default: `0`
`orient`             | Repositions the model in this direction after spin is applied. Default: `UP`

**Named Anchors:** 

Anchor Name | Position Description
----------- | --------------------
`Y1, Y2, Y3, Y4`     | The four mounting points on the left and right hand sides of the drive, oriented outwards.
`X1, X2, X3, X4`     | The four mounting points on the bottom of the drive (if they should be present based on SFF-8201), oriented downwards.
`CONNECTOR END`      | The back of the drive, oriented towards the back.

**Figure 1:** Available anchor points:

<img align="left" alt="sff\_8222() Figure 1" src="images/sff-82XX/sff_8222_fig1.png" width="480" height="360">

<br clear="all" />

**Todo:** 

- the depth of the SCA connector is _not_ taken into account for the overall attachable size.

**Example 1:** a basic 2.5" disk drive with a connector. The model is rotated 180 degrees, to show its back in this example:

<img align="left" alt="sff\_8222() Example 1" src="images/sff-82XX/sff_8222.png" width="480" height="360">

<br clear="all" />

    include <sff-82XX.scad>
    sff_8222(spin=180);

---

## Section: SFF-8223

2.5" disk drives with Serial Attached Connector per SFF-8232 rev 2.7 (2004/09/27).
Revised as EIA-720-B 2016/01 at Rev 2.7 dated August 30, 2014.
Reference SFF-8223 dimensions from https://members.snia.org/document/dl/25855

### Function: sff\_8223\_dimensions()

**Synopsis:** return a list of dimensions for the positioning of a serial attached connector on a 2.5" disk drive

**Usage:** 

- A = sff_8223_dimensions()

**Description:** 

Returns the dimensions that detail the position of a SCA-2 connector on a 2.5"
disk drive, as list `A`. All values are returned in millimeters (mm).

Reference https://members.snia.org/document/dl/25855 for SFF-8223.

TABLE 3-1 SERIAL CONNECTOR LOCATION
| Dimension | Millimeters | Inches |
|-----------|------------:|-------:|
| A 1       | 69.85       | 2.750  |
| A 2       | 42.73       | 1.682  |
| A 3       | 33.39       | 1.315  |
| A 4       | 0.40        | 0.016  |
| A 5       | 4.00        | 0.157  |
| A 6       | 0.76        | 0.030  |
| A 7       | 3.50        | 0.138  |
| A 8       | 9.40        | 0.370  |
| A 9       | 0.25        | 0.010  |
| A10       | 1.00        | 0.039  |
| A11       | 4.80        | 0.189  |
| A12       | 0.38        | 0.015  |
| A13       | 13.43       | 0.529  |
| A14       | 37.20       | 1.465  |
| A15       | 1.50        | 0.059  |
| A16       | 1.00        | 0.039  |
| A17       | 1.00        | 0.039  |
| A18       | 0.30        | 0.012  |
| A19       | 1.00        | 0.039  |
| A20       | 0.50        | 0.020  |

![SFF_8223 Figure 3.1](images/sff-82XX/sff-8223-figure3-1.png)
![SFF_8223 Figure 3.2](images/sff-82XX/sff-8223-figure3-2.png)


**Arguments:** `sff_8223_dimensions()` takes no arguments.


Dimension element `0` is set as `undef`, as it does not appear in table 3-1.

**Example 1:** 

    include <sff-82XX.scad>
    A = sff_8223_dimensions();
    echo(A[6]);
    // Yields: ECHO: 0.76

<br clear="all" /><br/>

---

### Module: sff\_8223()

**Synopsis:** Model a 2.5" internal disk drive with a serial attached connector

**Usage:** 

- sff_8223();
- sff_8223(<a=undef>, <bottom_mounts=true>, <anchor=CENTER>, <spin=0>, <orient=UP>);

**Description:** 

Produces a model of a 2.5" internal disk drive, according to the dimensions of SFF-8223. There are variations allowed in some
labeled dimensions detailed in SFF-8201: to use those variations you need to call `sff_8201_dimensions()` and pass the
modified dimension list as an argument `a`.

The SCA-2 connector is not modeled to its specification in `sff_8223()`, only its outer dimensions.

Reference https://members.snia.org/document/dl/25855 for SFF-8223.

The resulting model from `sff_8223()` is BOSL2-attachable; see https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Attachments for details on how to use this.

**STL:** an example, pre-built STL for `sff_8223()` should be available [here](stls/sff_8223.stl).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a`                  | A list of dimensions from `sff_8201_dimensions()`. Default: `undef`, in which case `sff_8201_dimensions()` will be called and its values used directly
`bottom_mounts`      | If set to `false`, drives with an A1 dimension that is less than or equal to `7.00` will not have bottom mounting holes. Default: `true`
`anchor`             | Translates the model so that the specified anchor point is located at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotates the model this many degrees around the Z-axis after anchoring. Default: `0`
`orient`             | Repositions the model in this direction after spin is applied. Default: `UP`

**Named Anchors:** 

Anchor Name | Position Description
----------- | --------------------
`Y1, Y2, Y3, Y4`     | The four mounting points on the left and right hand sides of the drive, oriented outwards.
`X1, X2, X3, X4`     | The four mounting points on the bottom of the drive (if they should be present based on SFF-8201), oriented downwards.
`CONNECTOR END`      | The back of the drive, oriented towards the back.

**Figure 1:** Available anchor points:

<img align="left" alt="sff\_8223() Figure 1" src="images/sff-82XX/sff_8223_fig1.png" width="480" height="360">

<br clear="all" />

**Todo:** 

- full y-axis attachable dimension doesn't take into account B18.
- the SAS connector from _sff_8223_sas_connector() has only the roughest of its dimensions implemented.

**Example 1:** a basic 2.5" disk drive with a connector. The model is rotated 180 degrees, to show its back in this example:

<img align="left" alt="sff\_8223() Example 1" src="images/sff-82XX/sff_8223.png" width="480" height="360">

<br clear="all" />

    include <sff-82XX.scad>
    sff_8223(spin=180);

---

## Section: SFF-8248

2.5" Form Factor w/ Combo Connector Inc. USB Micro-B Receptacle per sFF-8248 rev 1.0 (2014/09/30).
Standardized as EIA-720-B 2016/01 at Rev 1.0 dated August 30, 2014.
Reference SFF-8248 dimensions from https://members.snia.org/document/dl/25858

### Function: sff\_8248\_dimensions()

**Synopsis:** return a list of dimensions for the positioning of a USB Micro-B port on a 2.5" disk drive

**Usage:** 

- A = sff_8248_dimensions();

**Description:** 

Returns the dimensions that detail the position of a USB Micro-B connector on a 2.5"
disk drive, as list `A`. All values are returned in millimeters (mm).

Reference https://members.snia.org/document/dl/25858 for SFF-8248.

TABLE 3-1 USB 3.0 COMBINATION CONNECTOR LOCATION
| Dimension   | Millimeters | Inches |
|-------------|------------:|-------:|
| A 1         |       69.85 |  2.750 |
| A 2         |       47.30 |  1.862 |
| A 3         |       36.52 |  1.438 |
| A 4         |       0.40  |  0.016 |
| A 5         |       4.00  |  0.157 |
| A 6         |       0.76  |  0.030 |
| A 7         |       3.50  |  0.138 |
| A 8         |       9.40  |  0.370 |
| A 9         |       0.25  |  0.010 |
| A10         |       1.00  |  0.039 |
| A11         |       3.23  |  0.127 |
| A12         |       0.38  |  0.015 |
| A13         |       13.43 |  0.529 |
| A14         |       41.34 |  1.628 |
| A15         |       2.50  |  0.098 |
| A16         |       1.00  |  0.039 |
| A17         |       1.00  |  0.039 |
| A18         |       0.30  |  0.012 |
| A19         |       1.00  |  0.039 |
| A20         |       0.20  |  0.008 |
| A21         |       0.32  |  0.013 |

![SFF-8248 Figure 3.2](images/sff-82XX/sff-8248-figure-3-2.png)


**Arguments:** `sff_8248_dimensions()` takes no arguments.


Dimension element `0` is set as `undef`, as it does not appear in table 3-1.

**Example 1:** 

    include <sff-82XX.scad>
    A = sff_8248_dimensions();
    echo(A[2]);
    // Yields: ECHO: 47.30

<br clear="all" /><br/>

---

### Module: sff\_8248()

**Synopsis:** Model a 2.5" internal disk drive with a USB Micro-B port

**Usage:** 

- sff_8248();
- sff_8248(<a=undef>, <bottom_mounts=true>, <anchor=CENTER>, <spin=0>, <orient=UP>);

**Description:** 

Produces a model of a 2.5" internal disk drive, according to the dimensions of SFF-8248. There are variations allowed in some
labeled dimensions detailed in SFF-8201: to use those variations you need to call `sff_8201_dimensions()` and pass the
modified dimension list as an argument `a`.

The USB Mini-b connector is not modeled to its specification in `sff_8248()`, only its outer dimensions.

Reference https://members.snia.org/document/dl/25855 for SFF-8248.

The resulting model from `sff_8248()` is BOSL2-attachable; see https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Attachments for details on how to use this.

**STL:** an example, pre-built STL for `sff_8248()` should be available [here](stls/sff_8248.stl).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a`                  | A list of dimensions from `sff_8201_dimensions()`. Default: `undef`, in which case `sff_8201_dimensions()` will be called and its values used directly
`bottom_mounts`      | If set to `false`, drives with an A1 dimension that is less than or equal to `7.00` will not have bottom mounting holes. Default: `true`
`anchor`             | Translates the model so that the specified anchor point is located at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotates the model this many degrees around the Z-axis after anchoring. Default: `0`
`orient`             | Repositions the model in this direction after spin is applied. Default: `UP`

**Named Anchors:** 

Anchor Name | Position Description
----------- | --------------------
`Y1, Y2, Y3, Y4`     | The four mounting points on the left and right hand sides of the drive, oriented outwards.
`X1, X2, X3, X4`     | The four mounting points on the bottom of the drive (if they should be present based on SFF-8201), oriented downwards.
`CONNECTOR END`      | The back of the drive, oriented towards the back.

**Figure 1:** Available anchor points:

<img align="left" alt="sff\_8248() Figure 1" src="images/sff-82XX/sff_8248_fig1.png" width="480" height="360">

<br clear="all" />

**Todo:** 

- full y-axis attachable dimension doesn't take into account B18.
- the USB Micro-B connector from _sff_8248_sas_connector() has only the roughest of its dimensions implemented.

**Example 1:** a basic 2.5" disk drive with a connector. The model is rotated 180 degrees, to show its back in this example:

<img align="left" alt="sff\_8248() Example 1" src="images/sff-82XX/sff_8248.png" width="480" height="360">

<br clear="all" />

    include <sff-82XX.scad>
    sff_8248(spin=180);

---

## Section: SFF-8252

2.5" Form Factor with SFF-8748 connector per SFF-8248 rev 0.5 (2014/08/30).
Standarded as EIA-720-B 2016/01 at Rev 0.5 dated August 30, 2014.
Reference SFF-8252 dimensions from https://members.snia.org/document/dl/25860

### Function: sff\_8252\_dimensions()

**Synopsis:** return a list of dimensions for the positioning of a SFF-8748 connector on a 2.5" disk drive

**Usage:** 

- A = sff_8252_dimensions();
- A = sff_8252_dimensions(<a9=4.80>, <a10=6.28>, <a11=1.60>, <a12=2.40>);

**Description:** 

Returns the dimensions that detail the position of SFF8748 connector on a 2.5"
disk drive, as list `A`. All values are returned in millimeters (mm).

Reference https://members.snia.org/document/dl/25860 for SFF-8252.

TABLE 3-1 FORM FACTOR DIMENSIONS
| Dimension |     | Millimeters | Inches |
|-----------|-----|------------:|-------:|
| A 1       |     | 69.85       | 2.750  |
| A 2       |     | 1.00        | 0.039  |
| A 3       |     | 9.15        | 0.360  |
| A 4       |     | 0.60        | 0.024  |
| A 5       |     | 0.25        | 0.010  |
| A 6       |     | 2.60        | 0.102  |
| A 7       |     | 10.40       | 0.409  |
| A 8       |     | 28.25       | 1.112  |
| A 9       | Min | 4.80        | 0.189  |
| A10       | Min | 6.28        | 0.247  |
| A11       | Min | 1.60        | 0.063  |
| A12       | Min | 2.40        | 0.094  |
| A13       |     | 3.90        | 0.154  |
| A14       |     | 0.40        | 0.016  |
| A15       |     | 100.3       | 3.949  |

![SFF-8252 Figure 3-1](images/sff-82XX/sff-8252-figure-3-1.png)


**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a9`                 | Specify a value for A9, which has a minimum of `4.80`. Default: `4.80`
`a10`                | Specify a value for A10, which has a minimum of `6.28`. Default: `6.28`
`a11`                | Specify a value for A11, which has a minimum of `1.60`. Default: `1.60`
`a12`                | Specify a value for A12, which has a minimum of `2.40`. Default: `2.40`


It is an error to specify a value for A9, A10, A11, & A12 that is below their stated
minimum.

Dimension element `0` is set as `undef`, as it does not appear in table 3-1.

**Example 1:** 

    include <sff-82XX.scad>
    A = sff_8252_dimensions();
    echo(A[15]);
    // Yields: ECHO: 100.3

<br clear="all" /><br/>

---

### Module: sff\_8252()

**Synopsis:** Model a 2.5" internal disk drive with a SFF-8748 connector

**Usage:** 

- sff_8252();
- sff_8252(<a=undef>, <b=undef>, <bottom_mounts=true>, <anchor=CENTER>, <spin=0>, <orient=UP>);

**Description:** 

Produces a model of a 2.5" internal disk drive, according to the dimensions of SFF-8252. There are variations allowed in some
labeled dimensions detailed in SFF-8201: to use those variations you need to call `sff_8201_dimensions()` and pass the
modified dimension list as an argument `a`. There are variations also allowed in SFF-8252: to use those variations you need to
call `sff_8252_dimensions()` and pass the modified dimenion list as an argument `b`.

Reference https://members.snia.org/document/dl/25860 for SFF-8252.

The resulting model from `sff_8201()` is BOSL2-attachable; see https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Attachments for details on how to use this.

**STL:** an example, pre-built STL for `sff_8252()` should be available [here](stls/sff_8252.stl).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a`                  | A list of dimensions from `sff_8201_dimensions()`. Default: `undef`, in which case `sff_8201_dimensions()` will be called and its values used directly
`b`                  | A list of dimensions from `sff_8252_dimensions()`. Default: `undef`, in which case `sff_8252_dimensions()` will be called and its values used directly
`bottom_mounts`      | If set to `false`, drives with an A1 dimension that is less than or equal to `7.00` will not have bottom mounting holes. Default: `true`
`anchor`             | Translates the model so that the specified anchor point is located at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotates the model this many degrees around the Z-axis after anchoring. Default: `0`
`orient`             | Repositions the model in this direction after spin is applied. Default: `UP`

**Named Anchors:** 

Anchor Name | Position Description
----------- | --------------------
`Y1, Y2, Y3, Y4`     | The four mounting points on the left and right hand sides of the drive, oriented outwards.
`X1, X2, X3, X4`     | The four mounting points on the bottom of the drive (if they should be present based on SFF-8201), oriented downwards.
`CONNECTOR END`      | The back of the drive, oriented towards the back.

**Figure 1:** Available anchor points:

<img align="left" alt="sff\_8252() Figure 1" src="images/sff-82XX/sff_8252_fig1.png" width="480" height="360">

<br clear="all" />

**Example 1:** a basic 2.5" disk drive with a connector. The model is rotated 180 degrees, to show its back in this example:

<img align="left" alt="sff\_8252() Example 1" src="images/sff-82XX/sff_8252.png" width="480" height="360">

<br clear="all" />

    include <sff-82XX.scad>
    sff_8252(spin=180);

---

