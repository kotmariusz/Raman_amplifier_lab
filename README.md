# Raman Fiber Amplifier Simulator

**Open it online: https://kotmariusz.github.io/Raman_amplifier_lab/**

[![The simulator: a cable cut open, with the power of pump, signal and SBS along the fiber](screenshot.png)](https://kotmariusz.github.io/Raman_amplifier_lab/)

Interactive tool for modeling a Raman fiber amplifier with stimulated
Brillouin scattering (SBS) suppression. The amplifier is described by a
set of coupled power-propagation equations, solved as a boundary value
problem. The same model comes in two forms:

- **Web page** (`index.html`) – runs in the browser, online or offline,
  with nothing to install. Results follow while you type.
- **Jupyter notebook** (`raman_fiber_amplifier.ipynb`) – the Python
  version, solved with `scipy.integrate.solve_bvp`.
  [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kotmariusz/Raman_amplifier_lab/blob/main/raman_fiber_amplifier.ipynb)

**Background.** The topic grew out of my B.Eng. thesis, *Raman gain in optical
fibers* (Wrocław University of Science and Technology, 2024), which used simple
Python scripts to extract gain values; this project is a new, extended tool
built on the same kind of model.

## How to use it

### Online

Open **https://kotmariusz.github.io/Raman_amplifier_lab/** on a computer
or a phone. There is nothing to install.

### Offline

The web page is one file. It needs no internet connection, no
installation and no local server.

1. Get the file. Either click **Save this page** at the bottom of the
   online version, or download this repository (*Code → Download ZIP*)
   and unzip it.
2. Open the file with a double click: `raman-fiber-amplifier.html` if you
   saved the page, `index.html` if you downloaded the ZIP.

The results are the same as online, because your own browser solves the
equations in both cases. The page loads nothing from other servers, and
the values you type are not sent anywhere. Only the button *Copy link
with these values* is missing offline. A saved copy does not update
itself, so save the page again to get a newer version.

### Simulate an amplifier

1. **Choose the pumping:** *Backward*, *Forward* or *Both ends*.
2. **Type the powers that go in** at the two ends of the fiber: signal
   [mW], pump [W] and SBS seed [mW].
3. **Type the data of the fiber** below the picture. The results follow
   while you type. A decimal comma works like a point, the up and down
   keys change a value in small steps, and the gain coefficients can also
   be typed as `4.4e-14`.
4. **Read the result.** The yellow cable shows the power of every wave
   along the fiber. The numbers at its two ends say what comes out.
5. **Find the right length.** *How long should the fiber be?* shows the
   output power against the length and names the length with the strongest
   signal. Drag the yellow marker to choose another one.
6. **Take the data with you.** *Show the numbers* opens a table with two
   buttons that copy all values as CSV.

If the page says that SBS has taken over, the backscattered wave uses up
the pump and almost no signal reaches the end. A shorter fiber, less pump
power or a lower Brillouin gain brings the signal back.

### Find the Raman gain coefficient

1. Measure the signal at both ends of the fiber and the launched pump
   power. Stay below the SBS threshold, because this part leaves SBS out.
2. Type these values and the data of the fiber under *Gain coefficient
   from a measurement*.
3. The page shows `gr` from the full model, next to the value from the
   formula for a weak signal. If you also type the pump power measured at
   the far end (*Pump out*), the page checks whether it fits.
4. *Use this value in the simulator* copies `gr` to the simulator.

### Use the notebook

- **Online:** click the *Open in Colab* badge at the top. Colab already
  has all the required packages.
- **On your own computer:** download this repository, then run

      pip install -r requirements.txt
      jupyter notebook raman_fiber_amplifier.ipynb

  Once the packages are installed, it works without the internet too.

Run the single code cell. It loads the model and shows a control panel,
but computes nothing yet. In the panel, pick a **Mode** and a **Pump
direction**, fill in the fields in their labeled units, and click **Run**
*inside the panel*. You can change values and run it again as often as
you like.

### Put your own copy online

Fork this repository and open *Settings → Pages* in your fork. Set
*Source* to *Deploy from a branch*, choose *main* and */ (root)*, and
save. The page then appears at
`https://<your name>.github.io/<name of the repository>/`.

## Features

- **Manual parameter entry** – every physical and numerical parameter
  (fiber length, attenuation, mode area, gain coefficients, wavelengths,
  powers, solver settings) is entered through text boxes, not sliders.
- **Practical units** – each field uses the unit that field is normally
  quoted in, so you can type numbers directly off a datasheet or a
  measurement instead of converting them by hand:
  - **Pump power(s)** – Watts [W] (typical EDFA pump powers are a few W).
  - **Signal seed power** and **SBS/Brillouin seed power** – milliwatts
    [mW].
  - **Fiber loss** (pump and signal) – dB/km, the standard way fiber
    attenuation is specified on a datasheet (e.g. ~0.2 dB/km near
    1550 nm).
  - Internally, everything is converted to base SI units (W and 1/m)
    before being handed to the solver – the physics is unchanged, only
    the input/display units are more convenient.
  - **Watch out:** one easy mistake when trying to reproduce results
    from [1] is entering the fiber loss straight from the
    datasheet/paper (in dB/km) without converting it to 1/m.
- **Three pumping configurations**:
  - **Forward pumping** – pump co-propagates with the signal, launched
    at `z = 0`.
  - **Backward pumping** – pump counter-propagates the signal, launched
    at `z = L`.
  - **Bidirectional pumping** – pump launched simultaneously from both
    ends, with an independent power [W] set for each end, modeled as
    two separate pump waves whose Raman gain contribution to the signal
    adds together.
- **Two operating modes**:
  1. **Simulate amplifier** – sweeps the fiber length and plots the
     signal power (at the output end) and the SBS power (at the input
     end) as a function of length, with an optional pump-power curve
     (or curves, for bidirectional pumping) showing how the pump
     depletes over the fiber length.
  2. **Extract Raman gain coefficient** – given the measured signal
     power [mW] at both ends of a fiber of known length and the launched
     pump power [W], computes the Raman gain coefficient `gr` (forward
     or backward pumping only):
     - a fast analytic estimate (undepleted-pump / effective-length
       approximation), and
     - a numerically exact value obtained by fitting the full
       pump-depletion-aware propagation model.
- **Numerically robust length sweep** – each length step is solved
  using continuation (warm-started from the previous converged
  solution) instead of a fixed initial guess, with automatic rejection
  of non-converged or non-physical (energy-violating) solver output.

## Web page and notebook

Both use the same equations and give the same results. Compared with the
notebook, the web page adds:

- the power of every wave **inside** the fiber, along `z`, next to the
  output power against the fiber length,
- a marker you can drag to choose the fiber length, and the length that
  gives the strongest signal,
- a scale in W or dBm, and all values as CSV,
- in the gain extraction, an optional check against the measured pump
  power at the far end.

`index.html` has no build step: you can edit it with any text editor. Its
solver is written in JavaScript (the block `<script id="solver">`). It
uses the method of `solve_bvp` [6] on the logarithm of the powers, so a
power can never turn negative. On 237 random amplifiers with forward,
backward and bidirectional pumping it differs from SciPy by at most
0.0003%.

## Physical model

**Forward / backward pumping** (3 coupled waves: signal `Pr`, pump `Pp`,
SBS `Psbs`):

```
dPr/dx   =  (eps*gr*Pp*Pr)/Aeff - (gbeff*Pr*Psbs)/Aeff - alfas*Pr
dPp/dx   =  pump_sign * [ (lambdR/lambdP)*(eps*gr*Pr*Pp)/Aeff
                         + (lambdR/lambdP)*(eps*gr*Pp*Psbs)/Aeff
                         + alfap*Pp ]
dPsbs/dx = -(eps*gr*Pp*Psbs)/Aeff - (gbeff*Pr*Psbs)/Aeff + alfas*Psbs
```

- `Pr` – Raman signal power, always seeded at `z = 0`.
- `Pp` – pump power. `pump_sign = +1` for backward pumping (launched at
  `z = L`), `-1` for forward pumping (launched at `z = 0`).
- `Psbs` – backscattered SBS power, always seeded at `z = L` (it
  counter-propagates relative to the signal).

**Bidirectional pumping** (4 coupled waves: signal `Pr`, forward pump
`Ppf`, backward pump `Ppb`, SBS `Psbs`). Each pump wave attenuates and
depletes along its own direction of travel, but the Raman gain both
provide to the signal and SBS waves adds, since gain only depends on
total local pump intensity:

```
Pp_tot   =  Ppf + Ppb
dPr/dx   =  (eps*gr*Pp_tot*Pr)/Aeff - (gbeff*Pr*Psbs)/Aeff - alfas*Pr
dPpf/dx  = -[ (lambdR/lambdP)*(eps*gr*Pr*Ppf)/Aeff
             + (lambdR/lambdP)*(eps*gr*Ppf*Psbs)/Aeff + alfap*Ppf ]
dPpb/dx  =  [ (lambdR/lambdP)*(eps*gr*Pr*Ppb)/Aeff
             + (lambdR/lambdP)*(eps*gr*Ppb*Psbs)/Aeff + alfap*Ppb ]
dPsbs/dx = -(eps*gr*Pp_tot*Psbs)/Aeff - (gbeff*Pr*Psbs)/Aeff + alfas*Psbs
```

`Ppf` is launched at `z = 0`, `Ppb` is launched at `z = L`. Setting one
of the two pump powers to zero reduces this exactly to the single-
direction model above.

Common parameters: `gr` – Raman gain coefficient [m/W], `gbeff` –
effective Brillouin gain coefficient [m/W], `eps` – polarization
factor, `Aeff` – mode area, `alfap`/`alfas` – fiber attenuation at the
pump/signal wavelength (converted internally from dB/km to 1/m),
`lambdP`/`lambdR` – pump/signal wavelength.

### Finding the Raman gain coefficient (`gr`) by hand

`gr` is the small-signal Raman gain coefficient of the fiber core glass,
first measured in glass fibers by Stolen and Ippen [5]. Singh, Gangwar
and Singh [2] describe Raman amplification with two coupled equations,
one for the signal and one for the pump (their eqs. 24 and 25). In
general these have to be solved numerically. They can be solved by hand
when the signal takes almost nothing from the pump: the pump then only
decays through loss (eqs. 27 and 28), and the signal follows in closed
form (eq. 29). Written with powers:

```
Pr(L) = Pr(0) * exp( eps*gr*P0*Leff/Aeff - alfas*L )
Leff  = (1 - exp(-alfap*L)) / alfap
```

Solved for the gain coefficient, this is the analytic estimate that the
extraction mode gives:

```
gr = Aeff * ( ln(Pr(L)/Pr(0)) + alfas*L ) / ( eps*P0*Leff )
```

`P0` is the launched pump power. The formula is the same for forward and
backward pumping, because only the pump power summed over the whole
fiber counts. It assumes that:

- **The pump is not depleted by the signal.** This matters most. If the
  signal does drain the pump, the estimate comes out too low. Example:
  2 W of backward pump that amplify 6.5 mW to 161 mW in 4.5 km give
  4.09e-14 m/W, while the full model gives 4.40e-14 m/W. This is why the
  extraction mode also runs the numerical fit.
- **The light is steady.** The equations contain no time, so pulses are
  not described.
- **Only the pump and the signal are present.** There is no SBS, no
  second Raman wave and no noise from spontaneous scattering.
- **One mode area describes the overlap** of pump and signal. Intensity
  is power divided by `Aeff`.

The polarization factor `eps` is not part of these equations in [2]. It
is added here, as in [1].

The same equations also give the *threshold* (critical) pump power, at
which the Raman wave that grows from noise becomes as strong as the pump
at the end of the fiber. In a long fiber, where `Leff` approaches
`1/alfap`, it follows Smith's classic result [3]:
`Pcrit ≈ 16 * Aeff * alfap / gr` for forward SRS, with 20 instead of 16
for backward SRS (see also [2], eqs. 34 and 35, and [4], ch. 8). A
measured threshold is therefore a second way to estimate `gr`.

On the coefficient itself, [2] says that it is related to the cross
section of spontaneous Raman scattering, that its spectrum in silica is
broad with peaks near 13 and 15 THz, and that it is about 6e-14 m/W at
1550 nm. The default used here, 4.4e-14 m/W, is the value from [1].

## Notes on the gain-coefficient extraction mode

The numeric fit solves the reduced two-wave (signal + pump, no SBS)
version of the model and root-finds `gr` so that the simulated output
signal power matches your measured value, for the given input signal
power, launch pump power, fiber length, attenuation, mode area, and
pumping direction. It currently only supports forward or backward
pumping (single measured pump end); bidirectional extraction would
need pump measurements at both ends plus a different fit, so the mode
dropdown automatically restricts the direction options when this mode
is selected. If the numeric fit doesn't converge, check that the
measured output power is physically reachable (e.g. not larger than
what the launched pump power could produce), or widen `gr_bounds` in
`extract_gr_numeric()`.

## Default parameters

The default parameter values (4 W pump, ~6.5 mW signal seed, 1651 nm
signal, 1530 nm pump, ~0.2/0.3 dB/km loss, dispersion-shifted fiber)
are based on the Raman amplifier described in [1] below, built for
methane-sensing photoacoustic spectroscopy. With backward pumping they
give the strongest signal, 1.06 W, at 5.2 km. The simulation in [1]
found 1.06 W at 5 km, and the amplifier built there gave 1.1 W with
4.5 km of fiber.

The Brillouin gain of 4e-13 m/W is an effective value for a signal laser
about 4 GHz wide [1]. For a narrow laser it is roughly 100 times larger.

## References

1. R. Bauer et al., "Miniaturized Photoacoustic Trace Gas Sensing
   Using a Raman Fiber Amplifier," in Journal of Lightwave
   Technology, vol. 33, no. 18, pp. 3773-3780, 15 Sept.15, 2015,
   doi: 10.1109/JLT.2015.2443377.
2. Sunil Singh, Ramgopal Gangwar, and Nar Singh, "Nonlinear Scattering
   Effects in Optical Fibers," Progress In Electromagnetics Research,
   Vol. 74, 379-405, 2007. doi:10.2528/PIER07051102
3. R. G. Smith, "Optical power handling capacity of low loss optical
   fibers as determined by stimulated Raman and Brillouin scattering,"
   Applied Optics, vol. 11, no. 11, pp. 2489-2494, 1972.
   doi:10.1364/AO.11.002489
4. G. P. Agrawal, Nonlinear Fiber Optics, 6th ed. Academic Press
   (Elsevier), 2019.
5. R. H. Stolen and E. P. Ippen, "Raman gain in glass optical
   waveguides," Applied Physics Letters, vol. 22, no. 6, pp. 276-278,
   1973. doi:10.1063/1.1654637
6. J. Kierzenka and L. F. Shampine, "A BVP solver based on residual
   control and the MATLAB PSE," ACM Transactions on Mathematical
   Software, vol. 27, no. 3, pp. 299-316, 2001.

## Requirements

The web page needs a browser from mid-2024 or newer. For the notebook see
`requirements.txt`. Its widgets require an environment that supports
`ipywidgets` (Jupyter Notebook/Lab, VS Code's notebook interface with
the Jupyter extension, or Google Colab).

## Licence

Copyright (C) 2026 Mariusz Kot

This project is free software under the
[GNU General Public License](LICENSE), version 3 or any later version. In
short: you may use it for any purpose, change it and share it. If you
share a changed version, it has to stay under the same licence and come
with its source code. There is no warranty.

Everything the project uses allows this:

| Part | Where | Its licence |
|---|---|---|
| IBM Plex Sans and IBM Plex Sans Condensed | embedded in `index.html` | SIL Open Font License 1.1 |
| SciPy, whose `solve_bvp` the web solver follows | `index.html` | BSD 3-Clause |
| NumPy, SciPy, ipywidgets, Jupyter Notebook | needed by the notebook, not included | BSD 3-Clause |
| Matplotlib | needed by the notebook, not included | Matplotlib licence, based on the one of Python |

The typeface keeps its own licence. Its text and the notice of SciPy are
in `index.html`, next to the parts they belong to.

The code was enhanced with AI.
