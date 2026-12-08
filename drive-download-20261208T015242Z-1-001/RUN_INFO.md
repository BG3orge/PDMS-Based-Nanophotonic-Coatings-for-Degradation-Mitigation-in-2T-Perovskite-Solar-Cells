# RUN_INFO

- Date: 2026-12-07 07:17
- Python 3.13.18
- numpy 2.4.6, scipy 1.16.3, pandas 2.2.3, matplotlib 3.10.0, statsmodels 0.15.0, scikit-posthocs 0.18.0, tmm ?, pvlib 0.16.1, pymoo 0.6.2
- QUICK_MODE = False; MASTER_SEED = 2026; ORIGINAL_SEED = 42; N_SEEDS_DE = 10; N_SEEDS_NSGA = 10; N_MC = 5000; N_SOBOL = 4096; N_JOBS = 1
- GLASS_TREATMENT = incoherent
- MC_RANGES = {'Ea_PbI2_eV': (0.35, 0.65), 'D0_annual': (0.02, 0.06), 'h_conv': (10.0, 25.0), 'beta_P': (-0.004, -0.002), 'uv_exponent': (0.5, 0.9), 'uv_floor': (0.05, 0.2), 'rad_coef': (60.0, 100.0), 'rad_cond': (4.0, 8.0), 'Q_in': (800.0, 1000.0), 'T_amb_C': (20.0, 30.0)}

## Section run times (s)
- Section 1: 48
- Section 2: 27
- Section 3: 88
- Section 4: 3166
- Section 5: 98
- Section 6: 1168
- Section 7: 2
- Section 8: 2602
- Section 9: 16

## Fix log
- FIX 1  Convection sign (Fan 9/13, SiO2/TiO2 9/26, Phase III 11/19). Air at T_amb adds h_c*(T_amb - T_dev) to a sub-ambient device, so net = P_rad - P_sun - h_c*(T_amb - T_dev). See net_cooling_power().
- FIX 2  Phase 1 (10/17) electrical/heat split: removed the extra x10. Absorbed W/m2/nm x (lambda q/hc) is already A/m2/nm, and A/m2/nm x V is W/m2/nm.
- FIX 3  Phase 4 heat balance: all sunlight the coating reflects (280-4000 nm) is removed from the heat load, not only UV + NIR. Reflected 400-1120 nm light no longer counts as cell heat. See coating_model().
- FIX 4  One tandem stack for Phase 1 and Phase 4 (3 mm glass everywhere; Phase 4 used 300 nm). The 3 mm glass is treated incoherently with tmm.inc_tmm: under sunlight it has no interference fringes, and the coherent version produced fringes ~0.05 nm apart that a 1.8 nm grid cannot resolve. The Run B optimizer keeps your fast approximation (coating transmission x stack absorption), with the stack absorption now computed from inside the thick glass so the air/glass reflection is not counted twice. GLASS_TREATMENT = 'coherent' reproduces the original.
- FIX 5  Manufacturing: stresses are no longer summed in MPa as absolute values. The fixed aggregate is the signed stress-thickness sum (N/m) and the Stoney substrate curvature. The Phase 4 winner (Mode 5) is now analyzed.
- FIX 6  Every random draw is seeded (the roughness maps were unseeded).
- FIX 7  'Thermal load saved' integrated two separate bands (280-400 and 1120-4000 nm) in one trapezoid call, which bridged the 400-1120 nm gap with a spurious trapezoid. Now two integrals. See spectral_quantities().
- FIX 8  PDMS script: solar-weighted averages summed points on the non-uniform ASTM grid (0.5/1/5 nm), under-weighting 1700-4000 nm five-fold, where PDMS absorbs. Now a trapezoid integral.
- FIX 9  'Heat' in the electrical/heat split used the sum of tmm.absorp_in_each_layer, which includes reflected and transmitted light (it always sums to 1). Now absorbed light only.
- FIX 10 Phase 4 baseline power was read at 24.39 C (nearest grid point), now exactly 25 C (about 0.15% change).
- FIX 11 PDMS cloudy-sky and extreme-UV cooling values are reported signed instead of clipped at 0.
- FIX 12 Roughness generator: its filter used cycles/nm where radians/nm were needed, so the correlation length was 12/(pi*sqrt(2)) = 2.7 nm instead of 12 nm. Section 9 tests both and keeps the corrected filter.
- Not fixable in code: the Fan file never computes its transient rate / sub-ambient drop / critical threshold, and the degradation-kinetics script was not uploaded. Section 3 runs the like-with-like test instead; Section 7 uses the data-sheet table.