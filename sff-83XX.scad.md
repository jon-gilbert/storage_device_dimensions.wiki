# LibFile: sff-83XX.scad

Suite of 3.5" form-factor disk drives per SFF-83XX as of 2024/03/01.
See [these SFF specifications](https://www.snia.org/technology-communities/sff/specifications?field_data_field_sff_doc_status=All&combine=sff-83&field_release_date_value_2%5Bvalue%5D%5Bdate%5D=&field_release_date_value%5Bvalue%5D%5Bdate%5D=&items_per_page=20)
for the full set of 3.5" drive dimension specifications.

To use, add the following lines to the beginning of your file:

    include <sff-83XX.scad>

## File Contents

1. [Section: SFF-8300](#section-sff-8300)
    - [`sff_8300_dimensions()`](#function-sff_8300_dimensions) – Synonym for sff\_8301\_dimensions()
    - [`sff_8300()`](#module-sff_8300) – Synonym for sff\_8301()

2. [Section: SFF-8301](#section-sff-8301)
    - [`sff_8301_dimensions()`](#function-sff_8301_dimensions) – return a list of dimensions for a 3.5" internally mounted disk drive
    - [`sff_8301()`](#module-sff_8301) – Model a 3.5" internal disk drive

3. [Section: SFF-8323](#section-sff-8323)
    - [`sff_8323_dimensions()`](#function-sff_8323_dimensions) – return a list of dimensions for a 3.5" internally mounted disk drive with a serial-attached connector
    - [`sff_8323()`](#module-sff_8323) – Model a 3.5" internal disk drive with a serial-attached connector

4. [Section: SFF-8337](#section-sff-8337)
    - [`sff_8337_dimensions()`](#function-sff_8337_dimensions) – return a list of dimensions for placement of an SCA-2 connector onto a 3.5" internally mounted disk drive
    - [`sff_8337()`](#module-sff_8337) – Model a 3.5" internal disk drive with a SCA-2 connector


## Section: SFF-8300

3.5" disk drive dimensions per SFF-8300 rev 2.4 (2016/01/16).
Reference SFF-8300 dimensions from https://members.snia.org/document/dl/25861

The dimensions in SFF-8300 are wholesale replicatred into SFF-8301. As SFF-8300
seems to be a broader, catch-all specification, callers are encouraged to use
the drive-specific SFF-8301 modules and functions, listed below.

### Function: sff\_8300\_dimensions()

**Synopsis:** Synonym for sff\_8301\_dimensions()

**Usage:** 

- A = sff_8300_dimensions();
- A = sff_8300_dimensions(<a1=17.80>, <a2=147.00>);

**Description:** 

Synonym for `sff_8301_dimensions()`

---

### Module: sff\_8300()

**Synopsis:** Synonym for sff\_8301()

**Usage:** 

- sff_8300();
- sff_8300(<a=undef,>, <anchor=CENTER>, <spin=0>, <orient=UP>);
- [PARENT] sff_8300();

**Description:** 

Synonym for `sff_8301()`

---

## Section: SFF-8301

3.5" disk drive dimensions per SFF-8301 rev3.4 (2018/01/19)
Reference SFF-8301 dimensions from https://members.snia.org/document/dl/25862

### Function: sff\_8301\_dimensions()

**Synopsis:** return a list of dimensions for a 3.5" internally mounted disk drive

**Usage:** 

- A = sff_8301_dimensions();
- A = sff_8301_dimensions(<a1=17.80>, <a2=147.00>);

**Description:** 

Returns a list of 3.5" disk drive dimensions, `A`, as specified by SFF-8301.
All values are returned in millimeters (mm).
Reference https://members.snia.org/document/dl/25862 for SFF-8301.

TABLE 3-1 3.5" DISK DRIVE DIMENSIONS
| Dimension | Millimeters |     | Inches |     |
|-----------|------------:|-----|-------:|-----|
| A 1       | 17.80       | Max | 0.700  | Max |
| A 1       | 26.10       | Max | 1.028  | Max |
| A 1       | 42.00       | Max | 1.654  | Max |
| A 2       | 147.00      | Max | 5.787  | Max |
| A 3       | 101.60      |     | 4.000  |     |
| A 4       | 95.25       |     | 3.750  |     |
| A 5       | 3.18        |     | 0.125  |     |
| A 6       | 44.45       |     | 1.750  |     |
| A 7       | 41.28       |     | 1.625  |     |
| A 8       | 28.50       |     | 1.122  |     |
| A 9       | 101.60      |     | 4.000  |     |
| A10       | 6.35        |     | 0.250  |     |
| A11       | 0.25        |     | 0.010  |     |
| A12       | 0.50        |     | 0.020  |     |
| A13       | 76.20       |     | 3.000  |     |

Threads: 6-32 UNC-2B
| Penetration | Millimeters |
|-------------|------------:|
| Min         | 3.0         |
| Max         | 3.8         |

![SFF-8300 Figure 3-1](images/sff-83XX/sff-8300-fig3-1.png)

When flagged as "Max" in the above table, the dimension may be less than
the stated value (eg, for A2, the value may be shorter than 147mm).
There aren't any defined minimums.

Note that the above table defines several A1 entries while only one is
present in the diagram. For SFF-8301, those are the only allowable possible
values for A1. It's unclear why they're listed with "Max" notations in SFF-8300.

Fastener specification for SFF-8301 is to use a 6-32 UNC-2B screw. This has a
nominal diameter of 3.505mm and thread-per-inch of 32, or a thread-pitch of 0.795mm.
Neither the diameter nor the pitch are returned as values from `sff_8301_dimensions()`,
as they are not present in table 3-1, above. The penetration values for the
fasteners are present, but not labeled and are also not returned.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a1`                 | Specify an explicit dimension for measurement A1. Default: `17.80`
`a2`                 | Specify an explicit dimension for measurement A2. Default: `147.00`


It is an error to specify a value for A1 that is not listed in SFF-8300. It is an
error to specify a value for A2 that exceeds its listed maximum, or that is not greater
than zero.

Dimension element `0` is set as `undef`, as it does not appear in table 3-1.

**Example 1:** 

    include <sff-83XX.scad>
    A = sff_8300_dimensions();
    echo(A[3]);
    // Yields: ECHO: 101.60

<br clear="all" /><br/>

---

### Module: sff\_8301()

**Synopsis:** Model a 3.5" internal disk drive

**Usage:** 

- sff_8301();
- sff_8301(<a=undef,>, <a6_mounts=true>, <a13_mounts=true>, <anchor=CENTER>, <spin=0>, <orient=UP>);
- [PARENT] sff_8301();

**Description:** 

Produces a model of a 3.5" internal disk drive, according to the dimensions of SFF-8301. There are variations allowed in some
labeled dimensions detailed in SFF-8301: to use those variations you need to call `sff_8301_dimensions()` and pass the
modified dimension list as an argument `a`.
SFF-8301 usually provides ten mounting points - six on the bottom surface, and two on each of the left and right surfaces.
Two sets of the bottom mounts, those at the A6 and A13 offsets, are optional: setting `a6_mounts` or `a13_mounts` to `false`
will inhibit those mounts.

SFF-8301 indicates a connector slot but does not provide dimensions for it. In models produced by `sff_8301()`, the connector side is
oriented towards `BACK`, or in the positive Y-axis direction. Other modules produced within the SFF-82XX set can use the model from
`sff_8301()` to produce connecter-specific models for their spec.

The resulting model from `sff_8301()` is BOSL2-attachable; see https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Attachments for details on how to use this.

**STL:** an example, pre-built STL for `sff_8301()` should be available [here](stls/sff_8301.stl).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a`                  | A list of dimensions from `sff_8301_dimensions()`. Default: `undef`, in which case `sff_8301_dimensions()` will be called and its values used directly
`a6_mounts`          | If set to `false`, drives will not be produced with bottom screw mounts at the position offset from the back of the unit at A6. Default: `true`
`a13_mounts`         | If set to `false`, drives will not be produced with bottom screw mounts at the position offset from the back of the unit at A13. Default: `true`
`bottom_mounts`      | If set to `false`, drives with an A1 dimension that is less than or equal to `7.00` will not have bottom mounting holes. Default: `true`
`anchor`             | Translates the model so that the specified anchor point is located at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotates the model this many degrees around the Z-axis after anchoring. Default: `0`
`orient`             | Repositions the model in this direction after spin is applied. Default: `UP`


SFF-8301 does not define the material or thickness that makes up A37, the diameter around the mount points. For the purposes of
`sff_8301()`, it's set at `0.01` and carved away from the main drive body to show where they'd be placed on an actual device.

**Named Anchors:** 

Anchor Name | Position Description
----------- | --------------------
`Y1, Y2, Y3, Y4`     | The four mounting points on the left and right hand sides of the drive, oriented outwards.
`X1, X2, X3, X4, X5, X6` | The six mounting points on the bottom of the drive (if they should be present based on SFF-8301), oriented downwards.
`CONNECTOR END`      | The back of the drive, oriented towards the back.

**Figure 1:** Available anchor points:

<img align="left" alt="sff\_8301() Figure 1" src="images/sff-83XX/sff_8301_fig1.png" width="480" height="360">

<br clear="all" />

**Example 1:** a basic 3.5" disk drive:

<img align="left" alt="sff\_8301() Example 1" src="images/sff-83XX/sff_8301.png" width="480" height="360">

<br clear="all" />

    include <sff-83XX.scad>
    sff_8301();

**Example 2:** same drive, flipped upside down, without the optional mounts at A6:

<img align="left" alt="sff\_8301() Example 2" src="images/sff-83XX/sff_8301_2.png" width="480" height="360">

<br clear="all" />

    include <sff-83XX.scad>
    zflip()
      sff_8301(a6_mounts=false);

---

## Section: SFF-8323

3.5" disk drives with a serial attached connector per SFF-8323 rev 1.6 (2014/08/30)
Reference SFF-8301 dimensions from https://members.snia.org/document/dl/25864

### Function: sff\_8323\_dimensions()

**Synopsis:** return a list of dimensions for a 3.5" internally mounted disk drive with a serial-attached connector

**Usage:** 

- A = sff_8323_dimensions();

**Description:** 

Returns a list of 3.5" disk drive dimensions, `A`, as specified by SFF-8323..
All values are returned in millimeters (mm).
Reference https://members.snia.org/document/dl/25864 for SFF-8323.

TABLE 3-1 SERIAL CONNECTOR LOCATION
| Dimension | Millimeters | Inches |
|-----------|------------:|-------:|
| A 1       | 101.60      | 4.000  |
| A 2       | 42.73       | 1.682  |
| A 3       | 33.39       | 1.315  |
| A 4       | 0.40        | 0.016  |
| A 5       | 4.00        | 0.157  |
| A 6       | 0.76        | 0.030  |
| A 7       | 3.50        | 0.138  |
| A 8       | 36.38       | 1.432  |
| A 9       | 0.25        | 0.010  |
| A10       | 1.00        | 0.039  |
| A11       | 20.68       | 0.814  |
| A12       | 0.38        | 0.015  |
| A13       | 13.43       | 0.529  |
| A14       | 37.20       | 1.465  |
| A15       | 1.50        | 0.059  |
| A16       | 1.00        | 0.039  |
| A17       | 1.00        | 0.039  |
| A18       | 23.60       | 0.929  |
| A19       | 1.00        | 0.039  |
| A20       | 2.85        | 0.112  |

![SFF-8323 Figure 3-1](images/sff-83XX/sff-8323-fig3-1.png)

There is no fastener specification for SFF-8323; the fasteners for SFF-8301
are assumed.

**Arguments:** `sff_8323_dimensions()` takes no arguments.


Dimension element `0` is set as `undef`, as it does not appear in table 3-1.

**Example 1:** 

    include <sff-83XX.scad>
    A = sff_8323_dimensions();
    echo(A[13]);
    // Yields: ECHO: 13.43

<br clear="all" /><br/>

---

### Module: sff\_8323()

**Synopsis:** Model a 3.5" internal disk drive with a serial-attached connector

**Usage:** 

- sff_8323();
- sff_8323(<a=undef>, <b=undef>, <a6_mounts=true>, <a13_mounts=true>, <anchor=CENTER>, <spin=0>, <orient=UP>);
- [PARENT] sff_8323();

**Description:** 

Produces a model of a 3.5" internal disk drive, according to the dimensions of SFF-8323. There are variations allowed in some
labeled dimensions detailed in SFF-8323: to use those variations you need to call `sff_8323_dimensions()` and pass the
modified dimension list as an argument `a`. Offset posistioning for the SCA connector is defined by the measurements
`sff_8323_dimensions()`, which can be optionally pre-provided via the argument `b`.
SFF-8323 uses the same mounts as SFF-8301, and `sff_8323()` has the same mechanism for inhibiting optional bottom-mount fastener mounts.

In models produced by `sff_8323()`, the connector side is oriented towards `BACK`, or in the positive Y-axis direction.

The resulting model from `sff_8323()` is BOSL2-attachable; see https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Attachments for details on how to use this.

**STL:** an example, pre-built STL for `sff_8323()` should be available [here](stls/sff_8323.stl).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a`                  | A list of dimensions from `sff_8301_dimensions()`. Default: `undef`, in which case `sff_8301_dimensions()` will be called and its values used directly
`b`                  | A list of dimensions from `sff_8323_dimensions()`. Default: `undef`, in which case `sff_8323_dimensions()` will be called and its values used directly
`a6_mounts`          | If set to `false`, drives will not be produced with bottom screw mounts at the position offset from the back of the unit at A6. Default: `true`
`a13_mounts`         | If set to `false`, drives will not be produced with bottom screw mounts at the position offset from the back of the unit at A13. Default: `true`
`anchor`             | Translates the model so that the specified anchor point is located at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotates the model this many degrees around the Z-axis after anchoring. Default: `0`
`orient`             | Repositions the model in this direction after spin is applied. Default: `UP`




**Named Anchors:** 

Anchor Name | Position Description
----------- | --------------------
`Y1, Y2, Y3, Y4`     | The four mounting points on the left and right hand sides of the drive, oriented outwards.
`X1, X2, X3, X4, X5, X6` | The six mounting points on the bottom of the drive (if they should be present based on SFF-8323), oriented downwards.
`CONNECTOR END`      | The back of the drive, oriented towards the back.

**Figure 1:** Available anchor points:

<img align="left" alt="sff\_8323() Figure 1" src="images/sff-83XX/sff_8323_fig1.png" width="480" height="360">

<br clear="all" />

**Todo:** 

- the model from _sff_8323_sas_connector() is very not at all accurate, though its placement is accurate

**Example 1:** a basic 3.5" disk drive:

<img align="left" alt="sff\_8323() Example 1" src="images/sff-83XX/sff_8323.png" width="480" height="360">

<br clear="all" />

    include <sff-83XX.scad>
    sff_8323();

**Example 2:** same drive, rotated 180-degrees and flipped to show the connecter side, and with no optional mounts underneath:

<img align="left" alt="sff\_8323() Example 2" src="images/sff-83XX/sff_8323_2.png" width="480" height="360">

<br clear="all" />

    include <sff-83XX.scad>
    zflip()
      sff_8323(spin=180, a6_mounts=false, a13_mounts=false);

---

## Section: SFF-8337

3.5" disk drive dimensions with a SCA-2 Connector per SFF-8337 (1995/07/27)
Reference SFF-8337 dimensions from https://members.snia.org/document/dl/26143

### Function: sff\_8337\_dimensions()

**Synopsis:** return a list of dimensions for placement of an SCA-2 connector onto a 3.5" internally mounted disk drive

**Usage:** 

- A = sff_8337_dimensions();

**Description:** 

Returns a list of dimensions that define size and placement of an SCA-2 connector to an internally mounted
3.5" disk drive, `A`, as specified by SFF-8337. All values are returned in millimeters (mm) (however note #1, below).
Reference https://members.snia.org/document/dl/26143 for SFF-8337.

TABLE3-1 SCA-2 CONNECTOR LOCATION
| Dimension | Inches | Millimeters |
|-----------|-------:|------------:|
| A 1       | 4.000  | 101.60      |
| A 2       | 1.618  | 41.10       |
| A 3       | 0.040  | 1.02        |
| A 4       | 0.015  | 0.38        |
| A 5       | 0.276  | 7.00        |
| A 6       | 0.040  | 1.02        |
| A 7       | 0.181  | 4.60        |
| A 8       | 1.625  | 41.28       |
| A 9       | 0.015  | 0.38        |
| A10       | 0.020  | 0.50        |

1. Inch is the controlling dimensional unit.
2. No feature shall protrude more than 0.020" (0.50mm) beyond the face of the connector

![SFF-8337 Figure 3-1](images/sff-83XX/sff-8337-fig3-1.png)

There is no fastener specification for SFF-8337; the fasteners for SFF-8301
are assumed.

**Arguments:** `sff_8337_dimensions()` takes no arguments.


Dimension element `0` is set as `undef`, as it does not appear in table 3-1.

**Example 1:** 

    include <sff-83XX.scad>
    A = sff_8337_dimensions();
    echo(A[9]);
    // Yields: ECHO: 0.38

<br clear="all" /><br/>

---

### Module: sff\_8337()

**Synopsis:** Model a 3.5" internal disk drive with a SCA-2 connector

**Usage:** 

- sff_8337();
- sff_8337(<a=undef>, <b=undef>, <a6_mounts=true>, <a13_mounts=true>, <anchor=CENTER>, <spin=0>, <orient=UP>);
- [PARENT] sff_8337();

**Description:** 

Produces a model of a 3.5" internal disk drive, according to the dimensions of SFF-8337. There are variations allowed in some
labeled dimensions detailed in SFF-8337: to use those variations you need to call `sff_8337_dimensions()` and pass the
modified dimension list as an argument `a`. Offset posistioning for the SCA connector is defined by the measurements
`sff_8337_dimensions()`, which can be optionally pre-provided via the argument `b`.
SFF-8337 uses the same mounts as SFF-8301, and `sff_8337()` has the same mechanism for inhibiting optional bottom-mount fastener mounts.

In models produced by `sff_8337()`, the connector side is oriented towards `BACK`, or in the positive Y-axis direction.

The resulting model from `sff_8337()` is BOSL2-attachable; see https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Attachments for details on how to use this.

**STL:** an example, pre-built STL for `sff_8337()` should be available [here](stls/sff_8337.stl).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a`                  | A list of dimensions from `sff_8301_dimensions()`. Default: `undef`, in which case `sff_8301_dimensions()` will be called and its values used directly
`b`                  | A list of dimensions from `sff_8337_dimensions()`. Default: `undef`, in which case `sff_8337_dimensions()` will be called and its values used directly
`a6_mounts`          | If set to `false`, drives will not be produced with bottom screw mounts at the position offset from the back of the unit at A6. Default: `true`
`a13_mounts`         | If set to `false`, drives will not be produced with bottom screw mounts at the position offset from the back of the unit at A13. Default: `true`
`anchor`             | Translates the model so that the specified anchor point is located at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotates the model this many degrees around the Z-axis after anchoring. Default: `0`
`orient`             | Repositions the model in this direction after spin is applied. Default: `UP`




**Named Anchors:** 

Anchor Name | Position Description
----------- | --------------------
`Y1, Y2, Y3, Y4`     | The four mounting points on the left and right hand sides of the drive, oriented outwards.
`X1, X2, X3, X4, X5, X6` | The six mounting points on the bottom of the drive (if they should be present based on SFF-8301), oriented downwards.
`CONNECTOR END`      | The back of the drive, oriented towards the back.

**Figure 1:** Available anchor points:

<img align="left" alt="sff\_8337() Figure 1" src="images/sff-83XX/sff_8337_fig1.png" width="480" height="360">

<br clear="all" />

**Todo:** 

- The modeled SCA-2 connector is not at all modeled, and could be.

**Example 1:** a basic 3.5" disk drive:

<img align="left" alt="sff\_8337() Example 1" src="images/sff-83XX/sff_8337.png" width="480" height="360">

<br clear="all" />

    include <sff-83XX.scad>
    sff_8337();

**Example 2:** same drive, rotated 180-degrees to show the connector side:

<img align="left" alt="sff\_8337() Example 2" src="images/sff-83XX/sff_8337_2.png" width="480" height="360">

<br clear="all" />

    include <sff-83XX.scad>
    sff_8337(spin=180);

---

