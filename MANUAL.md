# TRAEKT

**TWIN PINKS TRAEKT** is a spatial waveform generator for VCV Rack. Two
independently moving points travel along a generated three-dimensional
trajectory, and their X, Y and Z coordinates become six output voltages. Each
point has its own frequency: one can be an LFO while the other runs at audio
rate. Rotation turns the trajectory; Spatial Fold reshapes it.

## Ports

The upper row of sockets is point 1, the lower row point 2.

| Port | Function |
|---|---|
| **FREQ** | Frequency CV, 1 V/oct; adds to the frequency set for that point |
| **TRIG** | Resets that point to the position set by POS |
| **MOD** | Modulation input; its destination and depth are selected separately for each point |
| **X** | X-coordinate output |
| **Y** | Y-coordinate output |
| **Z** | Z-coordinate output, or a combination of X and Y selected in Third Wave |

Output level and waveform depend on the figure, its orientation, Fold and
modulation, so neither is fixed from shape to shape. Normalization, on by
default, holds each output at ±5 V with no DC offset.

## Controls

Buttons choose which field to edit; the encoder changes its value. Drag the
encoder vertically or use the mouse wheel. The selected field is highlighted on
the screen.

The upper buttons are FOLD, NEW SHAPE and ROTATE; the lower ones are point 1,
VIEW and point 2. The centre buttons act at once; the outer ones choose what the
encoder edits.

| Control | Function |
|---|---|
| **NEW SHAPE** | Generates another figure using the selected Shape Algo |
| **VIEW** | Switches between Space and Waves |
| **ROTATE** | Selects the rotation speed field; pressing it again starts or stops automatic rotation |
| **Point 1 / Point 2 buttons** | Select a point; repeated presses cycle through FREQ, POS, MOD and DEPTH |
| **FOLD button** | Selects the shared base Fold field |

The corresponding fields at the top and bottom of the screen are also clickable.

### Point fields

| Field | Range | Function |
|---|---|---|
| **FREQ** | 0.01–10240 Hz | Laps around the trajectory per second; defaults: point 1 = 0.60 Hz, point 2 = 0.04 Hz |
| **POS** | 0–99% | Position on the trajectory to which TRIG returns the point; defaults: 0% and 50% |
| **MOD** | TM / FM / XM / RM / EM / AM / PM | Selects the destination of that point’s MOD input |
| **DEPTH** | 0–100% | Sets the modulation amount; default: 0% |

As with other Rack knobs, hold **Cmd** (Ctrl on Windows/Linux) while adjusting FREQ
for finer increments; hold **Shift** to turn the encoder faster. When selecting a MOD
type with the encoder, turn through the selection interval until the next type
appears; the selection deliberately changes more slowly than other fields.

POS sets the reset location, not the current position of a freely running point.
Changing POS alone does not restart it.

### Fold and rotation

**FOLD** ranges from **×1 to ×5**. At ×1 the figure is unchanged. Increasing it
expands the figure and folds it back through its radial boundary. The X, Y and Z
waveforms change together because their source geometry changes.

Fold is shared by both points and is set by the control only.

**ROTATE** ranges from **×0 to ×20**, with ×1 as the default. A new module starts
with rotation running. This is a rotation speed multiplier, not an oscillator
frequency. Setting it to ×0 stops automatic rotation. Stopping rotation does not
stop either point.

In **Space**, drag the figure to change its orientation by hand. Automatic
rotation continues from the adjusted orientation.

## Trigger and hard sync

Each TRIG input works independently. A rising signal crossing **1 V** resets
its point to POS. It must fall to **0.1 V** or below before another rising edge
can trigger a reset. Holding a gate high does not hold or stop the point.

At low rates, TRIG restarts a modulation contour. At audio rates it gives hard
sync: repeated resets cut the trajectory short, and the section between them
becomes the waveform. The point keeps looping after a reset.

## Modulation

Patch a signal into the MOD input of the point being modulated, select its MOD
type and raise DEPTH. At 0% the input has no effect.

The points are not internally connected to each other’s MOD inputs. To make one
modulate the other, patch a cable; both directions at once are fine. Any other
CV or audio source works the same way.

The depth figures below assume a modulation signal of **±5 V**. The MOD input
accepts up to **±10 V**; anything beyond that is limited.

| Type | Behaviour |
|---|---|
| **TM** | Timbre modulation, as on Buchla oscillators: the MOD signal drives a wavefolder on that point’s outputs. The figure itself is not changed. At 100% depth, +5 V folds the signal up to five times; −5 V inverts it and folds it up to three times. |
| **FM** | Linear through-zero frequency modulation. At 100% depth, ±5 V produces a deviation of ±10 times the point’s base frequency. |
| **XM** | Ring modulation by the rectified MOD signal, with the carrier removed. The sidebands sit at even multiples of the modulator frequency, so XM is an octave higher and denser than RM. DEPTH crossfades from the unmodulated signal to the full effect. |
| **RM** | Ring modulation. Crossfades from the unmodulated signal to multiplication by the bipolar MOD signal. At full depth, negative modulation reverses output polarity. |
| **EM** | Even-harmonic modulation. DEPTH crossfades from the plain point to its even harmonics multiplied by the MOD signal. In between, positive MOD voltage strengthens the even harmonics and negative voltage weakens them, so a slow modulator sways the timbre; at full depth the result behaves like ring modulation of the even harmonics alone. |
| **AM** | Crossfades from the unmodulated signal to multiplication by a unipolar version of the MOD signal. |
| **PM** | Phase modulation. The MOD signal shifts the point’s position along the figure instead of its speed. At 100% depth, ±5 V moves the point ±1.5 laps. |

Through-zero FM can slow a point to a stop and reverse its direction without
resetting its position.

Modulation works on one point only: modulating point 1 never changes the
outputs of point 2, and vice versa.

## Screen

**Space** shows the trajectory, its orientation and the two moving points.
The large pink marker is point 1, the smaller light one point 2.

**Waves** shows the three coordinate waveforms for the current shape, orientation
and base Fold setting, with markers for both points. The third trace follows
the Third Wave setting. The **pp** readout gives the peak-to-peak voltage of the
displayed curve. Dragging a point’s position marker changes its POS.

The display is not an oscilloscope of the final outputs: the curves leave out
each point’s MOD-input processing. Audio and CV run independently of the screen
refresh rate.

## Menu (right-click)

### Shape Algo

* **Harmonic** — curves built from combinations of harmonics.
* **Lissajous** — sinusoidal motion along the three axes.
* **Torus Knot** — closed paths around a torus.
* **Closed Spline** — smooth paths through generated control points.
* **Chaos Capture** — a captured section of chaotic motion formed into a closed path.

Selecting an algorithm sets which generator NEW SHAPE will use.

### Output

* **Off (raw projection)** — keeps the raw projected coordinates, DC offset and
  all.
* **Centering (no DC offset)** — subtracts each output’s mean so it sits around
  zero.
* **Normalization (±5 V per axis)** — scales each output so its peaks sit
  exactly at ±5 V.
* **Normalization centered (±5 V, no DC offset)** — default. Scales each output
  to the same ±5 V swing and then removes its DC offset.

Centering matters when an output drives an audio-rate modulator, where a DC
component biases the destination. It is not exact: while Fold or rotation move
quickly, the mean still drifts.

Normalization brings X, Y and Z to the same level no matter how far the figure
reaches along each axis. Only the level changes; the waveform and its harmonics
stay as they are. With the centered variant an asymmetric waveform can reach a
little beyond 5 V on one side.

The CMP, AND and XOR settings of Third Wave already produce fixed ±5 V levels
and are left alone.

### Third Wave

This setting affects both Z output sockets. X and Y remain unchanged.

| Mode | Signal at Z |
|---|---|
| **Z** | Z coordinate; default |
| **AVG** | (X + Y) / 2 |
| **DIFF** | (X − Y) / 2 |
| **MIN** | Lower instantaneous value of X and Y |
| **MAX** | Higher instantaneous value of X and Y |
| **CMP** | Positive when X ≥ Y; negative otherwise |
| **AND** | Positive when both X and Y are positive; negative otherwise |
| **XOR** | Positive when exactly one of X and Y is positive; negative otherwise |

## Patches and presets

Rack patches and module presets save the figure’s algorithm and seed, the field
values, the orientation and the menu options. That is enough to rebuild the same
figure — there is no separate waveform file to keep track of. Where the two
points happen to be along the trajectory is not saved.

---

© TWIN PINKS. Concept and development by Stepan Chernov.
