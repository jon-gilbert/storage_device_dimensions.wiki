# LibFile: sff-85XX.scad

5.25" drive dimensions per SFF-85XX as per 2025/02/01.
See [these SFF specifications](https://www.snia.org/technology-communities/sff/specifications?field_data_field_sff_doc_status=All&combine=sff-85&field_release_date_value_2%5Bvalue%5D%5Bdate%5D=&field_release_date_value%5Bvalue%5D%5Bdate%5D=&items_per_page=20)
for the full set of 5.25" drive dimension specifications.

To use, add the following lines to the beginning of your file:

    include <sff-85XX.scad>

## File Contents

1. [Section: SFF-8501](#section-sff-8501)
    - [`sff_8501_dimensions()`](#function-sff_8501_dimensions) – Return a list of 5.25" drive dimensions
    - [`sff_8501()`](#module-sff_8501) – Model a 5.25" disk drive

2. [Section: SFF-8551](#section-sff-8551)
    - [`sff_8551_dimensions()`](#function-sff_8551_dimensions) – Return a list of 5.25" drive dimensions
    - [`sff_8551()`](#module-sff_8551) – Model a 5.25" optical drive


## Section: SFF-8501

5.25" disk drive dimensions per SFF-8501 rev 1.1 (1995/06/04).
Reference SFF-8501 dimensions from https://members.snia.org/document/dl/25928

### Function: sff\_8501\_dimensions()

**Synopsis:** Return a list of 5.25" drive dimensions

**Usage:** 

- A = sff_8501_dimensions();
- A = sff_8501_dimensions(<a1=82.55>);

**Description:** 

Returns a the dimensions as specified in SFF-8501, defining
a 5.25" disk drive, as list a `A`. All measurements returned are in millimeters.
Reference table 5-1 from SFF-8501 (https://members.snia.org/document/dl/25931):

TABLE 5-1 5.25" DISK DRIVE DIMENSIONS
| Dimension | Millimeters | Inches  |
|-----------|------------:|--------:|
| A 1       | 82.55 *     | 3.250 * |
| A 2       |       *     | .000 *  |
| A 3       |       *     | .000 *  |
| A 4       | 204.72      | 8.060   |
| A 5       | 146.05      | 5.750   |
| A 6       | 139.70      | 5.500   |
| A 7       | 3.05        | .120    |
| A 8       | 79.24       | 3.120   |
| A 9       | 80.30       | 3.161   |
| A10       | 80.20       | 3.157   |
| A11       | 79.24       | 3.120   |
| A12       |             | .000    |
| A13       | 9.91        | .390    |
| A14       | 21.84       | .860    |
* = maximum

![Figure 5-1](images/sff-85XX/sff-8501-figure5-1.png)

Where flagged as "Maximum" in the above table, the dimension may be less than
the stated value (eg for A1, the height of the drive, the drive itself may be
shorter than `82.55`). There aren't any defined minimums.

Note that the presence of A2 & A3 in the above table is *not* reflected in
SFF-8501's table 5-1. That table defines *three* different A1 entries, but only
one value is present in the provided diagram: there is an editor's note within
the specification document addressing this. In this function, `sff_8501_dimensions()`,
A2 and A3 are the same as A1, which can be lowered at the caller's specific requirement.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a1`                 | Set a value smaller than the above-defined maximum. Default: `82.55`


It is an error to specify a value for A1 that is not between `0` and its listed maximum value.

Dimension elements `0` and `12` are set as `undef`, as they do not appear in table 5-1.

**Example 1:** 

    include <sff-85XX.scad>
    A = sff_8501_dimensions();
    echo(A[4]);
    // Yields: ECHO: 202.72

<br clear="all" /><br/>

---

### Module: sff\_8501()

**Synopsis:** Model a 5.25" disk drive

**Usage:** 

- sff_8501();
- sff_8501(<a=undef>, <anchor=CENTER>, <spin=0>, <orient=UP>);
- [PARENT] sff_8501();

**Description:** 

Produces a model of a 5.25" disk drive, according to the dimensions of SFF-8501.

The resulting model is BOSL2-attachable; see https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Attachments for details on how to use this.

**STL:** an example, pre-built STL for `sff_8501()` should be available [here](stls/sff_8501.stl).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a`                  | A list of dimensions from `sff_8501_dimensions()`. Default: `undef`, in which case `sff_8501_dimensions()` will be called and its values used directly
`anchor`             | Translates the model so that the specified anchor point is located at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotates the model this many degrees around the Z-axis after anchoring. Default: `0`
`orient`             | Repositions the model in this direction after spin is applied. Default: `UP`


SFF-8501 does not define connector position information, and there is none provided by `sff_8501()`.

SFF-8501 defines the mounting screw specification as 6-32 UNC 2B, and it requires that
screw mounts must accept at least two threads' worth of engagement at each mount point. For the purposes of this model,
`sff_8501()` uses a diameter of `3.6`, and screw length of `4`.

**Named Anchors:** 

Anchor Name | Position Description
----------- | --------------------
`Y1, Y2, Y3, Y4`     | The four mounting points on the left and right hand sides of the drive, oriented outwards.
`X1, X2, X3, X4`     | The four mounting points on the bottom of the drive, oriented downwards.
`CONNECTOR END`      | The back of the drive, oriented towards the back.

**Figure 1:** Available anchor points:

<img align="left" alt="sff\_8501() Figure 1" src="images/sff-85XX/sff_8501_fig1.png" width="480" height="360">

<br clear="all" />


SFF-8501 does not specify a named designation for the screw mounting points: the names used in the anchors in `sff_8501()` are arbitrary, modeled after those used in SFF-8201.

**Example 1:** a basic 5.25" disk drive:

<img align="left" alt="sff\_8501() Example 1" src="images/sff-85XX/sff_8501.png" width="320" height="240">

    include <sff-85XX.scad>
    sff_8501();

<br clear="all" /><br/>

**Example 2:** a half-height 5.25" bay disk drive using a modified set of dimensions from `sff_8501_dimensions()`:

<img align="left" alt="sff\_8501() Example 2" src="images/sff-85XX/sff_8501_2.png" width="320" height="240">

    include <sff-85XX.scad>
    half_height_drive = sff_8501_dimensions(a1=41.27);
    sff_8501(a=half_height_drive);

<br clear="all" /><br/>

---

## Section: SFF-8551

5.25" optical drive dimensions per SFF-8551 rev 3.3 (1995/07/27).
Reference SFF-8551 dimensions from https://members.snia.org/document/dl/25931

### Function: sff\_8551\_dimensions()

**Synopsis:** Return a list of 5.25" drive dimensions

**Usage:** 

- A = sff_8551_dimensions();
- A = sff_8551_dimensions(<a1=41.53>, <a4=202.80>);

**Description:** 

Returns the dimensions as specified in SFF-8551, defining
a 5.25" optical drive as a list `A`. All measurements returned are in millimeters.
Reference table 5-1 from SFF-8551 (https://members.snia.org/document/dl/25931):

| Dimension |Millimeters| Inches |
|-----------|----------:|-------:|
| A 1       | 41.53     | 1.635* |
| A 2       | 42.30     | 1.665  |
| A 3       | 148.00    | 5.827  |
| A 4       | 202.80    | 7.984* |
| A 5       | 146.05    | 5.750  |
| A 6       | 139.70    | 5.500  |
| A 7       | 3.18      | 0.125  |
| A 8       | 79.25     | 3.120  |
| A 9       | 47.40     | 1.866  |
| A10       | 47.40     | 1.866  |
| A11       | 79.25     | 3.120  |
| A13       | 10.00     | 0.394  |
| A14       | 21.84     | 0.860  |
| A16       | 6.50      | 0.256  |
| A17       | 5.00      | 0.197  |
* = Maximum

![Figure 5-1](images/sff-85XX/sff-8551-figure5-1.png)

Where flagged as "Maximum" in the above table, the dimension may be less than
the stated value (eg for A4, the length of the drive, the drive itself may be
shorter than `202.80`). There aren't any defined minimums.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`a1`                 | Set a value smaller than the above-defined maximum. Default: `41.53`
`a4`                 | Set a value smaller than the above-defined maximum. Default: `202.80`


It is an error to specify a value for A1 and A4 that is not between `0` its listed maximum value.

Dimension elements `0`, `12`, and `15` are set as `undef`, as they do not appear in table 5-1.

**Example 1:** 

    include <sff-85XX.scad>
    A = sff_8551_dimensions();
    echo(A[1]);
    // Yields: ECHO: 41.53

<br clear="all" /><br/>

---

### Module: sff\_8551()

**Synopsis:** Model a 5.25" optical drive

**Usage:** 

- sff_8551();
- sff_8551(<bezel=true>, <button=true>, <anchor=CENTER>, <spin=0>, <orient=UP>);
- [PARENT] sff_8551(<bezel=true>, <button=true>);

**Description:** 

Produces a model of a 5.25" optical drive, according to the dimensions of SFF-8551.

The resulting model is BOSL2-attachable; see https://github.com/BelfrySCAD/BOSL2/wiki/Tutorial-Attachments for details on how to use this.

**STL:** an example, pre-built STL for `sff_8551()` should be available [here](stls/sff_8551.stl).

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`bezel`              | A boolean which, if set to `false`, will produce a model without its front bezel. Default: `true`
`button`             | A boolean which, if set to `false`, will produce a model without a front button. Setting `button` to `true` implicitly sets `bezel` to `true`. Default: `true`
`a`                  | A list of dimensions from `sff_8551_dimensions()`. Default: `undef`, in which case `sff_8551_dimensions()` will be called and its values used directly
`anchor`             | Translates the model so that the specified anchor point is located at origin `[0,0,0]`. Default: `CENTER`
`spin`               | Rotates the model this many degrees around the Z-axis after anchoring. Default: `0`
`orient`             | Repositions the model in this direction after spin is applied. Default: `UP`


SFF-8551 does not define connector position information, and there is none provided by `sff_8551()`.
SFF-8551 also does not define screw thread pitch for the eight mounting positions, only general positioning information. However, it does require that
screw mounts must accept at least two threads' worth of engagement at each mount point. For the purposes of this model, the assumption is a
thread pitch of `1` making the minimum depth `2`; `sff_8551()` uses a screw length of `4`.
SFF-8551 also does not define the dimensions of the forward button beyond its protruding distance relative to the front of the drive bay. `sff_8551()` makes
a generalized assumption regarding the button's size and placement.

**Named Anchors:** 

Anchor Name | Position Description
----------- | --------------------
`Y1, Y2, Y3, Y4`     | The four mounting points on the left and right hand sides of the drive, oriented outwards.
`X1, X2, X3, X4`     | The four mounting points on the bottom of the drive, oriented downwards.
`CONNECTOR END`      | The back of the drive, oriented towards the back.

**Figure 1:** Available anchor points:

<img align="left" alt="sff\_8551() Figure 1" src="images/sff-85XX/sff_8551_fig1.png" width="480" height="360">

<br clear="all" />


SFF-8551 does not specify a named designation for the screw mounting points: the names used in the anchors in `sff_8551()` are arbitrary, modeled after those used in SFF-8201.

**Example 1:** a basic 5.25" optical drive:

<img align="left" alt="sff\_8551() Example 1" src="images/sff-85XX/sff_8551.png" width="320" height="240">

    include <sff-85XX.scad>
    sff_8551();

<br clear="all" /><br/>

**Example 2:** a roughly-carved-out 5.25" drive bay mount:

<img align="left" alt="sff\_8551() Example 2" src="images/sff-85XX/sff_8551_2.png" width="320" height="240">

    include <sff-85XX.scad>
    diff()
      sff_8551(button=false)
        up(2)
          attach(CENTER)
            tag("remove")
              cuboid([140, 203, 42])
                attach(FWD, BACK)
                  cuboid([140, 10, 30]);

<br clear="all" /><br/>

**Example 3:** a half-depth 5.25" bay drive using a modified set of dimensions from `sff_8551_dimensions()`:

<img align="left" alt="sff\_8551() Example 3" src="images/sff-85XX/sff_8551_3.png" width="320" height="240">

    include <sff-85XX.scad>
    short_drive = sff_8551_dimensions(a4=100);
    sff_8551(a=short_drive);

<br clear="all" /><br/>

---

