# PARSEC 1.5 FDET-AFM Implemented Version

Modified by Dingxin Fan.

This repository provides a full packaged copy of the PARSEC 1.5 source tree
with FDET-based AFM simulation support implemented.

## Package

- `parsec1.5_DF.tar.gz`

The package contains the full `parsec_1.5` directory used for this development
version, including the added FDET/AFM documentation file:

- `parsec_1.5/README_FDET_AFM_DF.md`

## Added Functionality

This version adds support for FDET-based AFM simulation workflows, including:

- External frozen-sample `pot.dat` field reading.
- AFM/FDET `pot.dat` output.
- Non-additive kinetic-energy and kinetic-potential terms.
- FDET input keywords and data structures.
- FDET corrections in SCF potential updates, Hartree/XC handling, total energy,
  and force calculations.
- Slab-periodic FDET support with external point charges.
- Stampede3-oriented build configuration updates.

## Update 2026-12-16 (4)

- Frozen sample orbitals with a slab sample (entry 43): the Pauli term from the
  frozen sample orbitals (`fdet_projection`, PK form `fdet_projection_pk`)
  now also reads the orbitals of a slab spot run (Gamma point only, real,
  spin-unpolarized). They are mapped onto the tip sphere periodically, like
  `pot.dat`. The tip sphere must fit in one cell (error 646 otherwise). New
  keyword `fdet_projection_occ_min` (default 1e-6, as before): only sample
  states with a larger occupation are projected out; use 0.5 for metal slabs
  with an electron temperature.
- Tested on Stampede3 (software test against full DFT): Cu(110)-(2x1)O with a
  CO tip, 4 sites x 23 heights. With `fdet_projection_occ_min 0.5` the rms
  error of the vertical force over 2.3-4.8 A is 0.12 nN (kinetic functional
  pb: 0.22 nN), the attractive well is reproduced and the AR-O / AR-Cu force
  order agrees with full DFT (pb has it reversed). With 1e-6 the partly
  occupied Fermi-level states make the tip too repulsive (0.38 nN).

## Update 2026-12-16 (3)

- Slab and wire ionic potential (entry 42): the local pseudopotential is made
  short-ranged with a Gaussian charge, charge*erf(d/sigma)/d, with the limit
  value used only for d == 0. An atom on a grid point is at d = 0 or, after
  rounding, at d ~ 1e-15, and there `my_erf = 1 - my_erfc(x)` kept only one or
  two digits, so the potential at that grid point was off by several percent
  and the total energy by about 10 mRy (for a CO molecule, which of the two
  values came out depended on the height). `my_erf` is now the intrinsic `erf`
  and the limit is used below 1e-10 bohr. Clusters and bulk were not affected.
  Tested on Stampede3: a CO moved by whole grid steps keeps its energy
  (within 4e-5 Ry over 2 bohr, before: 10 mRy jumps); other runs unchanged.
- Wire check: the Si2 wire of the test suite computed as a wire and as a bulk
  supercell agrees to 0.07 mRy. The test-suite wire references (PARSEC 1.3.4
  and 1.4) used grids shifted by half a step; PARSEC 1.5 uses no shift when
  symmetry is off. With `grid_shift 0.5 0.5 0.5` they are reproduced to 0.8
  and 0.03 mRy.

## Update 2026-12-16 (2)

- Slab FDET runs may again carry the sample ions as point charges (entry 41),
  so the tip can be computed in the whole slab cell (the PARSEC 1.4 way) as
  well as in its own sphere. The slab point-charge Ewald sum had been carried
  over, but the input check of PARSEC 1.5 stopped every periodic run with
  `add_point_charges`. Now `boundary_conditions slab` with
  `potential_field true` accepts point charges; they enter only the ion-ion
  Ewald sum (the electrons feel the sample ions through `pot.dat`). Other
  periodic runs with point charges still stop. Tested on Stampede3: tip in the
  whole cell and tip in its own sphere give the same energy differences
  (heights and lateral steps) to 5e-6 Ry.
- Note: in slab and wire runs an atom sitting on a grid point (up to
  rounding) could give one of two energies about 10 mRy apart; fixed in the
  next update (entry 42).

## Update 2026-12-16

- Grid spacing per direction (entry 39): new keywords `grid_spacing_x`,
  `grid_spacing_y`, `grid_spacing_z` (default `grid_spacing`). Confined
  (cluster) grids may now have different spacings in x, y and z (Hartree
  boundary values per direction; symmetry is switched off for such clusters).
  Periodic directions get the entry 38 rule per direction. The FDET tip sphere
  works on such grids, so a slab HR-AFM run can use any rectangular cell with
  x and y spacings and lateral steps of their own. Cluster `pot.dat` and
  `parsec.dat` headers carry the y and z spacings after `rmax`; old files are
  still read. Inputs without the new keywords behave as before.
- FDET tip sphere on a slab spot (entry 40): the 2D-Ewald structure factor
  array is now stored with 1-based indices. Intel ifx 2024.0 at -O2/-O3
  miscompiled the old array (negative lower bounds in two dimensions): the
  sample electron charge per cell came out about 0.07 instead of 10, so the
  long-range energy E_long missed the electron sheet, which adds a large term
  linear in the tip height. Builds with gfortran were not affected. If you
  built an earlier version with ifx and ran slab-spot tip-sphere jobs, check
  the line `FDET tip sphere: sample ion and electron charge per cell` in
  parsec.out: for a neutral slab the two numbers must be equal. Tested on
  Stampede3: electron charge 10.000 in all runs, both Ewald parameters give
  the same E_long to 1e-10 Ry, and a rectangular cell gives the same tip
  energies (to 2e-8 Ry) with x and y exchanged.

## Update 2026-12-15 (2)

- Periodic grids (entry 38): the final grid spacing is now never larger than
  `grid_spacing`. PARSEC needs an even number of points per lattice vector and,
  with symmetry, points that the fractional translations map onto points (for
  diamond a multiple of 4); it used to take the allowed number whose spacing is
  not smaller than requested, so the grid could only get coarser. Si diamond at
  0.40 bohr had 16 points with symmetry and 18 without, which made the two runs
  differ by 2 mRy; with the same number of points they agree to 0.03 mRy. Now
  the spacing is the largest allowed one that is not larger than requested, and
  parsec.out says so. Built and tested on Stampede3.

## Update 2026-12-15

- `martins_kb` pseudopotentials may now have up to 16 channels per atom type
  (entry 37 in `parsec_1.5/SOURCE_CHANGES.md`; was 8). PseudoDojo files with an
  f channel have two projectors for each of s, p, d and f plus the local
  channel, 9 channels in all, and stopped with "More than 4 pseudopot.
  components" (Cs, La, Lu and the 5d metals Hf to Pt). The error message now
  states the channel count and the limit. Built on Stampede3, the test runs of
  these 10 elements are queued.

## Update 2026-12-13 (4)

- New pseudopotential format `martins_kb` (entry 36 in `parsec_1.5/SOURCE_CHANGES.md`):
  several Kleinman-Bylander projectors per angular momentum, as in ONCVPSP files
  (for example PseudoDojo). Until now PARSEC allowed one projector per l, which
  makes accurate semicore files for the 3d metals impossible. A converter from
  UPF is in the pseudopotential tools (`upf2kb.py`).
- Check against ONCVPSP itself (software test): isolated Ne and Mg atoms give the
  same total energy to 0.3 and 1 mRy, O eigenvalues agree to 0.05 mRy.
  Crystal tests of the 3d metals with these files are running.

## Update 2026-12-13 (3)

Bug fixes in PARSEC 1.5 itself (entries 32 to 35 in
`parsec_1.5/SOURCE_CHANGES.md`). All checked on Stampede3 (software tests).

- Bulk with symmetry (entry 32): g-vectors with a component at the Nyquist
  limit got the phase of their mirror image when placed into the FFT box. Bulk
  runs with symmetry now give the same energy as without (MgO: 57 meV apart
  before, now equal to 1e-8 Ry).
- White-Bird functional (`wb`) with symmetry (entry 33): the divergence in the
  wb potential now transforms the vector field with the symmetry operations.
  F2 with and without symmetry: equal energy and force (13 meV apart before).
- Spin-orbit (entry 34): perturbative spin-orbit (`so_psp`) and spinor
  calculations (`so_from_scratch`) run again. A missing d-channel gave NaN, the
  spinor Hamiltonian used the old matrix-vector code, and the spin-orbit force
  had the wrong sign, wrong gradients of the complex spherical harmonics and a
  missing term. Bi2: the force now agrees with the finite difference of the
  energy to 0.2 mRy/bohr (as without spin-orbit); FDI works with spin-orbit.
  The perturbative result depends on `states_num` (its basis is the scalar
  states, the top ones not converged); use `so_from_scratch` for energies and
  forces.
- White-Bird functional with spin polarization (entry 35): the gradient parts
  of the potential were not the derivative of the energy for
  `spin_polarization true` (and every spinor run). A closed-shell Bi2 was
  12.5 mRy lower without spin polarization than with it, and its force was off
  by 13 mRy/bohr. Now both give the same energy, and Bi2 and triplet O2 forces
  agree with the energy to 0.2 mRy/bohr.
- Note for force checks: `Etot` has no -TS term, so with partly filled levels
  its finite difference is not the force; use a low `fermi_temp`.

## Update 2026-12-13 (2)

- Finite difference interpolation now also works with symmetry
  (`ignore_symmetry false`, entry 30 in `parsec_1.5/SOURCE_CHANGES.md`). The
  interpolation cells live on the full grid; each MPI rank gathers the values
  it needs through the symmetry characters and one exchange per matrix-vector
  product. PARSEC uses grid symmetry only for orthogonal cells, where the
  symmetry operations permute the grid axes, so the result is exact.
- Tests on Stampede3 (software tests): N2, F2 and O2 molecules, an N2 wire and
  rock-salt MgO give the same energy with and without symmetry on the same grid
  (to 1e-8 Ry, forces to 1e-6 Ry/bohr), with 1, 4 and 16 MPI ranks. A compiler
  problem (Intel ifx 2024.0 at -O3 with AVX-512 lost a periodic index wrap in
  one loop) was found and worked around on the way.
- The spin-orbit projectors get the same interpolation (entry 31), and the
  spinor code path is prepared. PARSEC 1.5 itself does not run spin-orbit
  calculations at present (spinor runs stop in the input check, perturbative
  spin-orbit stops in the Fermi-level search), so this part is untested.
- Found on the way, not caused by FDI: without FDI, bulk runs with symmetry
  and runs with the White-Bird functional (`wb`) and symmetry differ from the
  same runs without symmetry (MgO 57 meV, F2 13 meV); keep
  `ignore_symmetry true` for those until this is fixed.

## Update 2026-12-13

- Finite difference interpolation of the local pseudopotential now also works
  for wires, slabs and bulk crystals, with k-points and with non-orthogonal
  cells (entry 29 in `parsec_1.5/SOURCE_CHANGES.md`). For bulk, PARSEC builds
  the ionic potential in reciprocal space; with FDI only the smooth long-range
  part is kept there and the short-range part acts through the interpolation.
  With k-points the interpolation weights carry the Bloch phases. Restrictions
  left: `ignore_symmetry true`, no spin-orbit.
- Tests on Stampede3 (software tests): a molecule moved across a grid cell in
  a wire or slab cell gives the same energy variation as the same molecule as
  a cluster (H2O: 215 meV without FDI, 3 meV with `fdi_order 12`); rock-salt
  MgO moved rigidly: 71 meV without FDI, 20 meV with it (bulk PARSEC's local
  potential is band limited already, so the gain is smaller); forces agree
  with the energy derivative to 0.06 mRy/bohr with and without k-points;
  4 and 16 MPI ranks give the same energy. With LDA the remaining variation of
  an O atom is 0.3 meV (186 meV without FDI); with PBE it is about 2 meV, which
  comes from the gradient terms on the grid, not from the pseudopotential.
- F2 with FDI at h = 0.15, 0.20, 0.22 and 0.30 bohr: bond length within
  0.03 % and frequency within about 2 % of each other.

## Update 2026-12-12

- Finite difference interpolation (FDI) of the pseudopotential, after Roller,
  Rappe, Kronik and Hellman, J. Chem. Theory Comput. 19, 3889 (2023)
  (entries 27 and 28 in `parsec_1.5/SOURCE_CHANGES.md`). The orbitals are
  interpolated (Lagrange polynomials along the grid axes) to sub-points of
  each grid cell, where the pseudopotential is evaluated; this removes most
  of the "egg-box" error, i.e. the change of the energy when atoms move
  relative to the grid. Both the Kleinman-Bylander projectors
  (`potential/nonloc.F90`) and the local pseudopotential (new
  `potential/fdi_local.F90`, applied in `math/matvecMP.f90z`, forces in
  `fdil_force`) are treated.
- Input (off by default): `fdi_order 12` (interpolation order, even, up to
  `expansion_order`), `fdi_points 2` (sub-points per grid spacing and
  direction). Optional: `fdi_local false` (projectors only), `fdi_tensor true`
  (tensor-product stencil for the projectors), `fdi_local_width` (width of
  the erf split of the local potential, default 1.75 grid spacings). The
  local part needs cluster boundary conditions and `ignore_symmetry true`;
  spin-orbit is not supported.
- Tests on Stampede3 (software tests): one O atom moved across a grid cell at
  h = 0.2835 bohr: energy variation 186 meV without FDI, 2.1 meV with
  `fdi_order 12`; forces agree with the energy derivative to 0.03 mRy/bohr
  (`correlation_type wb`); 1, 4 and 16 MPI ranks give the same energy to
  2e-10 Ry. O2, N2 and F2 bond curves at h = 0.30 bohr: without FDI the bond
  lengths are off by up to 6 % and the frequencies by up to 130 % (grid
  noise); with FDI they agree with h = 0.15 bohr results to about 0.2 % and a
  few %, at 10-20 % extra cost per run.

## Update 2026-12-11

- Restart from an HDF5 file (`use_hdf5 true`, `restart_run true`, builds with
  `-DUSE_HDF5`) with spin polarization (entry 25 in
  `parsec_1.5/SOURCE_CHANGES.md`). The restart did not read the spin-down
  potential and the two spin densities: HDF5 refused the read ("selection +
  offset not within extent"), and each task group only read the potential of
  its own spin. An O2 restart then started 12.6 Ry off and, depending on the
  number of MPI ranks, converged slowly, stopped with an error, or hung.
- Fix (`io/hdf5_restart_run.F90`): the Hartree potential, the SCF potential
  and the density of both spins are read by every rank, each through the
  dataspace of its own dataset. With one spin nothing changes.
- Symmetry (`io/hdf5_wfnsave.F90`, `io/hdf5_restart_run.F90`): wave functions
  in the HDF5 file are now written and read with each representation's own
  number of states instead of `states_num/nrep`. This part of the code is only
  used when wave functions are saved (`save_wfns = .true.` in
  `hdf5_wfnsave.F90`; the source has `.false.`), so the note in the
  2026-12-09 update about `use_hdf5` with symmetry no longer applies.
- Tests on Stampede3 (N2, O2 triplet, H2O; symmetry on and off; `chebdav` and
  `chebff`; 1 and 16 MPI ranks; restart from the final file and from the file
  written after SCF step 4): no HDF5 error, and every restart reaches the
  energy of the uninterrupted run within 1.1e-8 Ry.
- Two things to know about restarts, not changed here. (1) The HDF5 file holds
  no wave functions, so with `eigensolver chebff` (the default) a restart
  needs about as many SCF steps as a new run; with `chebdav` it continues in a
  few steps. (2) A cluster is recentred only in a new run, so give centred
  coordinates when a cluster run is to be restarted.
- HDF5 restart files, only the newest two are kept (entry 26). Before, every
  write made a new file `parsec_moveNNNNN_iterNNNNN.h5` and none was removed
  (one file per SCF step with `save_intermediate_charge_density true`). Now a
  file is written under a temporary name, gets its final name only after all
  ranks have closed it without an HDF5 write error, and then the files older
  than the newest `hdf5_keep_files` are removed. New input keyword
  `hdf5_keep_files` (default 2, so a run killed during a write still has a
  complete file; 0 keeps all files as before). PARSEC lists the files it
  keeps in `parsec_restart_h5.list` and only removes files named there.
- `restart_run true` no longer needs a copy named `restart.h5`: if that file
  exists it is used as before, otherwise the newest kept file is taken.
- Tests on Stampede3 (file counts with `hdf5_keep_files` 2, 1, 3, 0; restart
  from the newest file; runs killed after 8, 11 and 14 s, two of them during
  a write; a blocked write; BFGS relaxation over several atom moves): the
  expected files are left in every case, and every restart reaches the
  energy of the uninterrupted run within 1.4e-8 Ry.

## Update 2026-12-09

- Crash, hang or silently wrong results with symmetry (entry 24 in
  `parsec_1.5/SOURCE_CHANGES.md`). With `ignore_symmetry false` every
  irreducible representation is diagonalized on its own, and PARSEC 1.5 gave
  each representation only `states_num/nrep` states (at least 1) in the first
  diagonalization. Small molecules (dimers, D2h) then got 1 or 2 states per
  representation; `chebdav` raised its subspace above the size of the
  wave-function array and wrote past its end. On Windows this crashed with
  SIGSEGV, on Stampede3 (Intel MPI) the run hung with no output. Where no crash
  happened, the density could miss occupied states of a representation without
  any message (N2 with 8 states: -38.36 instead of -39.75 Ry).
- Fix (`solvers/eigval.F90`, `solvers/chebdav.f90z`, `scf/newrho.F90`,
  `scf/calcden.f90z`): the first diagonalization uses enough states per
  representation (plus a buffer, and representations that are full are
  diagonalized again), `chebdav` never uses more columns than its array has,
  and the density sums over each representation's own states. Without symmetry
  nothing changes.
- Tests: N2, O2 (spin-polarized) and H2 dimers with symmetry now finish with 4,
  8 and 16 MPI ranks (Windows and Stampede3) and agree with the same runs
  without symmetry to 1e-9 Ry; earlier test cases are unchanged.

## Update 2026-12-08

- Endless loop in the eigensolver (entry 23 in `parsec_1.5/SOURCE_CHANGES.md`):
  when a vector is numerically in the span of the previous ones (or zero),
  `orth_normal` and `dgks` replace it by a random vector and project again.
  The random vector came from `random_Nvector`, which puts the same seed
  (`rng_seed` + MPI rank) on every call, so the replacement was the same vector
  each time and the projection failed forever. Two fcc Pu crystal runs hung for
  10 hours in this loop, writing ~14 GB per MPI rank of "my_seed" lines into
  the out.* files.
- The retry paths now call a new routine `random_Nvector_next`, which draws the
  next numbers of the running random stream (no re-seeding), so every retry gets
  a different vector. The initial random vectors are unchanged, so every run that
  never needs a retry gives the same result as before.
- Checked on 2026-12-08 (Windows, gfortran 16.2): test_suite TierI/0d_H2 gives
  -2.2849117534 Ry; an H2 cluster, an h-BN slab and an fcc Cu cell give the same
  energies as the previous build (to the last digit at equal OpenMP thread
  count). On Stampede3 (Intel 2024.0) the two Pu runs that hung for 10 hours now
  finish in 8-10 minutes, and a Pu run that finished with the old build gives the
  same energy within 3e-8 Ry (the SCF criterion is 1e-6 Ry).

## Update 2026-12-07

- Cube files of skewed cells (entry 22 in `parsec_1.5/SOURCE_CHANGES.md`):
  `output_grid_data` wrote the cube origin in grid coordinates, i.e.
  (shift + n_min) * step along each normalized lattice vector. For a cluster or an
  orthogonal cell this is the Cartesian origin. For a skewed cell, such as a
  hexagonal slab or an fcc primitive cell, it is not, and programs that read the
  cube (VESTA, Henkelman's bader) placed the grid up to half a cell beside the
  atoms. In a Cu(111) 2x2 slab the shift was 2.5 bohr, and the Bader charges were
  wrong. The origin is now written in Cartesian coordinates, and the first line of
  the cube reads "Cubefile created from PARSEC calculation (Cartesian origin)".
  The calculation itself is unchanged.
- Bader results from cubes of skewed cells written by earlier versions should be
  recomputed, or the origin corrected first: the Cartesian origin is
  sum_i (o_i / |a_i|) a_i, where o is the written origin and a_i are the cell
  axes. Clusters and orthogonal cells are not affected.
- Checked on 2026-12-07 on an H2 cluster, a hexagonal h-BN slab and an fcc Cu
  primitive cell, on Windows (gfortran 16.2) and Stampede3 (Intel 2024.0):
  - Energies and data values are identical to the previous build.
  - The density now sits on the atoms (0.02 bohr instead of 1.2-1.7 bohr).
  - Henkelman's bader on the new cubes gives the same charges as the corrected
    old ones.
  - test_suite TierI/0d_H2 still gives -2.2849117534 Ry.

## Update 2026-12-06

The package is now the current development source (the tree behind the
PARSEC-Edge desktop app and the Stampede3 build). Every change to the PARSEC 1.5
source is documented, with the reason, what changed and the test result, in the
new file `parsec_1.5/SOURCE_CHANGES.md` (entries 1-21; entry 22 on 2026-12-07, entry 23 on 2026-12-08). Main additions since
2026-10-21:

- Tip sphere: the frozen sample outside the tip sphere now enters through its
  far field, with multipoles up to l = 32 for the Hartree boundary values
  (entries 10, 11).
- New non-additive kinetic functional `kinetic_energy_functional smp` (12).
  Experimental option: in our tests (H2 and CH4 through a graphene pore) it
  did not improve on `pb`, and the CH4 case did not converge, so it is not
  recommended for production runs.
- Pauli repulsion by projection onto the frozen sample orbitals
  (`fdet_projection`, 13), also in the orthogonalized pseudo-orbital (PK) form
  (`fdet_projection_pk`, 16); sample atoms can carry their non-local
  pseudopotential inside the tip sphere (`fdet_sample_types`, 15), also on slab
  spots (18).
- Tkatchenko-Scheffler dispersion: `correlation_type wb` accepted and per-atom
  TS data printed (9), slab boundary conditions (19), and a bug fix (21): the
  Hirshfeld weights were summed over MPI ranks, which corrupted atom 1's volume
  in every run on more than one rank (the same line is in the original PARSEC
  1.5), and they were not rebuilt after atom moves (manual moves, relaxation,
  MD). Both are fixed.
- `move_rho_atom_update`: start density after an atom move from the atomic
  superposition difference, fewer SCF steps in full-DFT tip scans (20).
- Fourier filtering for cluster runs and `local_filter_only` (5, 6), spline of
  the atomic density in the local force (7), `cubic_spline` true by default (2),
  double-grid fixes (3, 4), `restart_run` closes `parsec.dat` (17), smaller
  fixes (1, 8, 14).
- Build configurations for Stampede3 (`make.stampede3_skx_intel`, Intel ifx +
  Intel MPI) and Windows (`make.windows_ucrt`, MSYS2 UCRT64).

Experimental options are off by default; with them off, results are those of
the earlier versions, except for runs with `van_der_waals true`: the fix of
entry 21 changes the TS energies and forces of every run on more than one MPI
rank and of every run in which atoms move, so such results from earlier
versions should be recomputed. Checked on 2026-12-05: the tree compiles on Windows
(MSYS2 UCRT64, gfortran 16.2) and on Stampede3 (Intel 2024.0, Intel MPI); the
Windows build reproduces test_suite TierI/0d_H2 (-2.2849117534 Ry, the
reference), and the Stampede3 build ran the TS test runs of entry 21. Build
objects and executables are no longer included in the archive.

## Update 2026-10-21

The package matches the source archive of 2026-10-21 on
https://parsecdev.vercel.app/code.html.

- The tip sphere (`boundary_sphere_around_tip`) now also works with a `pot.dat`
  from a slab sample run (`boundary_conditions slab`). The tip grid wraps around
  the periodic cell in x and y, and the long-range interaction between the tip
  ions and the periodic sample outside the tip sphere is summed with the 2D Ewald
  method. Only `src/potential/fdet_tipsphere.F90` changed. Requirements, the
  Ewald details and a NaCl(100) test are in `parsec_1.5/README_FDET_AFM_DF.md`.
- NaCl(100) test (4-layer slab, PBE): against the same tip computed in the full
  slab cell, energy profiles agree within 0.05 meV and k_ts within 0.3% of the
  image range, and each tip point takes about 4.6 s instead of about 4 min.
- Cluster runs are unchanged. Checked with a full build on Ubuntu 24.04 with the
  Ubuntu installer from the website: test_suite TierI/0d_H2 gives -2.28491175 Ry
  (same as the reference), and a benzene tip-sphere point gives -43.41194930 Ry,
  identical to the Windows build.

## Update 2026-10-19

The package matches the source archive of 2026-10-19 on
https://parsecdev.vercel.app/code.html.

- Optional tip sphere for FDET HR-AFM: with `boundary_sphere_around_tip true`
  (default `false`) the tip is computed in its own small sphere around the tip
  (e.g. 7.5 bohr of vacuum around a CO tip) instead of the large sphere of the
  sample run. The frozen sample field from `pot.dat` is moved with the tip by
  whole grid steps, without interpolation. For benzene (PBE, grid 0.4 bohr) the
  k_ts image agrees with the large sphere within 0.4% of its range and each tip
  position is about 10 times faster. Total energies are shifted by a constant,
  so only energy differences are meaningful. The approximations are listed in
  `parsec_1.5/README_FDET_AFM_DF.md`. New file `src/potential/fdet_tipsphere.F90`.
- With the keyword off, results are the same as before (within 3e-7 Ry).
- Checked with a full build on Ubuntu 24.04 (gfortran, OpenMPI, ScaLAPACK,
  FFTW3) and on Windows. On Linux, compile with the FFTW3 and MPI defines
  (`-DUSEFFTW3 -DCREATE_FFTW3_MODULE -DMPI -DUSE_SCALAPACK`) and without
  OpenMP. The Ubuntu installer on the website writes such a configuration.

## Update 2026-10-18

The package now matches the source archive on https://parsecdev.vercel.app/code.html
(release of 2026-10-18). Changes since the first upload:

- FDET fixes: the sample point charges are no longer added to the electronic
  ionic potential (the sample ions already act through `pot.dat`), and the
  non-additive kinetic energy is summed over processors and scaled by h^3.
- Warm start for AFM scans: when the tip moves by whole grid steps between
  `minimization manual` steps, the converged density, orbitals and Hartree
  potential are translated with it (about 3x fewer SCF steps per scan point).
- New keywords `hartree_cg_tolerance` and `hartree_cg_criterion` for the CG
  Poisson solver (defaults unchanged).
- Stability updates from July 2026, gfortran portability fixes and a Windows
  (MSYS2 UCRT64) build configuration.
- The old prebuilt Stampede3 binary was removed. Build from source.

Details and input recommendations for FDET-AFM runs are in
`parsec_1.5/README_FDET_AFM_DF.md`.

## Usage

To unpack:

```bash
tar -xzf parsec1.5_DF.tar.gz
cd parsec_1.5/src
```

On Stampede3, use the Stampede3 configuration under:

```text
parsec_1.5/src/build/config/make.stampede3_skx_intel
```

## Status

Preliminary tests have passed for this migrated PARSEC 1.5 FDET-based AFM code.
However, this version is still under development. Users should validate the code
for their own systems and use cases. Users use it at their own risk.
