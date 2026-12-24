# Magnetic Field and Compass

An interactive classroom simulation of how iron objects distort the Earth's magnetic field and deflect a compass needle, in English and Slovak.

**Open:** https://radovargic.github.io/magneticke-pole-a-kompas/ (Slovak: [?lang=sk](https://radovargic.github.io/magneticke-pole-a-kompas/?lang=sk))

- Drag the objects and the compass over an area of 12 m × 8 m.
- Six cross-section shapes, solid or hollow, with adjustable size, rotation, wall thickness and relative permeability.
- Adjustable horizontal component of the Earth's field and direction of geomagnetic north.
- The density of the field lines corresponds to the magnitude of the magnetic flux density B.

Everything runs in the browser, with no server and no libraries. To run it locally, open `index.html`.

## Model

The 2D equation ∇·(μ∇φ) = 0 is solved with the finite volume method on a 241 × 161 grid, using conjugate gradients preconditioned with incomplete Cholesky factorisation.
Field lines are contours of the flux function computed from the fluxes through the cell faces.

## Accuracy and limitations

- Around a solid cylinder 2 m in diameter, the field differs from the analytic solution for unbounded space by about 5–6%, mainly because a uniform field is prescribed at the edges of the area.
- The field inside a cavity is overestimated compared with the analytic solution: by about 40% for a 0.1 m wall and about 13% for a 0.5 m wall.
- Objects are infinitely tall columns. The model leaves out saturation, remanence and the motion of the needle over time.

## Install and offline use

The web version is a PWA. In Chrome on Android, open the menu ⋮ → **Add to Home screen** → **Install**. After the first visit it also works without a connection.
Files available offline are listed in `sw.js`; add any new app file there.
